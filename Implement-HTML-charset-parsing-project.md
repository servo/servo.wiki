**Background information**: Major browsers support parsing HTML content that does not provide an HTTP `Content-Encoding` header but declares it inline in the page in a `<meta>` element instead. This causes the bytes of the page to be reinterpreted in the requested [character encoding](https://en.wikipedia.org/wiki/Character_encoding). The goal of this project is to implement support for this delayed encoding interpretation in Servo as well, which will increase the [number of passing tests](https://github.com/servo/servo/issues/24898) and improve compatibility with existing web content that relies on this feature.
https://html.spec.whatwg.org/multipage/parsing.html#encoding-sniffing-algorithm

**Tracking issue**: (please ask questions in these issues)
* https://github.com/servo/html5ever/issues/18
* https://github.com/servo/servo/issues/24898

**Useful references**:
* [Guide](https://github.com/servo/servo/blob/master/docs/HACKING_QUICKSTART.md) to getting Servo building
* [Documentation](https://doc.servo.org/) for types and modules inside Servo

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions
* create a new `prescan.rs` module in the [html5ever repository](https://github.com/servo/html5ever/tree/master/html5ever/src) and implement the [byte stream prescanning algorithm](https://html.spec.whatwg.org/multipage/parsing.html#prescan-a-byte-stream-to-determine-its-encoding).
  * add a new public function which accepts a [`&[u8]`](https://doc.rust-lang.org/std/primitive.slice.html) argument and returns `Result<&'static Encoding, AbortReason>` where AbortReason is an [enum](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html) representing  `not enough bytes` or `no encoding detected within the first 1024 characters`.
  * use [Encoding::for_label](https://docs.rs/encoding_rs/0.8.22/encoding_rs/struct.Encoding.html#method.for_label) to convert a named charset into an Encoding value
* add [unit tests](https://doc.rust-lang.org/book/ch11-01-writing-tests.html) that cover success and failure cases for the algorithm (use `cargo test prescan` to run tests defined in the new `prescan.rs` module)

**Subsequent steps**:
* Integrate the new prescan algorithm into Servo's HTML parser implementation following [the encoding sniffing algorithm](https://html.spec.whatwg.org/multipage/parsing.html#encoding-sniffing-algorithm):
  * add a [Cargo override](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#overriding-dependencies) that uses the locally-modified version of html5ever in Servo's [Cargo.toml](https://github.com/servo/servo/blob/master/Cargo.toml)
  * modify `components/script/dom/servoparser/mod.rs` to create an enum with two states - `Prescanning(Vec<u8>)` and `Detected(NetworkDecoder)`, and replace the `network_decoder` field with this enum
  * in `push_bytes_input_chunk`, if the prescanning case is active then perform prescanning on any existing buffer along with the newest chunk, transitioning into the Detected phase if prescanning completes (and updating the associated Document's encoding with the detected encoding) (step 4)
  * if prescanning does not complete, no parsing should occur in `parse_bytes_chunk`
  * modify `new_inherited` to accept an `Option<&'static Encoding>` argument, which is used as an override that avoids prescanning any input (step 3)
  * when prescanning completes with no detected encoding, check document's browsing context's parent's document's encoding (step 5)
* Verify the [failing automated tests](https://github.com/servo/servo/issues/24898) pass with the new parser changes