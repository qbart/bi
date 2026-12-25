# Colours, in the colour they name

`#fb4934` is six characters that mean a colour, and no amount of staring at
them tells you which one. Painting the text in the colour it names is the whole
feature, and it is one more decoration provider.

## Status

**Built.**

## What is recognised

```
#fb4934          six hex digits
#f94             three, each doubled — CSS's shorthand
#fb4934ff        eight, the last two an alpha bi ignores
rgb(251,73,52)   integers, 0–255, spaces allowed after the commas
rgba(251,73,52,0.5)
rgb(0.5f,0.1f,0.1)   floats, where 1.0 is 255 — the shader spelling
```

**Per literal**, not per component: a number that contains a `.` or ends in `f`
says the whole thing is written in floats, where 1.0 is 255, and one that has
neither says it is written in integers taken as they stand.

An earlier draft decided this per component, so that a line mixing the two
spellings got both right. It does not: `rgb(1,1,1.0f)` is white in every
language that accepts it, and reading each component on its own makes it two
channels of almost nothing and one of everything, which is blue. Nobody writes
one literal in two number systems. A `1` next to a `1.0` is the same 1.0.

**The alpha has no say and takes none.** Alpha is 0 to 1 in both spellings, so
`rgba(255,153,68,0.5)` is an integer colour with a half alpha, not a float
colour of three clamped 255s. It has to parse as a number — `rgba(1,2,3,x)` is
not a colour — and that is all it is asked for.

### Vector constructors, in Slang

```
float3(0.8, 0.3, 0.2)       always floats, where 1.0 is 255
float4(1, 0.5, 0, 0.25)     the fourth is alpha, parsed and ignored
```

Recognised **only in `*.slang` files.** A `float3` is a colour as often as it
is a position or a normal, and nothing in the literal says which; the spelling
is turned on for the one language it was asked for rather than for every file
that happens to contain the word.

That puts a file type next to the scanner, which the rule below says it must
not know. It still does not: `colors::swatches` takes the extra constructor
names it should look for as an argument, and the decoration provider — which
already knows the buffer's file type — decides what to pass. Slang passes
`float3` and `float4`; every other file passes nothing and gets exactly the
spellings above. Adding a language is one line in the provider.

A constructor is always in float space, whether or not its components carry a
`.`: `float3(1, 0, 0)` is red, because the type says so. It has to be a whole
word — `myfloat3(` is someone else's function — and take exactly as many
literal numbers as its name says: `float3(0.5)` (a splat) and `float3(x, 0, 0)`
are left alone.

Out of range clamps rather than being rejected: `rgb(300,0,0)` is red, which is
what the person who typed it meant and what every renderer they will hand it to
does.

**Alpha is parsed and ignored.** Blending it against the background would need
a background to blend against, and the text is sitting on whatever the theme
and the cursorline and the selection have already put there. A swatch says
"this is the colour", not "this is what it will look like over your widget".

Hex is matched with the longest form first — eight digits, then six, then three
— and the run has to *end* there: `#fb4934ff` is one eight-digit colour, never a
six-digit one with `ff` after it.

**And it has to end at a word boundary.** `#define` is `d`, `e`, `f` followed by
a letter that is not a hex digit, so the three-digit form matched it and every
C and C++ file in the world had a swatch on its include guards. It is the only
preprocessor directive that collides — `#if`, `#ifdef`, `#include`, `#endif`,
`#pragma`, `#error` and `#undef` all break on a non-hex letter inside the first
three characters, which is why this went unnoticed until someone opened a C
file.

The rule is written as a boundary rather than as a list of words bi refuses,
and the difference matters: a colour is a whole token, `#abcdefg` is not a
six-digit colour with a `g` after it, and `#abc_def` is an identifier. None of
those three facts is about C, and a `#define` exclusion keyed off the filetype
would have fixed one of them while leaving the parser wrong about the other two
— and would have needed the swatch scanner to know what language it was
reading, which it does not and should not.

`_` counts as a word character alongside the alphanumerics, because every
language that allows an identifier allows one in it. `#deadbeef` is still a
colour: eight hex digits, boundary after, correct by every rule bi has.

## The text colour

The swatch paints the background; the foreground has to stay readable on it, so
it is black or white and nothing else, chosen by relative luminance:

```
L = 0.2126·R + 0.7152·G + 0.0722·B      on linearised channels
white when L < 0.179, else black
```

That is the WCAG contrast rule rather than a brightness average, and it is
worth the ten lines: an average puts white text on saturated green, which is
the one case a naive formula always gets wrong and the one people notice.

## Where it applies

Everywhere in the file, like the `TODO:` markers and for the same reason:
colours turn up in CSS, in shaders, in JSON themes, in Markdown, in
configuration, and in comments describing all four. A rule that needed a
grammar would go quiet in exactly the files people keep palettes in.

```
[options]
color_swatches = true
```

## How it works

A `Repaint` decoration per match (`docs/specs/decorations.md`), over the char
range of the literal, on the `Under` layer. The style has an exact `Rgb`
background and a black or white foreground — a colour no theme can name, which
is why decorations carry a resolved style rather than a theme key.

## Tests

- Each spelling parses to the same colour: `#f94`, `#ff9944`, `rgb(255,153,68)`.
- Floats scale by 255 and integers do not.
- One float component puts every component in float space: `rgb(1,1,1.0f)` is
  white, and `rgb(1,1,1)` is not.
- The alpha does not decide the space: `rgba(255,153,68,0.5)` is still orange.
- Eight hex digits are one match, not a six and a leftover.
- A colour is a whole token: `#define MAX 10` and `#ifdef GUARD_H` produce
  nothing, `#abcdefg` and `#abc_def` produce nothing, and `#def`, `#def;`,
  `"#def"` and `#deadbeef` all still produce one.
- Out of range clamps.
- Black text on a light swatch, white on a dark one, and the green that a
  brightness average gets wrong gets black.
- The range covers the literal and nothing around it.
- Off produces nothing at all.
- `float3(0.8, 0.3, 0.2)` is a colour in a `.slang` file and nothing in any
  other; `float3(1, 0, 0)` is red; `float4` takes four; a splat, a variable
  component or `myfloat3(` produce nothing.
