Contact: [Josh Matthews](http://rustaceans.org/search/jdm)

Initial support for the [ServiceWorker](https://w3c.github.io/ServiceWorker/) specification was merged during GSoC [last year](http://blog.servo.org/2016/09/28/gsoc-summary/). The goal of this work is to continue implementing specific missing pieces to enable automated tests to verify Servo's implementation.

## Project breakdown

* Support [HTTPS tests](https://github.com/servo/servo/issues/6919) in Servo
* Hook up [fetch interception](https://github.com/servo/servo/issues/14306) via the [Handle Fetch](https://w3c.github.io/ServiceWorker/#handle-fetch) algorithm.
* Implement missing APIs like [ServiceWorkerContainer.ready](https://w3c.github.io/ServiceWorker/#navigator-service-worker-ready)
* Implement the worker [(lifecycle](https://w3c.github.io/ServiceWorker/#dfn-lifecycle-events) (installing/activating/updating)

Reference:
https://w3c.github.io/ServiceWorker/

Current implementation:
* [ServiceWorker](https://dxr.mozilla.org/servo/source/components/script/dom/serviceworker.rs)
* [ServiceWorkerContainer](https://dxr.mozilla.org/servo/source/components/script/dom/serviceworkercontainer.rs)
* [ServiceWorkerGlobalScope](https://dxr.mozilla.org/servo/source/components/script/dom/serviceworkerglobalscope.rs)
* [ServiceWorkerRegistration](https://dxr.mozilla.org/servo/source/components/script/dom/serviceworkerregistration.rs)
* Service worker [jobs](https://dxr.mozilla.org/servo/source/components/script/serviceworkerjob.rs)
* [ServiceWorkerManager](https://dxr.mozilla.org/servo/source/components/script/dom/serviceworker_manager.rs)
* (associated [WebIDL files](https://dxr.mozilla.org/servo/source/components/script/dom/webidls/))

## Suggestions for preparation

(Feel free to ask questions in #servo on [irc.mozilla.org](https://wiki.mozilla.org/IRC), or our [mailing list](https://www.mozilla.org/en-US/about/forums/#dev-servo)!)

* Read the existing ServiceWorkerContainer and ServiceWorkerGlobalScope implementations; try to understand them and their relation to the specifications, as well as how WebIDL works.
* Gain experience using Rust by [solving an easy issue](https://starters.servo.org). Please leave a comment saying that you're working on it.