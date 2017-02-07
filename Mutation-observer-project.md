# Implement MutationObserver API

**Background information**: The DOM standard defines a [MutationObserver API](https://dom.spec.whatwg.org/#mutation-observers) that allows web content to receive callbacks when the page contents are mutated. The goal of this work is to implement the fundamental pieces required to support this API.

**Tracking issue**: https://github.com/servo/servo/issues/6633 (please ask questions here)

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 
* TODO

**Subsequent steps**:
* TODO
* part 1 - interface and implementation stub
  * MutationObserver and MutationRecord
  * add vector of observers to ScriptThread, and mutation_observer_compound_microtask_queued flag
  * implement MutationObserver constructor
  * add vector of observers to Node
  * add vector of nodes to MutationObserver
  * implement MutationObserver.observe
* part 2
  * add MutationObserver variant to Microtask enum
  * implement ScriptThread::queue_a_mutation_observer_compound_microtask
  * implement ScriptThtead::notify_mutation_observers
  * make modifying an element’s attributes queue a mutation record