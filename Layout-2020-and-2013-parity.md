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
* [x] Paint ordering, `z-index`, and stacking contexts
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
* [x] `position: fixed`
* [ ] Generated content (`::before`, `::after`, `display: list-item`, …)
* [ ] Replaced elements/boxes (such as `<img>`)
  * [x] Layout support (sizing is different)
  * [x] Construct replaced boxes for `<img>`
  * [ ] For other HTML element types as appropriate
* [ ] Tables (some, but not necessarily a full implementation required) (*)
* [ ] Flexbox (*)
* [ ] Incremental layout (*)

P2:

* [x] Transforms
* [x] Transitions and animations (consider skipping intermediate transition states and going directly to end keyframe)


## Basic HTML

| Element      | Layout 2013 | Layout 2020 |
|--------------|-------------|-------------|
| `<a>`         | Y | Y |
| `<audio>`    | N | N |
| `<button>`   | Y | Y |
| `<br>`       | Y | partial |
| `<canvas>`   | Y | Y |
| `<details>`  | Y | N |
| `<fieldset>` | partial | partial |
| `<iframe>`   | Y | N |
| `<input>`    | partial | partial |
| `<hr>`       | Y | Y |
| `<img>`      | Y | Y |
| `<legend>`   | N | N |
| `<marquee>`  | N | N |
| `<meter>`    | N | N |
| `<ol>`       | Y | N |
| `<progress>` | N | N |
| `<select>`   | partial | partial |
| `<summary>`  | Y | N |
| `<textarea>` | partial | partial |
| `<ul>`       | Y | Y |
| `<video>`    | N | N |


## CSS2 Properties

| Property | Layout 2013 | Layout 2020 |
|----------|-------------|-------------|
| azimuth| N/A | N/A |
| background-attachment| N | N |
| background-color| Y | Y |
| background-image| Y | Y |
| background-position| Y | Y |
| background-repeat| Y | Y |
| background| Y | Y |
| border-collapse| Y | N |
| border-color| Y | Y |
| border-spacing| Y | N |
| border-style| Y | Y |
| border-top| Y | Y |
| border-top-color| Y | Y |
| border-top-style| Y | Y |
| border-top-width| Y | Y |
| border-width| Y | Y |
| border| Y | Y |
| bottom| Y | Y |
| caption-side| Y | N |
| clear| Y | N |
| clip| <details><summary>Partial</summary> Incorrect for borders and background.</details> | Y |
| color| Y | Y |
| content| <details><summary>Partial</summary>&lt;string&gt;: Y<br>&lt;uri&gt;: N<br>&lt;counter&gt;: Y<br>attr(): N<br>quotes: Y</details> | <details><summary>Partial</summary>&lt;string&gt;: Y<br>&lt;uri&gt;: Y<br>&lt;counter&gt;: N<br>attr(): Y<br>quotes: N</details> |
| counter-increment| Y | N |
| counter-reset| Y | N |
| cue-after| N/A | N/A |
| cue-before| N/A | N/A |
| cue| N/A | N/A |
| cursor| Y | Y |
| direction| Y | N |
| display| ? | ? |
| elevation| N/A | N/A |
| empty-cells| Y | N |
| float| Y | N |
| font-family| Y | Y |
| font-size| Y | Y |
| font-style| Y | Y |
| font-variant| Y | N |
| font-weight| Y | Y |
| font| Y | Y |
| height| Y | Y |
| left| Y | Y |
| letter-spacing| Y | Y |
| line-height| Y | Y |
| list-style-image| <details><summary>Partial</summary>Works, but should probably affect line height when outside positioned</details> | <details><summary>Partial</summary>Works, but wrong baseline alignment</details> |
| list-style-position| Y | <details><summary>N</summary>Only supports inside position</details> |
| list-style-type| <details><summary>Partial</summary>disc: Y<br>circle: Y<br>square: Y<br>decimal: Y<br>decimal-leading-zero: N<br>lower-roman: N<br>upper-roman: N<br>lower-greek: Y<br>lower-latin: N<br>upper-latin: N<br>armenian: N<br>georgian: N<br>lower-alpha: Y<br>upper-alpha: Y<br>none: Y</details> | <details><summary>Partial</summary>disc: Y<br>circle: Y<br>square: Y<br>decimal: N<br>decimal-leading-zero: N<br>lower-roman: N<br>upper-roman: N<br>lower-greek: N<br>lower-latin: N<br>upper-latin: N<br>armenian: N<br>georgian: N<br>lower-alpha: N<br>upper-alpha: N<br>none: Y</details> |
| list-style| See longhands | See longhands |
| margin-right| Y | Y |
| margin-top| Y | Y |
| margin| Y | Y |
| max-height| Y | Y |
| max-width| Y | Y |
| min-height| Y | Y |
| min-width| Y | Y |
| orphans| N/A | N/A |
| outline-color| Y | N |
| outline-style| Y | N |
| outline-width| Y | N |
| outline| Y | N |
| overflow| <details><summary>Partial</summary>auto and scroll behave as hidden</details> | <details><summary>Partial</summary>auto and scroll behave as hidden, and they don't establish a BFC</details> |
| padding-top| Y | Y |
| padding| Y | Y |
| page-break-after| N/A | N/A |
| page-break-before| N/A | N/A |
| page-break-inside| N/A | N/A |
| pause-after| N/A | N/A |
| pause-before| N/A | N/A |
| pause| N/A | N/A |
| pitch-range| N/A | N/A |
| pitch| N/A | N/A |
| play-during| N/A | N/A |
| position| Y | Y |
| quotes| Y | N/A |
| richness| N/A | N/A |
| right| Y | Y |
| speak-header| N/A | N/A |
| speak-numeral| N/A | N/A |
| speak-punctuation| N/A | N/A |
| speak| N/A | N/A |
| speech-rate| N/A | N/A |
| stress| N/A | N/A |
| table-layout| Y | N |
| text-align| Y | Y |
| text-decoration| N | N |
| text-indent| Y | N |
| text-transform| Y | N |
| top| Y | Y |
| unicode-bidi| N | N |
| vertical-align| Y | N |
| visibility| Y | Y |
| voice-family| N/A | N/A |
| volume| N/A | N/A |
| white-space| Y | Y |
| widows| N/A | N/A |
| width| Y | Y |
| word-spacing| Y | Y |
| z-index| Y | Y |