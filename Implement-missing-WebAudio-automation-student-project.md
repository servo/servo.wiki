# Implement support for missing WebAudio automation

**Background information**: Major browsers support [the WebAudio standard](https://www.html5rocks.com/en/tutorials/webaudio/intro/) which can be used to create complex media playback applications from low-level building blocks. Servo is a new, experimental browser that supports some of these building blocks (called audio nodes); the goal of this project is to implement some missing audio processing algorithms and interfaces to improve compatibility with existing multimedia content on the web.

**Tracking issue**: (please ask questions in these issues)
* https://github.com/servo/media/issues/204 (value curve automation)
* https://github.com/servo/servo/issues/22897 (JS API for value curves)
* https://github.com/servo/servo/issues/22898 (missing APIs for AudioListener)
* https://github.com/servo/media/issues/205 (wave shaper node)

**Useful references**:
* [Setup](https://github.com/servo/media#servo-media) for modifying the standalone media backend implementation
* [Implementation](https://github.com/servo/media/tree/master/audio/src) of audio node processing algorithms
* [Runnable examples](https://github.com/servo/media/blob/master/examples) of audio node processing algorithms
* [Example](https://github.com/servo/servo/pull/21750) pull request implementing a missing node type in Servo ([another example](https://github.com/servo/servo/pull/21712))
* [Example](https://github.com/servo/media/pull/131) pull request implementing the processing backend for a missing node type
* [Setup](https://github.com/servo/servo/#the-servo-parallel-browser-engine-project) for making changes to Servo's code
* [Documentation](https://doc.servo.org/script/dom/index.html#adding-a-new-dom-interface) for introducing new WebIDL-based DOM interfaces to Servo
* [Documentation](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#overriding-dependencies) for integrating a version of `servo-media` that contains your local changes into your local Servo build


**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions
* Add the new ValueCurveAtTime automation event and implement the processing algorithm for it (per [the github issue](https://github.com/servo/media/issues/204))
* Create an example program (in `examples/`) that demonstrates this automation being applied to an oscillator node


**Subsequent steps**:
* Implement the missing JS API for `setValueCurveAtTime` per [the github issue](https://github.com/servo/servo/issues/22897)
* Implement the missing `setPosition` and `setOrientation` APIs per [the github issue](https://github.com/servo/servo/issues/22898)
* [update](https://github.com/servo/servo/blob/master/tests/wpt/README.md#updating-test-expectations) the expected test results for [the relevant tests](https://github.com/servo/servo/tree/4ac5b8a3aea5df3bf374dcfdb22c34f5ff0bafe8/tests/wpt/web-platform-tests/webaudio/the-audio-api/)
* implement the backend for [WaveShaperNode](https://webaudio.github.io/web-audio-api/#waveshapernode) in the media crate by creating a new node implementation using [`BiquadFilterNode`](https://github.com/servo/media/blob/master/audio/src/biquade_filter_node.rs) as a guide. Create an example program that demonstrates the effect in practice.