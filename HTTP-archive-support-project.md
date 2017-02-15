# Implement support for creating HTTP archive files from Servo sessions

**Background information**: Major browsers support [creating HTTP archive files](https://confluence.atlassian.com/kb/generating-har-files-and-analysing-web-requests-720420612.html) which can be analyzed by other tools. Adding native support for this feature to Servo will allow us to compare our network performance more precisely against other browsers.

**Tracking issue**: https://github.com/servo/servo/issues/4004 (please ask questions here)

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 
* clone the [rust-har](https://github.com/servo/rust-har) repository and update the code to build with a modern version of Rust:
  * remove/replace invalid integer suffixes
  * replace box expressions with Box::new syntax
  * replace use of `serialize` crate with [serde_json](https://crates.io/crates/serde_json)
  * add a `new` constructor for the Timing/CacheEntry/Cache/Content/Entry/Request/Response/Cookie/Header structures
  * make the tests use the new constructor methods (`cargo test`)
  * add [TravisCI](https://docs.travis-ci.com/user/languages/rust/) integration

**Subsequent steps**:
* Store a vector of `har::Page` in [Constellation](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/constellation/constellation.rs#141)
  * when a new pipeline is created (`Constellation::new_pipeline`), add an entry to this vector using the pipeline ID as the page's unique id
* Store a vector of `har::Entry` values in [CoreResourceManager](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/net/resource_thread.rs#290), wrapped inside `Arc` and `Mutex` types to allow other threads to manipulate the vector
  * add a `Arc<Mutex<Vec<har::Entry>>>` member to the `FetchContext` structure, and initialize it from the resource manager's new field
  * in [http_fetch](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/net/http_loader.rs), create a new `har::Request` instance based on the values available from the [request](http://doc.servo.org/net_traits/request/struct.Request.html) variable
  * before step 5 of `http_fetch`, create a new `har::Response` value based on the values available from the [response](http://doc.servo.org/net_traits/response/struct.Response.html) variable
  * create a new `har::Entry` value and append it to the vector stored in `FetchContext`, using the request's `pipeline_id` field as the `pageref` value to associate it with the pages stored in the `Constellation`
* add a [command line flag](https://dxr.mozilla.org/servo/source/components/config/opts.rs) that controls whether to store HAR data and write it out to a file before quitting. The flag should accept a filename argument to write it out to.
  * during `Constellation::handle_shutdown` as part of the `CoreResourceMsg::Exit` message send the vector of `har::Page` values
  * when the resource thread receives this message (`CoreResourceManager::process_msg`), if the option to log HAR data is enabled then create a `har::Log` value combining the Page and Entry values and write it to the file specified in the command line argument