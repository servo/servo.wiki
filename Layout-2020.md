### 🚩 Note: This is a historical document. Information here might not reflect the current status of the Servo project. For a more recent document about Servo Layout see the following page: [[Servo Layout Engines Report]].

A new implementation of CSS layout for Servo.

# Motivation

Servo’s original implementation of CSS layout (retronymed *layout 2013*) achieves fine-grained parallelism through a rigid separation of multi-thread tree traversal from the operations that run on each tree nodes. Some parts of CSS (particularly floats) do not map well to this model, making web-compatibility hard or impossible.

**FIXME** Maintainability, use of `unsafe`, …

# High-level design ideas and goals

In no particular order:

* Don’t gratuitously make code deviate from CSS specs in terms of structure or terminology.

* Mostly “classic” imperative code style with recursive tree traversals.

* Prefer Rust `enum`s over inheritance or dynamic dispatch. Try to model in the Rust type system what tree structures are possible or impossible in CSS. (For example: direct children of an inline box are all inline-level boxes.)

* Don’t mandate parallelism at every level of the tree(s), opportunistically parallelize some loops with `rayon`. This is hopefully enough to usually saturate available cores and maintain speedups. When floats are involved, disable parallelism for that block formatting context and pass around an `Option<&mut FloatContext>`. Parallelism can be resumed within inner formatting contexts, if any.

* Separate the box tree from the fragment tree (as defined in CSS specs). Make their nodes atomically-reference-counted, and *mostly* immutable. (`AtomicRefCell` or similar is still acceptable, to consider on a case-by-case basis.) Make them [persistent](https://en.wikipedia.org/wiki/Persistent_data_structure): incremental updates (e.g. after the DOM changed) are done by making new nodes are re-using unchanged sub-trees. Consider [`im`’s `Vector`](https://docs.rs/im/14.0.0/im/vector/enum.Vector.html) over `Vec` for the (direct) children of a given node, to reduce the cost of replacing just one in case there are many.

* Write new tests for WPT while writing new code, if we find that that code isn’t well covered already.

# Using

The choice of layout engine is done at build time, either on the command line:

```
./mach build --with-layout-2020
```

… or in the `.servobuild` configuration file: copy it from `servobuild.example` then in the `[build]` section add `layout-2020 = true`. In this case you can opt out on the command line with `--with-layout-2013`.

# web-platform-tests

When implementing new features, enable corresponding tests in `tests/wpt/include-layout-2020.ini`.

To run tests on Try servers, comment in a in a pull request:

```
@bors-servo try=wpt-2020
```

Or on your own machine, first (re)build with a configuration matching the one used on CI:

```
./mach build --with-layout-2020 --with-debug-assertions --release
```

Release mode is optional, but tests run very slow on a build compiled without optimizations. This configuration can be made the default with `.servobuild`:

```
[build]
mode = "release"
debug-assertions = true
layout-2020 = true
```

Then run:

```
./mach test-wpt --layout-2020 --release --log-raw /tmp/servo.log
```

As of this writing there is no corresponding `.servobuild` configuration. To make the latest results become the expected results:

```
./mach update-wpt --layout-2020 /tmp/servo.log
```

# Enabling CSS properties

In order to make `@supports` work as expected, the CSS parser needs to reject properties that don’t have corresponding layout support. The `style` crate is used by three different layout “engines”: `gecko` (Firefox), `servo-2013`, and `servo-2020`. It has two mechanisms that cause a property not to be parsed:

* Conditional compilation: with the `engines` parameter a property can be declared to exist only for some engines. In others, it won’t exist at all: some Rust items will be missing, some Rust enums will have fewer variants.

* Putting a property behind a run-time preference. A pref can be useful to land a partial implementation of a feature, or one whose specification is not stable enough yet. We also use this mechanism to disable an unimplemented property when there is style system code that needs corresponding Rust items to exist.

Layout 2020 started out by disabling (almost) every property, and now is progressively enabling them as corresponding layout support is added. So when working on a new feature, before tests start doing anything interesting you will likely need to find some property declaration(s) in `.mako.rs` files under `components/style/` and [remove a `servo_2020_pref="layout.2020.unimplemented"` line](https://github.com/servo/servo/pull/25645/files#diff-d184b34f3faa0484771dd704b0c6bb19) or add [`servo-2020` to an `engines` line](https://github.com/servo/servo/pull/25645/files#diff-1929beba51d5be8d82d77afc0517613d).

Similarly, the set of *values* parsed for a given property may vary across engines. Here the mechanisms are more varied but also require some code change in the `style` crate.

# Tracking

Label for issues and PRs: [A-layout/2020](https://github.com/servo/servo/labels/A-layout%2F2020)

[GitHub “Project”](https://github.com/servo/servo/projects/22)

[WPT reftests regressions report](https://community-tc.services.mozilla.com/api/index/v1/task/project.servo.layout-2020-regressions-report/artifacts/public/report.html)

**Disclaimer**: the lists below are not exhaustive.

In no particular order:

## Integration in Servo

* [x] `layout_2020` and `layout_thread_2020` crates that replace the `layout` and `layout_thread` crates respectively
* [x] Build system: compile-time flags to choose 2013 (initially the default) or 2020
* [x] Stylo: support different CSS properties and values based on the engine choice
* [ ] Layout thread: handle messages received through channels from other threads
  * [x] Enough to paint something
  * [ ] The rest of them
* [x] Interact with the `script` crate for accessing the DOM during flow constructions
* [x] Interact with the network stack and cache for accessing images and other resources
* [x] Interact with WebRender to emit display lists
* [ ] When we judge the overall quality and level of support good enough: flip the default
* [ ] Later: remove 2013 code and compile-time flags

## Testing

* [x] Compile both layout engines on CI, gating PR merges
* [x] Maintain separate web-platform-tests metadata (set of tests to run and their expected results) for both layout engines
* [x] Run web-platform-tests on CI for both layout engines, gating PR merges
* [x] Grow the set of tests that run for 2020 (it’ll start small) to cover as much of CSS as 2013, as corresponding features are implemented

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
  * [ ] Floats and clearing
* [x] `position: absolute`
* [x] `position: fixed`
* [x] Generated content (`::before`, `::after`, `display: list-item`, …)
  * [ ] Counters and ordered lists
  * [ ] Quotes
* [ ] Replaced elements/boxes (such as `<img>`)
  * [x] Layout support (sizing is different)
  * [x] Construct replaced boxes for `<img>`
  * [ ] For other HTML element types as appropriate
* [ ] Tables
* [ ] Multicol
* [ ] Flexbox
* [ ] Grid
* [x] Transforms
* [x] Transitions and animations