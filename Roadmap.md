Our long-term plan is to:

 1. Incrementally replace components in Firefox with ones written in Rust and shared with Servo. 
 2. Determine product opportunities for a standalone Servo browser or embeddable library (e.g., for Android).

Our 2019 goals for Servo - especially the Mozilla staff - are [aligned with](https://blog.servo.org/2018/03/09/servo-and-mixed-reality/) the Mixed Reality efforts at Mozilla:
 * Higher quality text rendering with WebRender and Pathfinder, originally designed for desktop but now tuned for VR and AR hardware.
 * Expanding the set of VR/AR platforms that can run Servo natively
 * Contributing to new standards such as as [WebXR](https://github.com/immersive-web/), based on implementation experience on new platforms
 * Achieving competitive performance and compatibility of new and existing mixed reality web content

There are also existing areas that we will continue to work on:
 * Ship [WebRender](https://wiki.mozilla.org/Quantum#Quantum_Render) in Firefox
 * Integrate [PathFinder](https://github.com/pcwalton/pathfinder/) into WebRender
 * Validate ongoing long-term experiments in the DOM implementation
 * Explore new implementations for layout that are performance and maintainable

Ongoing activities are best followed at the [projects](https://github.com/servo/servo/projects) pages, which will hold the backlog of work and related tasks.
