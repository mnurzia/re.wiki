Here is a detailed summary of the regular expression syntax supported by this engine.

## Basic Syntax

| Syntax | Description |
| ------ | ----------- |
| `a` | Matches the character `a` |
| `ab` | Concatenation: matches `a` followed by `b` |
| `a\|b` | Alternation: matches either `a` or `b` |
| `.` | Matches any character except `\n`, unless stream mode |
| `\Qtext\E` | Quote: Matches `text` literally, ignoring regular expression syntax (use `\\` to escape slashes) |

## Character Escape Sequences

| Syntax | Description |
| ------ | ----------- |
| `\OOO` | Where `OOO` is 1-3 octal digits, matches the character with the octal value of `OOO` |
| `\xXX` | Where `XX` is 2 hex digits, matches the character with the hex value of `XX` |
| `\x{XXXXXX}` | Where `XXXXXX` is 1-6 hex digits, matches the character with the hex value of `XXXXXX` |
| `\a` | Bell (`0x07`) |
| `\f` | Form feed (`0x0C`) |
| `\n` | Newline (`0x0A`) |
| `\r` | Carriage return (`0x0D`) |
| `\t` | Carriage return (`0x09`) |
| `\v` | Carriage return (`0x0B`) |
| `\C` | Matches any byte (NOT any character, may mess up UTF-8!) |

## Class Escape Sequences

| Syntax | Description |
| ------ | ----------- |
| `\d` | Digit characters |
| `\D` | Non-digit characters |
| `\p{pn}` | All characters with the Unicode property `pn` |
| `\P{pn}` | All characters without the Unicode property `pn` |
| `\s` | Whitespace characters, uses Perl's definition |
| `\S` | Non-whitespace characters, uses Perl's definition |
| `\w` | Word characters |
| `\W` | Non-word characters |

## Quantifiers

| Syntax | Description |
| ------ | ----------- |
| `a*` | Matches `a` zero or more times, longest match |
| `a?` | Matches `a` zero or one times, longest match |
| `a+` | Matches `a` one or more times, longest match |
| `a{n}` | Matches `a` exactly `n` times, where `n` is a number, longest match |
| `a{n,}` | Matches `a` `n` or more times, longest match |
| `a{n,m}` | Matches `a` from `n` to `m` times (inclusive), longest match |
| `a*?` | Matches `a` zero or more times, shortest match |
| `a??` | Matches `a` zero or one times, shortest match |
| `a+?` | Matches `a` one or more times, shortest match |
| `a{n}?` | Matches `a` exactly `n` times, where `n` is a number, shortest match |
| `a{n,}?` | Matches `a` `n` or more times, shortest match |
| `a{n,m}?` | Matches `a` from `n` to `m` times (inclusive), shortest match |

## Groups and flags

| Syntax | Description |
| ------ | ----------- |
| `(regex)` | New group (group numbers start at 1) |
| `(?:regex)` | Non-capturing group
| `(?Uims)` | Set flags within the current group |
| `(?Uims:regex)` | Non-capturing group with flags |
| `(?-Uims)` | Unset flags (works with all group syntax) |
| `(?<group_name>regex)` | Named group |
| `(?P<group_name>regex)` | Named group, alternative syntax |

### Flags

| Syntax | Description |
| ------ | ----------- |
| `U` | Ungreedy mode: `*+?{}` operators prefer shorter matches |
| `i` | Case insensitive matching |
| `m` | Multiline matching: `^$` match line boundaries |
| `s` | Stream mode: `.` matches `\n` |

## Character Classes

| Syntax | Description |
| ------ | ----------- |
| `[abc]` | Match either `a`, `b`, or `c`. |
| `[a-z]` | Match any character from `a` to `z` (inclusive) |
| `[^...]` | Invert character class (works with all of the above syntax) |
| `[[:name:]]` | Matches the named character class `name` |
| `[[:^name:]]` | Matches all characters except the named character class `name` |
| `[[]` | Matches the `[` character |
| `[-]` | Matches the `-` character |

### Named Character Classes

| Name | Equivalent Character Class |
| ---- | ---------- |
| `alnum` | `[0-9A-Za-z]` |
| `alpha` | `[A-Za-z]` |
| `ascii` | `[\x00-\x7F]` |
| `blank` | `[\t ]` |
| `cntrl` | `[\x00-\x1F\x7F]` |
| `digit` | `[0-9]` |
| `graph` | `[!-~]` |
| `lower` | `[a-z]` |
| `print` | `[ -~]` |
| `punct` | ``[!-/:-@\[-`{-~]`` |
| `space` | `[\t\n\v\f\r ]` |
| `perl_space` | `[\t\n\f\r ]` |
| `upper` | `[A-Z]` |
| `word` | `[0-9A-Za-z_]` |
| `xdigit` | `[0-9A-Fa-f]` |

## Anchors

| Syntax | Description |
| ------ | ----------- |
| `$` | Matches end of text, matches end of line if multiline mode |
| `^` | Matches beginning of text, matches beginning of line if multiline mode |
| `\A` | Matches beginning of text, irrespective of multiline mode |
| `\z` | Matches end of text, irrespective of multiline mode |
| `\b` | Matches a word boundary |
| `\B` | Matches everything except a word boundary |
