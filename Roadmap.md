Our long-term plan is to:

 1. Incrementally replace components in Firefox with ones written in Rust and shared with Servo. 
 2. Determine product opportunities for a standalone Servo browser or embeddable library (e.g., for Android).

Our 2018 goals for Servo are:

 * Explore new areas for performance improvements
    * e.g., GPU CSS, SIMD layout, DOM wrapper fusion, transactional memory for better parallelism
 * Ship [WebRender](https://wiki.mozilla.org/Quantum#Quantum_Render) in Firefox
 * Prepare the layout implementation for Firefox integration
 * Integrate [PathFinder](https://github.com/pcwalton/pathfinder/) into WebRender
 * Validate ongoing long-term experiments in the DOM implementation
 * Implement new mixed reality features and upcoming standards

## Q1 2018

Top priorities for this quarter are:
* Support FF requirements for WebRender
* Quantitatively evaluate the trade-offs for long-term DOM design choices
* Propose FF integration paths for isolated DOM components
