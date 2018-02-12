Contact: [Josh Matthews](jmatthews@mozilla.com)

The majority of the implementation of Servo's supported DOM APIs and JavaScript integration lives in a single Rust [crate](https://doc.rust-lang.org/book/first-edition/crates-and-modules.html) - the [script crate](https://github.com/servo/servo/blob/master/components/script/). When compiling Servo, the large amount of hand-written code is combined with a _huge_ amount of code that is [generated](https://github.com/servo/servo/tree/master/components/script/dom/bindings/codegen) during the build process. This causes the build to be quite slow, as well as consume [enormous amounts of memory](https://github.com/servo/servo/issues/1799#issuecomment-251500276). The goal of this project is to experiment with splitting the script crate up into at least one other crate, by identifying the complex dependencies between modules and prototyping ways to break them. In an ideal world, all of the code that is generated would exist by itself in `components/script_codegen/`, and all of the hand-written code would exist in `components/script/`.

## Project breakdown

* Rather than working directly in Servo's code, create a repository with a minimal representative sample that only includes pre-generated and handwritten code. This will allow for more efficient experimentation than rebuilding Servo over and over.
* Manually apply the ideas described in [the github issue](https://github.com/servo/servo/issues/1799) to the representative sample
* Identify any unexpected problems; report benchmarks on memory usage and compilation time
* Continue expanding the representative sample to include other dependencies that Servo relies on
* In parallel, using another representative sample that includes code generation, apply the same techniques and figure out how to incorporate them into the code generation that Servo relies upon
* By the end of the project, create a plan for how the prototypes and experiments could be applied to Servo itself in a meaningful way

## Suggestions for preparation

(Feel free to ask questions in #servo on [irc.mozilla.org](https://wiki.mozilla.org/IRC), or our [mailing list](https://www.mozilla.org/en-US/about/forums/#dev-servo)!)

* Try to split our [sample project](https://github.com/jdm/gsoc2018-challenge) to experiment with the techniques you will need to use for this project. Push a branch to github with your changes and include a link with your GSoC application.
* Learn about the complex dependencies that exist between the code in `components/script/dom` and other pieces in `components/script/`.
* Learn about the [relationship](https://doc.servo.org/script/dom/index.html#adding-a-new-dom-interface) between the IDL interfaces in `components/script/dom/webidls/` and the Rust implementations in `components/script/dom/`.
* Practice splitting one crate into two. Become familiar with using [traits](https://doc.rust-lang.org/book/second-edition/ch10-00-generics.html) to [separate](https://github.com/servo/servo/commit/4b7cb2080e37a8992eb95824753829a36810522f) the declaration of a data structure from the implementation of methods. [Another example.](https://github.com/servo/servo/commit/092507d23cfae6e249a7630190fa7e64b92603e4#diff-c1a4ec4b8617b9ab25a71ada66187521)
* Become familiar with the usage of [associated types](https://doc.rust-lang.org/book/first-edition/associated-types.html) in traits, which are important for one of the proposed [solutions](https://github.com/servo/servo/issues/1799#issuecomment-266171637).
* Read some of the generated code that is created by CodegenRust.py in `target/debug/build/script-[hash]/out/Bindings/` and `target/debug/build/script-[hash]/out/Bindings/*.rs` to better understand the kind of dependencies that currently exist in the generated code.

## Important note

[The github issue](https://github.com/servo/servo/issues/1799) contains a lot of speculation and ideas that have never been attempted at this scale. It is entirely possible that during this project we will end up encountering a problem that cannot be solved! This is still a valuable result, and will not count as a failure of the project or the student. If this ends up happening, we will discuss what to do instead for the remaining time in GSoC so the time is still spent productively.