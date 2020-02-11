## Text

* [x] Basic rendering
* [ ] [Font selection and fallback](https://drafts.csswg.org/css-fonts/#font-matching-algorithm): consider [Skribo](https://github.com/linebender/skribo) + [font-kit](https://github.com/servo/font-kit)
* [ ] Better shaping through more correct use of Harfbuzz
* [ ] Maybe evaluate YesLogic’s [allsorts](https://github.com/yeslogic/allsorts) as an alternative to HarfBuzz?
* [ ] `@font-face`
* [ ] Bidi
* [ ] Vertical text

## CSS features

* [x] Constructing boxes from the DOM
  * [x] `display: none`
  * [x] `display: contents`
  * [x] Abstracting `::before` and `::after` pseudo-elements v.s. DOM elements
* [x] Basic box model: margins, borders, padding
* [x] `min/max-width/height`
* [x] Intrinsic sizing
* [ ] Writing modes
  * [x] Write layout code in [flow-relative](https://drafts.csswg.org/css-writing-modes/#flow-relative) directions and dimensions instead of [physical](https://drafts.csswg.org/css-writing-modes/#physical)
  * [ ] [Orthogonal flows](https://drafts.csswg.org/css-writing-modes/#orthogonal-flows)
* [ ] Fragmentation
  * [ ] Simple(r) cases where a break is at a single point of the tree
  * [ ] [Parallel flows](https://drafts.csswg.org/css-break/#parallel-flows)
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
  * [ ] Floats and clearing
* [x] `position: absolute`
* [ ] `position: fixed`
* [ ] Generated content (`::before`, `::after`, `display: list-item`, …)
* [ ] Replaced elements/boxes (such as `<img>`)
  * [x] Layout support (sizing is different)
  * [x] Construct replaced boxes for `<img>`
  * [ ] For other HTML element types as appropriate
* [ ] Tables
* [ ] Multicol
* [ ] Flexbox
* [ ] Grid
* [ ] Transforms
* [ ] Transitions and animations