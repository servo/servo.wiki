# Implement support for creating HTTP archive files from Servo sessions

**Background information**: Major browsers support [creating HTTP archive files](https://confluence.atlassian.com/kb/generating-har-files-and-analysing-web-requests-720420612.html) which can be analyzed by other tools. Adding native support for this feature to Servo will allow us to compare our network performance more precisely against other browsers.

**Tracking issue**: https://github.com/servo/servo/issues/4004 (please ask questions here)

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions
* add the [rust-har library](https://github.com/servo/rust-har) as a [dependency](http://doc.crates.io/specifying-dependencies.html#specifying-dependencies-from-git-repositories) of the [net_traits](https://dxr.mozilla.org/servo/source/components/net_traits) component
* define an [enum](https://doc.rust-lang.org/book/second-edition/ch06-00-enums.html) that represents either a filename or an [IpcSender](https://doc.servo.org/ipc_channel/ipc/struct.IpcSender.html) that can send a vector of [har::Log](https://github.com/servo/rust-har/blob/fca404c3726b967fc7dd2e613a3cb2532b85cf7f/src/lib.rs#L16) values
* using the new enum, add a new optional member to [ResourceChannelManager](https://dxr.mozilla.org/servo/source/components/net/resource_thread.rs) that is initialized via create_resource_threads
* modify the [CoreResourceMsg::Exit](https://doc.servo.org/net_traits/enum.CoreResourceMsg.html) message to contain an optional vector of [har::Page](https://github.com/servo/rust-har/blob/master/src/lib.rs#L108) values
* add a [command line flag](https://dxr.mozilla.org/servo/source/components/config/opts.rs) that controls whether to store HAR data. The flag should accept a filename argument.
* using this new global option, pass an appropriate argument when calling `new_resource_threads` in [create_constellation](https://dxr.mozilla.org/servo/source/components/servo/lib.rs)
* when processing the [CoreResourseMsg::Exit](https://dxr.mozilla.org/servo/source/components/net/resource_thread.rs) message, send an empty vector or write an empty vector as JSON to an appropriate file depending on the member variable that was added earlier


**Subsequent steps**:
* Store a vector of `har::Page` in [Constellation](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/constellation/constellation.rs#141)
  * when a new pipeline is created (`Constellation::new_pipeline`), add an entry to this vector using the pipeline ID as the page's unique id
* Store a vector of `har::Entry` values in [CoreResourceManager](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/net/resource_thread.rs#290), wrapped inside `Arc` and `Mutex` types to allow other threads to manipulate the vector
  * add a `Arc<Mutex<Vec<har::Entry>>>` member to the `FetchContext` structure, and initialize it from the resource manager's new field
  * in [http_fetch](https://dxr.mozilla.org/servo/rev/216a89f7766dd366c4afbeae42cf6e1fb4f67349/components/net/http_loader.rs), create a new `har::Request` instance based on the values available from the [request](http://doc.servo.org/net_traits/request/struct.Request.html) variable
  * before step 5 of `http_fetch`, create a new `har::Response` value based on the values available from the [response](http://doc.servo.org/net_traits/response/struct.Response.html) variable
  * create a new `har::Entry` value and append it to the vector stored in `FetchContext`, using the request's `pipeline_id` field as the `pageref` value to associate it with the pages stored in the `Constellation`
  * during `Constellation::handle_shutdown` as part of the `CoreResourceMsg::Exit` message send the vector of `har::Page` values
  * when the resource thread receives this message (`CoreResourceManager::process_msg`), if there is a vector present then combine the provided Page and member Entry values and process them according to the member variable (either sending them on the channel or writing them to a file)
* [add a unit test](https://dxr.mozilla.org/servo/rev/bbb5c8436edb89235fe030e8dc965b9bef43c071/tests/unit/net/resource_thread.rs#16-24) to ensure that the resource thread logs the HAR information correctly:
  * create a resource manager with an IpcSender as the HAR output
  * [start an HTTP server](https://dxr.mozilla.org/servo/source/tests/unit/net/fetch.rs#82-87) and fetch a URL from it by sending a CoreResourceMsg::Fetch message to the resource manager
  * Once the fetch is complete, send the exit message to the resource manager with a har::Page value for the single fetch (acting as the Constellation)
  * assert that the expected har::Log value is received from the resource thread