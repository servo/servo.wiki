Contact: [Josh Matthews](http://rustaceans.org/search/jdm)

The HTML parser currently in use in Servo is synchronous. This means that parsing HTML content and evaluating JavaScript are often entangled, which prevents optimizations such as speculatively continuing to parse HTML content at the same time. The goal of this project is to make it possible to run the HTML parser in a separate thread and process the results in the original thread at a later time.

## Project breakdown

* Make Servo's parser create a stream of events instead of executing actions immediately (see [experiment](https://github.com/jdm/servo/tree/asyncparse))
* Provide synchronous or asynchronous interface to parser
* Implement checkpoints in the parser that allow re-parsing from a previous location and state
* Support speculatively continuing to parse input while the parser is blocked waiting
* Preload images encountered during speculative parsing

Reference:

* [Background information](https://github.com/servo/servo/issues/3847) in issue tracker.
* [Information](https://hsivonen.fi/speculative-html5-parsing/) about Firefox's implementation

Current implementation:
* [Parser infrastructure](https://dxr.mozilla.org/mozilla-central/source/servo/components/script/dom/servoparser/mod.rs)
* [HTML parser](https://dxr.mozilla.org/mozilla-central/source/servo/components/script/dom/servoparser/html.rs) actions
* [html5ever](https://github.com/servo/html5ever/) HTML parser library

## Suggestions for preparation

(Feel free to ask questions in #servo on [irc.mozilla.org](https://wiki.mozilla.org/IRC), or our [mailing list](https://www.mozilla.org/en-US/about/forums/#dev-servo)!)

* Add `println!()` calls to the HTML parser actions to understand how they interact with parsing an HTML document
* File issues about [inadequate documentation](http://doc.servo.org/html5ever/index.html) related to the HTML parser if anything is unclear
* Gain experience using Rust by [solving an easy issue](https://starters.servo.org). Please leave a comment saying that you're working on it.