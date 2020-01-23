Major features:
* Document unload
* 2d canvas
  * text APIs
  * dashing
  * path2d
  * focus
* shadow DOM
  * slots (https://github.com/servo/servo/issues/23590)
  * event retargetting (https://github.com/servo/servo/issues/23591)
* forms
  * `<select>` (https://github.com/servo/servo/issues/3551)
  * input type=range
  * native widgets
* scroll bars
* Sequential focus navigation (https://github.com/servo/servo/issues/3982)
* IndexedDB (https://github.com/servo/servo/issues/6963)
* OffscreenCanvas (https://github.com/servo/servo/issues/14627)
  * transferring control
  * committing
  * blobs
* CSP (https://github.com/servo/servo/issues/4577)
  * ??? some subset is implemented
* iframe sandbox 
* ReadableStream (https://github.com/servo/servo/issues/21482)
* Cross-origin wrappers (https://github.com/annevk/html-cross-origin-objects)
* SharedWorker (https://github.com/servo/servo/issues/7458)
* ServiceWorker (https://github.com/servo/servo/issues/11091)
* Selection (https://github.com/servo/servo/issues/7492)
* module scripts
  * dynamic module imports
  * worker modules
* SVG (https://github.com/servo/servo/issues/12973)
* MathML (https://github.com/servo/servo/issues/2165)
* window getter (https://github.com/servo/servo/pull/19904)
* document encoding (https://github.com/servo/servo/issues/6414)
* OverrideBuiltins (https://heycam.github.io/webidl/#OverrideBuiltins)
* SharedArrayBuffer
* WebGL 2
  * large parts of it
* WebRTC
  * peer connections
  * ??? many other pieces
* audit uses of DOM objects' associated realm vs. incumbent global's realm

DOM-adjacent features:
* accessibility
* multiprocess
  * media acceleration
* network
  * TLS changes
  * nail down cookie implementation
* devtools
  * layout inspector integration
  * cleaning up network monitoring data
  * JS debugger integration
  * style editor integration
  * storage viewer
  * performance tool integration