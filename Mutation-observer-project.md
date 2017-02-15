# Implement MutationObserver API

**Background information**: The DOM standard defines a [MutationObserver API](https://dom.spec.whatwg.org/#mutation-observers) that allows web content to receive callbacks when the page contents are mutated. The goal of this work is to implement the fundamental pieces required to support this API.

**Tracking issue**: https://github.com/servo/servo/issues/6633 (please ask questions here)

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 
* [create](http://doc.servo.org/script/dom/index.html#adding-a-new-dom-interface) the [MutationObserver](https://dom.spec.whatwg.org/#mutationobserver) and [MutationRecord](https://dom.spec.whatwg.org/#mutationrecord) interfaces with stub method implementations
  * hide the new interfaces by default by adding a `[Pref="dom.mutation_observer.enabled"]` attribute to each one and add a corresponding preference to `resources/prefs.json`
* add a `__dir__.ini` file to `tests/wpt/web-platform-tests/dom/nodes/` which [enables](https://dxr.mozilla.org/servo/source/tests/wpt/metadata-css/css-flexbox-1_dev/__dir__.ini) the new preference, then run the tests in that directory and [update the expected test results](https://github.com/servo/servo/blob/master/tests/wpt/README.md#updating-test-expectations).
* add a vector of `MutationObserver` objects as a member of [ScriptThread](https://github.com/servo/servo/blob/3c8daca772aacf59bffdff32b017f8029437a85e/components/script/script_thread.rs#L397)
* implement the `MutationObserver` [constructor](https://dom.spec.whatwg.org/#dom-mutationobserver-mutationobserver)

**Subsequent steps**:
* add support for mutation observer microtasks
  * add a `mutation_observer_compound_microtask_queued` member to `ScriptThread`
  * implement the [queue a mutation observer compound microtask](https://dom.spec.whatwg.org/#queue-a-mutation-observer-compound-microtask) algorithm by adding a new variant to the [Microtask](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/script/microtask.rs#29) enum for mutation observers
  * implement the [notify mutation observers](https://dom.spec.whatwg.org/#notify-mutation-observers) algorithm (ignoring the specific text about "execute a compound microtask") using the vector of observers previously added to ScriptThread
* add support for observing specific mutations
  * add a vector of `MutationObserver` objects to Node
  * implement [MutationObserver.observe](https://dom.spec.whatwg.org/#dom-mutationobserver-observe) (step 7 and 8 mean "replace an existing matching entry with the new options, or add a new entry if there is no match")
  * implement the [queue a mutation record](https://dom.spec.whatwg.org/#queue-a-mutation-record) algorithm
  * make [changing](https://dom.spec.whatwg.org/#concept-element-attributes-change)/[appending](https://dom.spec.whatwg.org/#concept-element-attributes-append)/[removing](https://dom.spec.whatwg.org/#concept-element-attributes-remove)/[replacing](https://dom.spec.whatwg.org/#concept-element-attributes-replace) an attribute queue a mutation record via [Attr::set_value](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/script/dom/attr.rs#171), [Element::push_attribute](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/script/dom/element.rs#955), and [Element::remove_first_matching_attribute](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/script/dom/element.rs#1077)