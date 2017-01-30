Contact: [Josh Matthews](http://rustaceans.org/search/jdm)

The HTML parser currently in use in Servo is synchronous. This means that parsing HTML content and evaluating JavaScript are often entangled, which prevents optimizations such as speculatively continuing to parse HTML content at the same time. The goal of this project is to make it possible to run the HTML parser in a separate thread and process the results in the original thread at a later time.

## Project breakdown

* TODO (some info at https://github.com/servo/servo/issues/3847)

Reference:
https://hsivonen.fi/speculative-html5-parsing/

Current implementation:
* TODO (links to relevant existing code)

## Suggestions for preparation

(Feel free to ask questions in #servo on [irc.mozilla.org](https://wiki.mozilla.org/IRC), or our [mailing list](https://www.mozilla.org/en-US/about/forums/#dev-servo)!)

* TODO
* Gain experience using Rust by [solving an easy issue](https://starters.servo.org). Please leave a comment saying that you're working on it.