# Improve cookie and referrer policy implementations

**Background information**: Servo supports [HTTP cookies](https://en.wikipedia.org/wiki/HTTP_cookie) and parts of the [Referrer-Policy](https://blog.mozilla.org/security/2015/01/21/meta-referrer/) web standard. The goal of this project is to implement newer, more secure standards, and complete missing pieces of existing ones, in order to increase the security available to users of the Servo browser. The work will encompass adding "strict" variations of existing referrer policies, implementing a maximum number of cookies per host, and restricting insecure cookies from overwriting secure ones. 

**Initial steps**:
* compile Servo and ensure that it runs on `tests/html/about-mozilla.html`
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe first!) introducing your group and asking any necessary questions
* implement [strict-origin](https://w3c.github.io/webappsec-referrer-policy/#referrer-policy-strict-origin) and [strict-origin-when-cross-origin](https://w3c.github.io/webappsec-referrer-policy/#referrer-policy-strict-origin-when-cross-origin) referrer policies (see `determine_request_referrer` and `determine_policy_for_token`)
* <strike>support [multiple policy values](https://github.com/hyperium/hyper/issues/882) in `Referrer-Policy` HTTP header per [the specification](https://w3c.github.io/webappsec-referrer-policy/#parse-referrer-policy-from-header)</strike> (this task was [completed](https://github.com/hyperium/hyper/pull/920) independently)
* add support for the new strict policy values in the `Referrer-Policy` HTTP header ([source](https://github.com/hyperium/hyper/blob/8c6e6f51abb0dd02123b8bfafa9277850623b810/src/header/common/referrer_policy.rs#L34))
* add tests for the new policy values in `tests/unit/net/http_loader.rs` (run with `./mach test-unit -p net`)

**Subsequent steps**:
* redesign `CookieStorage` to store cookies in a `HashMap` where the key is the base domain of the cookie's source (ie. "www.google.co.uk" becomes "google.co.uk")
* store a `max_per_host` limit in `CookieStorage` that is checked when adding new cookies; evict the oldest cookie if the limit is reached (add tests to `tests/unit/net/cookie.rs`)
* implement the [Leave Secure Cookies Alone](https://datatracker.ietf.org/doc/draft-ietf-httpbis-cookie-alone/?include_text=1) specification - ensure that newly created insecure cookies cannot override existing secure cookies (add tests to `tests/unit/net/cookie.rs`)