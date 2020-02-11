(*) = large work item

## Text

* [x] Basic rendering
* [ ] [Font selection and fallback](https://drafts.csswg.org/css-fonts/#font-matching-algorithm): consider [Skribo](https://github.com/linebender/skribo) + [font-kit](https://github.com/servo/font-kit)
* [ ] `@font-face`
* [ ] Bidi (depending on locales we care about)

## CSS features

* [x] Constructing boxes from the DOM
  * [x] `display: none`
  * [x] `display: contents`
  * [x] Abstracting `::before` and `::after` pseudo-elements v.s. DOM elements
* [x] Basic box model: margins, borders, padding
* [x] `min/max-width/height`
* [x] Intrinsic sizing
* [ ] Paint ordering, `z-index`, and stacking contexts
* [ ] Flow layout (a.k.a. blocks and inlines)
  * [x] Construct anonymous block boxes as needed
  * [x] Block-in-inline splits
  * [x] Basic flow and line breaking
  * [ ] Better handling of line break opportunities
  * [ ] (Control for) white-space collapsing
  * [ ] Baselines and `vertical-align`
  * [x] Inline-level independent formatting contexts such as `inline-block`
  * [ ] Margin collapsing
  * [ ] Floats and clearing (*)
* [x] `position: absolute`
* [ ] `position: fixed`
* [ ] Generated content (`::before`, `::after`, `display: list-item`, …)
* [ ] Replaced elements/boxes (such as `<img>`)
  * [x] Layout support (sizing is different)
  * [x] Construct replaced boxes for `<img>`
  * [ ] For other HTML element types as appropriate
* [ ] Tables (some, but not necessarily a full implementation required) (*)
* [ ] Flexbox (*)
* [ ] Incremental layout (*)

P2:

* [ ] Transforms
* [ ] Transitions and animations (consider skipping intermediate transition states and going directly to end keyframe)