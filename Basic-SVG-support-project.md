# Implement basic SVG support

**Background information**: [Scalable Vector Graphics](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) (SVG) are a vector image format that can be embedded directly in HTML web content ([example](http://starkravingfinkle.org/projects/demo/svg-bubblemenu-in-html.xml)). Full SVG support in Servo is a _huge_ project; the goal of this project is to implement an _extremely small subset_ in order to explore the capabilities of our experimental [WebRender](https://github.com/servo/webrender/wiki) technology.

Note: the scope of this project is encapsulated in https://github.com/servo/servo/issues/12974, https://github.com/servo/servo/issues/12975 and https://github.com/servo/webrender/issues/402

**Initial steps**:
* compile Servo and ensure that it runs on `tests/html/about-mozilla.html`
* clone [webrender](https://github.com/servo/webrender) and use a [Cargo override](http://doc.crates.io/specifying-dependencies.html#overriding-with-local-dependencies) to build Servo with the local clone
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe first!) introducing your group and asking any necessary questions
* [create](http://doc.servo.org/script/dom/index.html#adding-a-new-dom-interface) the `SVGElement` DOM interface (guarded by a `dom.svg.enabled` preference)
* [create](http://doc.servo.org/script/dom/index.html#adding-a-new-dom-interface) the `SVGCircleElement` DOM interface (guarded by a `dom.svg.enabled` preference)
* make `create_element` return the new elements when the `svg` and `circle` tags are encountered in the SVG namespace
* [write](https://github.com/servo/servo/blob/master/tests/wpt/README.md#writing-new-tests) a test in `tests/wpt/mozilla/tests/mozilla/` showing that the new elements are recognized when the `dom.svg.enabled` preference is enabled

**Subsequent steps**:
* implement the [graphics primitives](https://github.com/servo/webrender/issues/402) necessary for WebRender
* add a `SVG` type to `SpecificFragmentInfo` that contains width/height information and a vector of circle data (use the `Canvas` type as a model, since it is very similar)
* create an instance of `SpecicFragmentInfo::SVG` in `build_fragment_for_block`
* add a `build_display_list_for_svg_fragment` in `display_list_builder.rs`, and call it from `build_fragment_type_specific_display_items`
TODO
