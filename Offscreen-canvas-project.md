# Implement support for creating HTTP archive files from Servo sessions

**Background information**: The HTML specification defines a `<canvas>` element that can use a 2d or 3d rendering context. [A new specification](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas) was recently developed that defines a canvas that can be used without being associated with an in-page canvas element, allowing for more efficient rendering.

**Tracking issue**: https://github.com/servo/servo/issues/14627 (please ask questions here)

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 
* TODO

**Subsequent steps**:
* TODO
* part 1 - OffscreenCanvas interface and stub implementation with constructor/getContext, OffscreenCanvasRenderingContext interface and stub implementation, enable offscreen-canvas tests
* part 2 - extract all relevant canvas operations from canvasrenderingcontext2d into a shared struct
* part 3 - webgl context (make canvas optional)
* part 4 - convertToBlob