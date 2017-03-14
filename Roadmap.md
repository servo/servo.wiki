Our long-term plan is to:

 1. Incrementally replace components in Firefox with ones written in Rust and shared with Servo. 
 2. Determine product opportunities for a standalone Servo browser or embeddable library (e.g., for Android).

Our 2017 goals for Servo are:

 * Explore new areas for performance improvements
    * e.g., GPU CSS, SIMD layout, DOM wrapper fusion, transactional memory for better parallelism
 * Ship [Stylo](https://wiki.mozilla.org/Quantum#Quantum_CSS) in Firefox
 * Ship [WebRender](https://wiki.mozilla.org/Quantum#Quantum_Render) in Firefox
 * Improve web compatibility to the point where realistic benchmarking is possible
 * Make Google docs usable

## Q1 2017

Top priorities for this quarter are:
 * Support FF requirements for WebRender and Stylo
 * Implement missing APIs required for high priority web compatibility

High-level work plan for staff members:
- simon, manish & mbrubeck: stylo
- glenn: webrender
- diane: cross origin wrappers & improving SSL integration
- patrick: layout bugs & GPU font rendering
- alan: session history & navigation
- nox: document.open/close, investigate build time improvements
- ms2ger: typed arrays & script settings stack
- jack: talks, blogging, investigate perf monitoring options
- shing: supporting Stylo efforts (testing)
- emily: autolander handoff
- jdm: image loads, microtasks, progressive web measurements
- ferjm: learn :)