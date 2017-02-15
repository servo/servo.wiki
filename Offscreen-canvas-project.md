# Implement OffscreenCanvas API

**Background information**: The HTML specification defines a `<canvas>` element that can use a 2d or 3d rendering context. [A new specification](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas) was recently developed that defines a canvas that can be used without being associated with an in-page canvas element, allowing for more efficient rendering.

**Tracking issue**: https://github.com/servo/servo/issues/14627 (please ask questions here)

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 
* [create](http://doc.servo.org/script/dom/index.html#adding-a-new-dom-interface) the [OffscreenCanvas](https://html.spec.whatwg.org/multipage/scripting.html#the-offscreencanvas-interface) and [OffscreenCanvasRenderingContext2d](https://html.spec.whatwg.org/multipage/scripting.html#the-offscreen-2d-rendering-context) interfaces with stub method implementations
  * hide the new interfaces by default by adding a `[Pref="dom.mutation_observer.enabled"]` attribute to each one and add a corresponding preference to `resources/prefs.json`
* enable the existing automated tests for this feature by adding the `offscreen-canvas` directory to `tests/wpt/include.ini`
  * add a `__dir__.ini` file to `tests/wpt/metadata/offscreen-canvas` which [enables](https://dxr.mozilla.org/servo/source/tests/wpt/metadata-css/css-flexbox-1_dev/__dir__.ini) the new preference, then run the tests in that directory and [update the expected test results](https://github.com/servo/servo/blob/master/tests/wpt/README.md#updating-test-expectations).
* implement the `OffscreenCanvas` [constructor](https://html.spec.whatwg.org/multipage/scripting.html#dom-offscreencanvas) that creates a new canvas
* implement the [OffscreenCanvas.getContext](https://html.spec.whatwg.org/multipage/scripting.html#dom-offscreencanvas-getcontext) ignoring the WebGL requirements, using `HTMLCanvasElement.getContext` for inspiration

**Subsequent steps**:
* TODO
* part 2 - extract all relevant canvas operations from canvasrenderingcontext2d into a shared struct
* part 3 - webgl context (make canvas optional)
* part 4 - convertToBlob