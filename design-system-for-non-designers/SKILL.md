---
name: design-system-for-non-designers
description: Build a design system like a platform, even if you are not a designer. Use when asked to design or restyle an app, set up a theme or design system, add a screen or component that must match the rest, or fix a UI that feels off or generic.
---

# Design like a platform

Treat the design system like a platform, not a coat of paint. It has:

- a spec
- one source of truth with a test
- shared components that every screen uses
- iterative design notes

Screens are clients of the platform. Every visual decision traces back to the
spec, never to taste in the moment.

| Platform | Design system |
| --- | --- |
| Design doc | what it does + 3 references for the vibe |
| Schema | style.md: the allowed values |
| SDK | 5 core components |
| Single config | one set of tokens for color, type, space |
| Contract test | fails when screens drift from the tokens |
| CI checks | screenshot + default detector |
| Linter | count sizes, typefaces, colors |
| Changelog | iterative design notes |

## Steps

1. **Describe what it does, then the vibe.** Write the product's job in a few
   sentences. Then pick 3 references from different worlds, and for each one
   write why it works and what to take or leave. The builder only gets the
   words.
2. **Write `style.md` to replace every default:** type, color, radius, shadow,
   spacing and motion. Give each one small scale, name colors by meaning
   instead of by hex, and note which library default each token replaces.
3. **Ship 5 core components first:** button, input, card, nav and dialog. Start
   from real component code and restyle it to the tokens. No screen invents its
   own. A new part goes into the shared set before any feature uses it.
4. **Keep one source of truth.** One set of tokens, mirrored in code as named
   roles, with a test that fails when they drift apart.
5. **Spec, build, screenshot.** Write each screen in sentences, build it, then
   look at the running app.
6. **Run the default detector.** Every UI library ships a look, and anything
   you don't specify comes out in it. So look at the screenshot and list 5
   things a fresh template page also has. Fix each one per the spec, take a new
   screenshot, and repeat until you can't find 5. Common ones:
   - pill-shaped toggles → a dot by the chosen option
   - cards inside cards → rows inside one card
   - the same radius on everything → a radius for each role
   - the library's grey → greys tinted toward your accent
   - everything centered → one shared left edge
7. **Count instead of feeling.** When something feels off, count font sizes,
   typefaces, radii and colors, collapse them to the scale, and replace
   literals with tokens.
8. **Keep iterative design notes.** Write down what changed, what you dropped
   and why. After building, redraw the mockup from the code.

## Rules

- Views never contain literal colors, sizes or radii. They use tokens only.
- Every screen is built from the shared components.
- Change a rule on purpose, in `style.md` and the code together.
- When something "looks weird", name the concrete cause, fix it, and say which
  rule the fix follows.
- Nothing is done until it has been seen running.
