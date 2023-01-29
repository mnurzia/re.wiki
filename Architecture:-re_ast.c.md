This regex engine uses an AST to represent the parsed regular expression structure before it is compiled.

The AST is stored in an `re__ast_root` data structure, which holds various other data about the AST, such as character classes, embedded strings, group names, etc.

## Example

Here is what the AST of the regex `a(ABCDE|G)[A-Za-z]+\z.` would look like:

```mermaid
graph TD
  R[RUNE 'a']
  G[GROUP]
  C[CONCAT]
  A[ALT]
  S[STR 'ABCDE']
  R2[RUNE 'G']
  Q[QUANTIFIER 1-inf]
  CC[CHARCLASS A-Za-z]
  ASS[ASSERT TEXT_END_ABSOLUTE]
  AC[ANY_CHAR]
  C --> R
  C --> G
  G --> A
  A --> S
  A --> R2
  C --> Q
  Q --> CC
  C --> ASS
  C --> AC
```

## AST node types

| Type | Description |
| ---- | ----------- |
| RUNE | A character. |
| STR | A string of characters. |
| CHARCLASS | A reference to a character class. |
| CONCAT | Holds multiple nodes in sequence. |
| ALT | Holds an alternation of multiple nodes. |
| QUANTIFIER | Holds a single node which is repeated. |
| GROUP | Holds a single node and group information. |
| ASSERT | An assertion about text positioning (`$^\A\a\B\b\Z\z`) |
| ANY_CHAR | Any character (`.`) |
| ANY_CHAR_NEWLINE | Any character including newlines (`(?s).`) |
| ANY_BYTE | Any byte (`\C`) |

I probably could have gotten away with not using an AST, and just compiling straight from the parser. This would have been a nightmare to code and manage, and my intention with this library was to produce something a bit more understandable for myself.

## Notes on the AST arena pattern

Traditional ASTs typically are implemented as a structure where all elements are strongly-linked (a `.parent`, `.next_child`, `.previous_child`, maybe even a `.root` pointer for all nodes). In my experience this is really, really tough to do correctly in C. I also added the constraint of having bounded stack depth, and most ways of implementing classical AST structure traversal algorithms in C cant't guarantee this.

My AST solution is to use an arena-type pattern to hold all of the nodes, which are of the type `re__ast`. This arena is managed by a `re__ast_root` object, which controls references between all AST nodes. The nodes themselves hold references to their next sibling, previous sibling, first child, and last child. The references are integers representing the positions in the arena storage array where these nodes occur.

This eliminates entire classes of headache-inducing bugs. Notably, deallocating AST objects is simple: just `free()` the arena. No recursion on pointers to find all the nodes to delete. If we add objects to the arena, the relative positions of other objects in the array do not change.

Getting the contents of an AST node is a little bit more involved: we have to ask the arena for a pointer to the actual node given its reference ID, using the `re__ast_root_get()` function. In addition, the need for an increasing amount of contiguous memory could possibly cause fragmentation.

There are certainly tradeoffs involved but the solution works very well for this use-case.
