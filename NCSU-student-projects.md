All of these projects will require reading and writing [Rust](http://rust-lang.org/) code; see the language [guide](https://doc.rust-lang.org/nightly/book/) for an introduction. It will also often be useful to be able to read and write simple HTML/JS for understanding existing automated tests and writing your own. More documentation about Rust can be found at the [documentation hub](https://doc.rust-lang.org/nightly/index.html), and live technical support is available on [IRC](https://wiki.mozilla.org/IRC) in the #rust and #rust-beginners channels. Servo has its own [documentation](http://doc.servo.org/), too.

For any project, if you are encountering general language-related problems (e.g. compiler errors that don't make sense), consider asking for help in #rust/#rust-beginners, or in [r/rust](http://www.reddit.com/r/rust) on Reddit, or the friendly [users.rust-lang.org](http://users.rust-lang.org/) discussion forum.

For Servo-specific questions (where code is located; system architecture; questions about the projects; etc.) the [#servo IRC channel](https://wiki.mozilla.org/IRC) and the [dev-servo mailing list](https://www.mozilla.org/en-US/about/forums/#dev-servo) are excellent places to seek more help. Ensure that you have [subscribed](https://lists.mozilla.org/listinfo/dev-servo) to the mailing list before attempting to send messages to it, or they may be caught by the spam filter. Please read our guide to [contributing](https://github.com/servo/servo/blob/master/CONTRIBUTING.md) for best practices in using Git and making pull requests to the project.

### Projects

* Implement the [ImageBitmap](https://github.com/servo/servo/wiki/Implement-ImageBitmap-project) web API
* Implement [charset prescanning](https://github.com/servo/servo/wiki/Implement-HTML-charset-parsing-project) for the HTML parser
* Implement support for [WebWorker module scripts](https://github.com/servo/servo/wiki/Implement-worker-modules)

#### Project ideas
* Implement offscreen canvas blobs, control transfers, and committing
* Implement headless mode on Windows via ANGLE
* Implement subset of [webrtc data channels](https://w3c.github.io/webrtc-pc/#dom-rtcdatachannel)
* Implement support for [dynamic module imports](https://github.com/servo/servo/issues/25439) and/or [worker modules](https://github.com/servo/servo/issues/23308) (check with cybai)