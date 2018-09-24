# Implement support for several missing WebAudio node types

**Background information**: Major browsers support [the WebAudio standard](https://www.html5rocks.com/en/tutorials/webaudio/intro/) which can be used to create complex media playback applications from low-level building blocks. Servo is a new, experimental browser that supports some of these building blocks (called audio nodes); the goal of this project is to to improve compatibility with web content that relies on the WebAudio API by implementing missing pieces of incomplete node types (OscillatorNode) along with entire missing nodes (ConstantSourceNode, StereoPannerNode, IIRFilterNode).

**Tracking issue**: (please ask questions in these issues)
* https://github.com/servo/servo/issues/21803 (ConstantSourceNode)
* https://github.com/servo/servo/issues/21797 (StereoPannerNode)
* https://github.com/servo/media/issues/42 (oscillator node types)
* https://github.com/servo/servo/issues/21798 (IIRFilterNode)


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
* create a new example program for the media crate that exercises the different oscillator types. There will be no difference in sound yet.
* implement the processing algorithm for the different oscillator types so that the example program sounds correct.
* implement the missing ConstantSource node type in a new `constant_source.rs` file that produces a constant tone based a stored value that can be modified (use the [GainNode](https://github.com/servo/media/blob/master/audio/src/gain_node.rs) implementation as a model)
* create the DOM interface for ConstantSourceNode and implement the [`createConstantSource`](https://github.com/servo/servo/blob/master/components/script/dom/webidls/BaseAudioContext.webidl#L34) API for [BaseAudioContext](https://github.com/servo/servo/blob/master/components/script/dom/baseaudiocontext.rs)
* connect the DOM interface to the underlying backend node by [processing](https://github.com/servo/media/blob/3292937b8bec7daed12b2f1b5739eb293610f5a2/audio/src/render_thread.rs#L131-L152) the unimplemented message type.


**Subsequent steps**:
* implement the backend for StereoPannerNode in the media crate by creating a new node implementation using [`PannerNode`](https://github.com/servo/media/blob/master/audio/src/panner_node.rs) as a guide. The processing algorithm is described in the [specification](https://webaudio.github.io/web-audio-api/#stereopanner-algorithm). Create a runnable example based on [the example](https://github.com/servo/media/blob/master/examples/panner.rs) for PannerNode.
* create the DOM interface for StereoPannerNode and implement the [`createStereoPannerNode`](https://github.com/servo/servo/blob/master/components/script/dom/webidls/BaseAudioContext.webidl#L46) API for [BaseAudioContext](https://github.com/servo/servo/blob/master/components/script/dom/baseaudiocontext.rs)
* create the DOM interface for IIRFilterNode and implement the `createIIRFilterNode` API for BaseAudioContext.
* implement the backend for IIRFilterNode based on the specification's [processing model](https://webaudio.github.io/web-audio-api/#IIRFilterNode-filter-definition) and create a runnable example.
