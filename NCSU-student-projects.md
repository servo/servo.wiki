All of these projects will require reading and writing [Rust](http://rust-lang.org/) code; see the language [guide](https://doc.rust-lang.org/nightly/book/) for an introduction. It will also often be useful to be able to read and write simple HTML/JS for understanding existing automated tests and writing your own. More documentation about Rust can be found at the [documentation hub](https://doc.rust-lang.org/nightly/index.html), and live technical support is available on [IRC](https://wiki.mozilla.org/IRC) in the #rust and #rust-beginners channels. Servo has its own [documentation](http://doc.servo.org/), too.

For any project, if you are encountering general language-related problems (e.g. compiler errors that don't make sense), consider asking for help in #rust/#rust-beginners, or in [r/rust](http://www.reddit.com/r/rust) on Reddit, or the friendly [users.rust-lang.org](http://users.rust-lang.org/) discussion forum.

For Servo-specific questions (where code is located; system architecture; questions about the projects; etc.) the [#servo IRC channel](https://wiki.mozilla.org/IRC) and the [dev-servo mailing list](https://www.mozilla.org/en-US/about/forums/#dev-servo) are excellent places to seek more help. Ensure that you have [subscribed](https://lists.mozilla.org/listinfo/dev-servo) to the mailing list before attempting to send messages to it, or they may be caught by the spam filter. Please read our guide to [contributing](https://github.com/servo/servo/blob/master/CONTRIBUTING.md) for best practices in using Git and making pull requests to the project.

#### Ideas
* [Produce HTTP archive files](HTTP-archive-support-project) based on Servo's network behaviour
* Implement the [OffscreenCanvas](Offscreen-canvas-project) API
* Implement missing webdriver commands (get basic CI working first)
* Something for devtools?
* Something for android? (keyboard support?)
* streaming webassembly (https://github.com/servo/servo/issues/21476)
* character encoding (https://github.com/servo/servo/issues/6414)
* support cloning more objects besides blob (file, arraybuffer, filelist) (https://github.com/servo/servo/issues/21715)
* webaudio nodes (StereoPanner > oscillator modes > IIR & DynamicsCompressor, maybe WaveShaperNode?)