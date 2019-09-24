# Support asynchronous WebAssembly compilation

**Background information**: Major browsers support [the WebAssembly standard](https://webassembly.org/) which can be used to implement performance-sensitive sandboxed applications. Servo is a new, experimental browser that supports synchronously compiling and executing WebAssembly code, but does not yet support asynchronous compilation. This means that the entire WebAssembly program must be fetched before compilation can begin, which leads to longer time loading pages that run WebAssembly programs than in other web browsers. The goal of this work is to support compiling WebAssembly programs asynchronously so compilation can begin while the program is still being fetched from the network.

**Tracking issue**: (please ask questions in these issues)
* https://github.com/servo/servo/issues/21476


**Useful references**:
* [Guide](https://github.com/servo/servo/blob/master/docs/HACKING_QUICKSTART.md) to getting Servo building 
* [Specification](https://webassembly.github.io/spec/web-api/index.html#streaming-modules) for compiling a streaming WebAssembly program
* [Demo](https://wasm.bootcss.com/demo/Tanks/) of an asynchronously loaded WebAssembly program
* Equivalent implementation in Firefox:
  * [JS engine callback setup](https://searchfox.org/mozilla-central/rev/153feabebc2d13bb4c29ef8adf104ec1ebd246ae/dom/base/nsJSEnvironment.cpp#2491-2493)
  * [Response promise interactions](https://searchfox.org/mozilla-central/rev/153feabebc2d13bb4c29ef8adf104ec1ebd246ae/dom/fetch/FetchUtil.cpp#455-540)
  * [Streaming handling](https://searchfox.org/mozilla-central/rev/153feabebc2d13bb4c29ef8adf104ec1ebd246ae/dom/fetch/FetchUtil.cpp#298-445)
* [Documentation](https://doc.servo.org/) for types and modules inside Servo

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions
* 

**Subsequent steps**:
