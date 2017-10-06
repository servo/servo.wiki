# Implement Microdata API

**Background information**: The WHATWG HTML standard defines a [Microdata API](https://html.spec.whatwg.org/multipage/microdata.html) that allows authors to embed machine-readable metadata in web content. The goal of this work is to implement the fundamental pieces required to support this API.

**Tracking issue**: https://github.com/servo/servo/issues/18528 (please ask questions here)

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 
* [edit](http://doc.servo.org/script/dom/index.html#adding-a-new-dom-interface) the HTMLElement interface to add the [itemscope](https://html.spec.whatwg.org/multipage/microdata.html#attr-itemscope) and [itemprop](https://html.spec.whatwg.org/multipage/microdata.html#attr-itemscope) attributes.
* Implement stub methods for the attributes in `components/script/dom/htmlelement.rs`.
* hide the new attributes by default by adding a `[Pref="dom.microdata.enabled"]` attribute to each one in the WebIDL file and add a corresponding preference to `resources/prefs.json`
* create new directories `tests/wpt/mozilla/tests/mozilla/microdata` and `tests/wpt/mozilla/meta/mozilla/microdata` which will include any tests you write.
* add a `__dir__.ini` file to `tests/wpt/mozilla/meta/mozilla/microdata` which [enables](https://dxr.mozilla.org/servo/source/tests/wpt/metadata-css/css-flexbox-1_dev/__dir__.ini) the new preference.
* tests can now be [added](https://github.com/servo/servo/blob/master/tests/wpt/README.md#writing-new-tests) to `tests/wpt/mozilla/tests/mozilla/microdata`.
* implement the microdata attributes, by adding fields to the `HTMLElement` for `itemscope` and `itemprop`.

**Subsequent steps**:
* implement and test the algorithm to [extract JSON](https://html.spec.whatwg.org/multipage/microdata.html#extracting-json) from microdata.
* implement and test the algorithm to [extract a vCard](https://html.spec.whatwg.org/multipage/microdata.html#extracting-a-vcard) from microdata.
* use these algorithms to extract metadata from each page after it finishes loading and send it to the compositor
* notify any embedding code of the newly-extracted metadata
* modify the [servoshell](https://github.com/paulrouget/servoshell/) embedding to use the new notification and create a vCard file if available