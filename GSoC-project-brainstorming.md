## Student project ideas
* Continue ServiceWorker implementation
  * [support HTTPS tests](https://github.com/servo/servo/issues/6919), run whole SW testsuite
  * FetchEvent
  * Cache
  * Client APIs
* [OffscreenCanvas](https://github.com/servo/servo/issues/14627)
  * [transferrable object](https://github.com/servo/servo/issues/15021) support for postMessage
  * actual canvas API
  * synchronization
* Accessibility experiments
  * implementing web-exposed accessibility API
  * [high level documentation](https://github.com/WICG/aom/blob/master/explainer.md)
  * [API sketch](https://wicg.github.io/a11yapi/)
* [CustomElements](https://html.spec.whatwg.org/multipage/scripting.html#custom-elements)
* Responsive images
  * finish up implementation of spec-conforming image loads
  * `<source>`, `<picture>`, `sizes`, `srcset`
* [MIR safe rooting analysis](https://github.com/servo/servo/issues/14902)
  * concerns: not enough work for gsoc; might be necessary sooner.
* [HTTP archive support](https://github.com/servo/servo/issues/4004)
* [areweslimyet](https://github.com/servo/servo/issues/5762) and [arewefastyet](https://github.com/servo/servo/issues/5810) for Servo
* [off main thread HTML parsing](https://github.com/servo/servo/issues/3847)
* [WebAnimations](https://w3c.github.io/web-animations/)

## Intern project ideas

* build a complex non-browser app in a Servo-based runtime
* [HTTP memory cache](https://github.com/servo/servo/issues/12972) and post-processed resource attachments
* Form widgets (eg. layout and interaction for `<select>`)
* [Progressive web metrics](https://groups.google.com/forum/#!searchin/mozilla.dev.servo/pwm%7Csort:relevance/mozilla.dev.servo/LSWE3MdUGY4/qtP8KoHaBwAJ)
* Integrate [Fathom](https://github.com/mozilla/fathom) into Servo and create rules that identify interstitial popups
* implement tracking for the cause of reflow by capturing JS stacks, and build tools that report the results
* Android embedding MVP - location bar, back/forward UI, on screen keyboard, etc.
* Refresh driver (rather than "make a display list every turn of the event loop")
* Event loop [introspection](https://github.com/servo/servo/issues/9881)
* [Port DMD](https://github.com/servo/servo/issues/11559#issuecomment-273039322) to Rust and integrate it into Servo