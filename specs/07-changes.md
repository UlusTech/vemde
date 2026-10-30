# 07 — Changes

## Overview

This section defines the change format and the algorithms that every server and client run. Convergence depends on everyone running exactly these algorithms, so `apply`, `transform` and `mapPosition` are normative. `compose` and `mapPositionBack` are informative: their results only have to be equivalent, not identical.

These are the classic text operations of Jupiter, ot.js and Etherpad Easysync. With a central server that has the final say, they need to satisfy only TP1, the property that two concurrent changes give the same result whichever order they are applied in. They do not need TP2, which is the property that makes peer-to-peer operational transform hard.

## Text Model

A document's content is a sequence of **Unicode scalar values**: every code point except surrogates. All lengths and positions in Vemde count scalar values.

- UTF-16 implementations (JavaScript, Java, C#) count a surrogate pair as 1.
- UTF-8 implementations (Rust, Zig, Go) count a multi-byte sequence as 1.

Scalar values were chosen because no edit can split a character, and because the count is the same in every language. The cost is an O(n) conversion in languages that use UTF-8 or UTF-16 internally, which is negligible at markdown sizes.

A position is a gap between scalar values, from `0` up to the length of the content.

## Change Format

A change is a list of components that walks the whole base content from start to end.

**Protobuf**
```proto
message Component {
  oneof op {
    uint32 retain = 1;  // keep the next n scalar values
    string insert = 2;  // insert this text
    uint32 delete = 3;  // remove the next n scalar values
  }
}
```

**JSON**
```json
[{ "retain": 2 }, { "insert": "An " }, { "delete": 3 }, { "retain": 17 }]
```

- **Base length**: the sum of `retain` and `delete`. It MUST equal the length of the content the change applies to.
- **Target length**: the sum of `retain` and the lengths of the `insert` texts.

### Canonical Form

A change MUST be canonical:

1. no component is empty: no `retain: 0`, no `delete: 0`, no `insert: ""`;
2. no two adjacent components are of the same kind;
3. an `insert` never immediately follows a `delete`. Where both occur at the same position, the `insert` comes first.

A trailing `retain` is not optional: the change must cover the whole base. Servers MUST reject non-canonical changes with `bad_request`. Every change built with `push` is canonical.

## Algorithms

The pseudocode treats strings as sequences of scalar values. `len(x)` is the size of a component: its count for `retain` and `delete`, and its length in scalar values for `insert`.

### `push(change, component)` — canonical append

```
push(c, x):
  if x is empty: return
  last := c[-1]
  if x.kind == last.kind:         last.size += x.size  (concatenate insert text)
  else if x is insert and last is delete:
    if c[-2] is insert:           c[-2].text += x.text
    else:                         insert x before last
  else:                           append x
```

### `apply(content, change)` — normative

```
apply(s, c):
  require baseLength(c) == len(s)
  out := ""; i := 0
  for x in c:
    retain n: out += s[i : i+n]; i += n
    insert t: out += t
    delete n: i += n
  return out
```

### `transform(a, b)` — normative

`a` and `b` are concurrent changes with the same base. `transform` returns `(a', b')` such that

```
apply(apply(s, a), b') == apply(apply(s, b), a')
```

**Ties.** When both insert at the same position, `a`'s text goes first. The caller always passes as `a` the change the server ordered first:

- on the server, `transform(history[r], incoming)` keeps `.second`;
- on a client, `transform(incomingFromServer, pending)` keeps both results.

Both sides therefore make the same choice.

```
transform(a, b):
  require baseLength(a) == baseLength(b)
  a2 := []; b2 := []
  x := first(a); y := first(b)          # components are consumed piecewise
  loop:
    if x is none and y is none: return (a2, b2)
    if x is insert t:  push(a2, insert t); push(b2, retain len(t)); x := next(a); continue
    if y is insert t:  push(a2, retain len(t)); push(b2, insert t); y := next(b); continue
    n := min(len(x), len(y))
    retain / retain:   push(a2, retain n); push(b2, retain n)
    delete / retain:   push(a2, delete n)
    retain / delete:   push(b2, delete n)
    delete / delete:   (nothing: both removed the same text)
    consume n from x and from y; advance whichever is exhausted
```

### `mapPosition(p, change, bias)` — normative

Maps a position `p` in the change's base to the corresponding position in its target. `bias` decides what happens when text is inserted exactly at `p`: with `before` the position stays before the inserted text, with `after` it moves past it. A position inside deleted text collapses to the point of the deletion.

```
mapPosition(p, c, bias):
  i := 0; j := 0                        # i: base index, j: target index
  for x in c:
    retain n:
      if p < i + n: return j + (p - i)
      i += n; j += n
    insert t:
      if p == i and bias == before: return j
      j += len(t)
    delete n:
      if p < i + n: return j
      i += n
  return j + (p - i)
```

### `compose(a, b)` — informative

Returns one change equivalent to applying `a` and then `b`, where `targetLength(a) == baseLength(b)`. Clients use it to fold edits into their `buffer`.

```
compose(a, b):
  out := []; x := first(a); y := first(b)
  loop:
    if x is none and y is none: return out
    if x is delete n:  push(out, delete n); x := next(a); continue
    if y is insert t:  push(out, insert t); y := next(b); continue
    n := min(len(x), len(y))
    retain / retain:   push(out, retain n)
    insert / retain:   push(out, insert x.text[0:n])
    retain / delete:   push(out, delete n)
    insert / delete:   (nothing: b removed text that a inserted)
    consume n from x and from y; advance whichever is exhausted
```

### `mapPositionBack(t, change)` — informative

Maps a position `t` in the change's target back to its base. A position inside inserted text collapses to the point of insertion. Clients use it to express their own cursor without their unacknowledged edits (see [08 — Presence](./08-presence.md)).

```
mapPositionBack(t, c):
  i := 0; j := 0
  for x in c:
    retain n:
      if t < j + n: return i + (t - j)
      i += n; j += n
    insert s:
      if t < j + len(s): return i
      j += len(s)
    delete n:
      i += n
  return i + (t - j)
```

## Test Vectors

Implementations MUST reproduce the vectors for `apply`, `transform` and `mapPosition` exactly. The `mapPositionBack` vectors show the recommended behaviour.

**Concurrent inserts at the same position.** Content `"ab"`.

```
a  = [{retain:1},{insert:"X"},{retain:1}]
b  = [{retain:1},{insert:"Y"},{retain:1}]
a' = [{retain:1},{insert:"X"},{retain:2}]
b' = [{retain:2},{insert:"Y"},{retain:1}]
result = "aXYb"
```

**Overlapping deletes.** Content `"abcdef"`.

```
a  = [{retain:1},{delete:3},{retain:2}]
b  = [{retain:2},{delete:3},{retain:1}]
a' = [{retain:1},{delete:1},{retain:1}]
b' = [{retain:1},{delete:1},{retain:1}]
result = "af"
```

**Insert inside a concurrently deleted range.** Content `"abcd"`.

```
a  = [{retain:1},{delete:2},{retain:1}]
b  = [{retain:2},{insert:"X"},{retain:2}]
a' = [{retain:1},{delete:1},{retain:1},{delete:1},{retain:1}]
b' = [{retain:1},{insert:"X"},{retain:1}]
result = "aXd"
```

**Counting scalar values.** Content `"a🙂b"` has length 3.

```
apply("a🙂b", [{retain:2},{insert:"!"},{retain:1}]) = "a🙂!b"
```

**Position mapping.** `c = [{retain:2},{insert:"XYZ"},{retain:3}]`.

```
mapPosition(2, c, before) = 2
mapPosition(2, c, after)  = 5
mapPosition(4, c, before) = 7
mapPositionBack(3, c)     = 2
mapPositionBack(6, c)     = 3
```
