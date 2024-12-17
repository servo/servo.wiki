We’ve analysed the runtime performance of Servo and Chromium in the cases of loading three websites, as of the versions below:

<ul>
<li><a href="https://github.com/servo/perf-analysis-tools">perf-analysis-tools</a> version:
<a href="https://github.com/servo/perf-analysis-tools/commit/9110bba27cb8efa8109cb97da0f8df03483484ae">9110bba27cb8efa8109cb97da0f8df03483484ae</a>
<li><strong>chromium</strong> = Google Chrome 130.0.6723.91 (Official Build), from NixOS 24.11.20241111.<a href="https://github.com/NixOS/nixpkgs/commit/dc460ec76cbff0e66e269457d7b728432263166c">dc460ec</a>
<li><strong>servo1</strong> = servoshell <a href="https://github.com/servo/servo/commit/ea5cf751696ec8c24e7303b042d534a32c2a9a24">ea5cf751696ec</a> (2024-08-12) + <a href="https://github.com/servo/servo/compare/ea5cf751696ec8c24e7303b042d534a32c2a9a24...c25e4d37254e89642e91585cda1f231b34c47241">ea5cf751696ec...c25e4d37254e8</a> (<a href="https://github.com/servo/servo/pull/34569">#34569</a>)
<li><strong>servo2</strong> = servoshell <a href="https://github.com/servo/servo/commit/3f69ef2303dd227c49917c1691e841dca41a4ad2">3f69ef2303dd2</a> (2024-12-09) + <a href="https://github.com/servo/servo/commit/c61ab5bacf3da15a60045e60146f9d0ef4c636b0">c61ab5bacf3da</a> (<a href="https://github.com/servo/servo/pull/34373">#34373</a>)
</ul>

The sites were as follows:

- `servo.org` = [https://servo.org/](https://servo.org/)
- `www.amazon.com` = [https://www.amazon.com/dp/B07S9XZYN2](https://www.amazon.com/dp/B07S9XZYN2)
- `zh.wikipedia.org` = [https://zh.wikipedia.org/wiki/Servo](https://zh.wikipedia.org/wiki/Servo)

We found that **servo2** now outperforms **chromium** in First Paint (FP) and First Contentful Paint (FCP) for two of the three sites, up from zero in **servo1**.

[Layout](#layout-synthetic) and [overall rendering](#overall-rendering-time-model) times for **servo2** are now comparable with **chromium** in two of the three sites, thanks to significant improvements in its [LayoutPerform](#layoutperform-real) and [ScriptParseHTML](#scriptparsehtml-real) times. We believe the times for **servo2** continue to lag behind **chromium** for `www.amazon.com` due to the lack of incremental layout in Servo.

All of the data used to write this report, including the study config, is in [this file](https://cloud.igalia.com/s/TkmMoSc7FxHqwGC).

## Contents

- [Methodology](#methodology)
  - [Tooling changes](#tooling-changes)
- [Test environment](#test-environment)
- [Measurement and analysis procedures](#measurement-and-analysis-procedures)
- [Future work](#future-work)

### Results

- [Study config file](#study-config-file)
- [Web metrics](#web-metrics)
- [Raw tracing events](#raw-tracing-events)
- [Rendering phases model](#rendering-phases-model)
- [Overall rendering time model](#overall-rendering-time-model)

## Methodology

**Caution:** in general, results are not comparable across reports. This is especially true for this report, where we’ve made significant changes to our methodology, but this would be true even if there were no changes, because some conditions of the test environment are difficult to keep consistent between two sets of measurements a month apart.

This report uses a similar basic methodology to [our previous report](https://github.com/servo/servo/wiki/Servo-Benchmarking-Report-(November-2024)), but we’ve made several changes that should overall improve the quality of our data, including several improvements to Servo’s trace events.

We now **reboot the test machine** before running benchmarks on any given day, since we’ve noticed that this has a significant effect on results, both reducing the times and reducing their variance. It’s not entirely clear why this is the case, but we suspect the reasons may be related to how this machine is also used as a general-purpose workstation, and (prior to this change) with very long uptimes of weeks to months at a time.

Despite our ongoing work to adopt [tracing](https://docs.rs/tracing/0.1.40/tracing/)-based instrumentation, all of our Servo data was based on events only emitted by the old [interval profiler](https://book.servo.org/hacking/profiling.html#interval-profiling) (`--profiler-trace-path=`). We’ve since ported all of those events other than [web metrics](https://github.com/servo/servo/blob/c0703b605d9c22776548c2155790542312046763/components/metrics/lib.rs) to tracing ([#34238](https://github.com/servo/servo/pull/34238)), with web metrics on the way too ([#34373](https://github.com/servo/servo/pull/34373)). Using tracing and Perfetto confers us some advantages over the old profiler, like [structured metadata](https://docs.rs/tracing/0.1.40/tracing/#recording-fields), [powerful filtering](https://docs.rs/tracing-subscriber/0.3.19/tracing_subscriber/filter/struct.EnvFilter.html#directives), and [better tooling](https://ui.perfetto.dev) for viewing traces, though there are currently some limitations:

- Filters in SERVO_TRACING ([#34236](https://github.com/servo/servo/pull/34236)) can’t match a span without also matching its descendants
- [tracing-perfetto](https://docs.rs/tracing-perfetto/0.1.3/tracing_perfetto/) does not use a monotonic clock for timestamps, and does not support backdating events
- Like the old profiler, the tracing-based instrumentation has overhead on the order of microseconds

**ScriptParseHTML** (and **ScriptParseXML**) events are more useful now ([#34273](https://github.com/servo/servo/pull/34273)). We’ve excluded time spent doing reflow and running scripts while loading a page, and included time spent parsing for document.write(). Previously our times were often unreasonably high for sites doing significant layout or script work during initial page load.

**ScriptEvaluate** events are also more useful now ([#34286](https://github.com/servo/servo/pull/34286)). We’ve included time spent executing scripts in many situations we weren’t before, like setTimeout(function), DOM event listeners, module scripts, and worker scripts. Previously our times were often unreasonably low for single-page apps that do most of their script work after page load.

The report now includes scatter plots, to make it possible to see whether large standard deviations (*s*= in the tables below) are noise or outliers. Further changes to summary statistics and how they are presented would be useful here, like quartiles, p95/p99 values (worst 5% or 1%), or confidence intervals.

Some of the limitations of our methodology still apply in this report:

- The test scenarios in this report only cover cold page loads, without any caching or further user interaction
- Times are not cut off after the page is “fully loaded”, which may distort results due to layout operations after page load
- No support for Largest Contentful Paint (LCP) or interactivity metrics other than Time to Interactive (TTI)
- Chromium’s `Rasterise` phase is incomplete, since it only includes `Layerize` events

Cold page loads and fixed wait times were impossible to fix with our old tooling. With the tooling changes we’ve made for this report, resolving those limitations is now within reach.

### Tooling changes

In our previous report, we used a collection of shell scripts to keep track of all of the CPU configs, sites, and engines, but these scripts were pretty inflexible and a pain to reconfigure. [Since then](https://github.com/servo/perf-analysis-tools/compare/01d5b4152dae05b0d0d27d299d372ec630d118eb...9110bba27cb8efa8109cb97da0f8df03483484ae), we’ve improved our [§ Measurement and analysis procedures](#measurement-and-analysis-procedures) by replacing those scripts with a declarative “study” system.

We define our study in [§ Study config file](#study-config-file), then the Rust tooling takes care of the rest. Moving this logic into Rust with a real config file has made several new features possible.

Each engine previously had to be run with the same arguments for the same amount of time, no matter the site under test. We can now set **site- and engine-specific settings** like the [browser open time](https://github.com/servo/perf-analysis-tools/commit/e3bd6b46fd6678157303e0e3199953585b4f02e1#diff-fa98def20e14db545a804afa788020dd49190cfb6198b003bac57d45836731f6) and [extra engine arguments](https://github.com/servo/perf-analysis-tools/commit/de80145722ffedef22af9c3f44f589a801531e36#diff-fa98def20e14db545a804afa788020dd49190cfb6198b003bac57d45836731f6):

```toml
[engines]
"servo1" = { type = "Servo", path = "/path/to/servo1/servo" }

[sites."example.com"]
browser_open_time = 20
extra_engine_arguments.servo1 = ["--pref", "dom.svg.enabled"]
```

Control over the browser was previously limited to launch arguments, window management (via xdotool), and killing the process. We can now [**run Chromium via WebDriver**](https://github.com/servo/perf-analysis-tools/commit/dc0685ec474bb7fa93aedd1d78d6a5a4641eb64d#diff-d6496415e39e5f28e16393abcea1a2af42c7361ac505f0845aae3630ce6776ebR169), allowing us to configure things like the [User-Agent](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent) and [window.screen](https://developer.mozilla.org/en-US/docs/Web/API/Window/screen) (for mobile sites), and check that specific element counts are present after the open time has elapsed:

```toml
[sites."example.com"]
user_agent = "Android"
screen_size = [320,568]
wait_for_selectors."nav a" = 3
wait_for_selectors."footer" = 1
```

In the future, we could also add support for running Servo via WebDriver, which would allow for some more powerful capabilities in the direction of Chromium’s [Web Page Replay](https://chromium.googlesource.com/catapult/+/abd0e1e8ccd7f38681b8c9503bbf4c14220c86f3/web_page_replay_go/README.md) system:

- Exiting the browser after the page is “loaded”, rather than after a fixed time
- Testing warm page loads after memory and/or disk caching
- Testing other scenarios, like scrolling and interacting with the page

## Test environment

Our test environment is as follows:

- AMD 7950X (amd64)
- NixOS 24.11.20241111.<a href="https://github.com/NixOS/nixpkgs/commit/dc460ec76cbff0e66e269457d7b728432263166c">dc460ec</a> running X11
- Linux 6.11.7, `linuxPackages_testing` from NixOS (as above)
- Servo is built with `./mach build --profile production-stripped --features tracing-perfetto`
- Chromium is `google-chrome` from NixOS (as above)

The workloads are run in a shell created as follows:

```
$ newgrp mitmproxy

$ nix-shell ~/path/to/servo/shell.nix --run zsh

$ nix-shell ~/path/to/perf-analysis-tools/shell.nix --run zsh
```

CPU isolation is handled in [§ Measurement and analysis procedures](#measurement-and-analysis-procedures).

## Measurement and analysis procedures

To ensure that the windows are kept offscreen, we use the following i3 config:

```
$ cat ~/.config/i3/config
for_window [instance="^servo$" class="^servo$"] floating enable
for_window [instance="^google-chrome [(]" class="^Google-chrome$"] floating enable
assign [instance="^servo$" class="^servo$"] 7
assign [instance="^google-chrome [(]" class="^Google-chrome$"] 7
```

To ensure that the benchmarking scripts can set up the CPU isolation automatically, we use the following sudoers(5) config:

```
$ cat /etc/sudoers
%wheel  ALL=(ALL:ALL)    NOPASSWD: /path/to/perf-analysis-tools/isolate-cpu-for-shell.sh
```

We run the benchmarks as follows:

```
$ cd perf-analysis-tools

$ cargo run -r -- collect studies/2024-12-11
```

We compute summaries for the data as follows, [converting the Chromium traces](https://perfetto.dev/docs/quickstart/traceconv) from Perfetto format to JSON format as needed:

```
$ cargo run -r -- analyse studies/2024-12-11
```

We collate those summaries to generate tables and charts as follows:

```
$ cargo run -r -- report studies/2024-12-11 > studies/2024-12-11/report.html
```

## Future work

So far, we’ve tried to answer two questions about the runtime performance of Servo and Chromium as engines.

**How long does an engine take to load a page?** Here we are currently limited to [First Paint](https://developer.mozilla.org/en-US/docs/Glossary/First_paint) (FP) and [First Contentful Paint](https://developer.mozilla.org/en-US/docs/Glossary/First_contentful_paint) (FCP), but adding [DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event) and [load event](https://developer.mozilla.org/en-US/docs/Web/API/Window/load_event) times to our analysis would be a very useful next step. In the longer term, it would be good for Servo to implement some arguably more important [web metrics](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring/) like [Largest Contentful Paint](https://developer.mozilla.org/en-US/docs/Glossary/Largest_contentful_paint) (LCP) and [Total Blocking Time](https://developer.chrome.com/docs/lighthouse/performance/lighthouse-total-blocking-time) (TBT).

**Why does the engine take that long?** Here our approach has been to make a list of rendering phases we would expect to see in a browser engine, then find and/or implement tracing events to match them. But the devil is in the details: the list can be flawed, the events can be flawed, and even when the events are correct, there can be more than one reasonable way to measure something. We could complement our data with some other approaches that don’t suffer from this problem to the same degree:

- **Sampling profiler and flamegraph** — this is the most effective way to break down the percent of time spent doing script, layout, etc, and avoids distortion due to instrumentation overhead.

- **Process and thread times** — the operating system knows exactly how much time each thread spent running, sleeping, waiting for I/O, in syscalls, etc, because the scheduler depends on this information. This is what you see when you [time(1)](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/time.html) a command. What if we could [getrusage](https://pubs.opengroup.org/onlinepubs/9799919799/functions/getrusage.html)[(2)](https://manpages.debian.org/getrusage(2)) the engine’s processes and threads at key points in time, like navigation start and page load? Then we can subtract one from the other and say “this engine took X ms to load this page, of which Y ms was spent doing actual work in userland”.

## Study config file

<details><summary>study.toml</summary>

<pre><code># How many times to run the browser in each sample.
sample_size = 30

# Command for traceconv. The example below is for NixOS.
traceconv_command = ["steam-run", "../../traceconv"]

# Command for setting up CPU isolation. Must accept the same arguments as isolate-cpu-for-shell.sh.
# isolate_cpu_command = ["true"]  # on platforms without CPU isolation support
isolate_cpu_command = ["sudo", "../../isolate-cpu-for-shell.sh"]  # on Linux

# Define your CPU configs here.
# - Syntax is `key = [list of CPUs]`
# - Dots in the key must be quoted
[cpu_configs]
4cpu = [12, 13, 14, 15]

# Define your sites here.
# - Syntax is `key = "url"`
# - Dots in the key must be quoted
# - If `url` has the root path (`/`), the trailing slash must be included
[sites]
"servo.org" = "https://servo.org/"
"zh.wikipedia.org" = "https://zh.wikipedia.org/wiki/Servo"
"www.amazon.com" = "https://www.amazon.com/dp/B07S9XZYN2"

# Sites can also have other settings, in the full table format.
# - `url` has the same meaning as the string value above
# - `browser_open_time` (optional) is in seconds
# - `user_agent` (optional) overrides the browser’s default user agent
#   - Currently supported for `ChromeDriver`-type engines only
#   - For `Servo`-type engines, use `extra_engine_arguments.engine = ["--user-agent", "Android"]`
#   - For `Chromium`-type engines, use `extra_engine_arguments.engine = ["--user-agent=Android"]`
# - `screen_size` (optional) overrides the browser’s reported screen size (not the viewport size!)
#   - Currently supported for `ChromeDriver`-type engines only
#   - For `Servo`-type engines, use `extra_engine_arguments.engine = ["--screen-size", "320x568"]`
#   - For `Chromium`-type engines, there is no way to do this
# - `wait_for_selectors` (optional) is a map from CSS selectors to expected element counts
#   - Currently supported for `ChromeDriver`-type engines only
#   - For `Servo`-type engines, there is no way to do this
#   - For `Chromium`-type engines, there is no way to do this
# - `extra_engine_arguments` (optional) is keyed on the engine key

# Define your engines here.
# - Syntax is `key = { type = "Servo|Chromium", path = "/path/to/browser" }`
# - Dots in the key must be quoted
# - `type` is one of the following:
#   - `Servo` uses benchmark-servo.sh
#   - `Chromium` uses benchmark-chromium.sh
#   - `ChromeDriver` uses ChromeDriver, a WebDriver-based approach
# - If `path` has no slashes, it represents a command in your PATH
# - `description` (optional) is shown in the report
[engines.servo1]
type = "Servo"
path = "/home/delan/code/servo/servo.20240812.ea5cf751696ec8c24e7303b042d534a32c2a9a24/servo"
description = 'servoshell &lt;a href="https://github.com/servo/servo/commit/ea5cf751696ec8c24e7303b042d534a32c2a9a24">ea5cf751696ec&lt;/a> (2024-08-12) + &lt;a href="https://github.com/servo/servo/compare/ea5cf751696ec8c24e7303b042d534a32c2a9a24...c25e4d37254e89642e91585cda1f231b34c47241">ea5cf751696ec...c25e4d37254e8&lt;/a> (&lt;a href="https://github.com/servo/servo/pull/34569">#34569&lt;/a>)'

[engines.servo2]
type = "Servo"
path = "/home/delan/code/servo/servo.20241209.3f69ef2303dd227c49917c1691e841dca41a4ad2/servo"
description = 'servoshell &lt;a href="https://github.com/servo/servo/commit/3f69ef2303dd227c49917c1691e841dca41a4ad2">3f69ef2303dd2&lt;/a> (2024-12-09) + &lt;a href="https://github.com/servo/servo/commit/c61ab5bacf3da15a60045e60146f9d0ef4c636b0">c61ab5bacf3da&lt;/a> (&lt;a href="https://github.com/servo/servo/pull/34373">#34373&lt;/a>)'

[engines.chromium]
type = "ChromeDriver"
path = "google-chrome-stable"
description = 'Google Chrome 130.0.6723.91 (Official Build), from NixOS 24.11.20241111.&lt;a href="https://github.com/NixOS/nixpkgs/commit/dc460ec76cbff0e66e269457d7b728432263166c">dc460ec&lt;/a>'
</code></pre>
</details>

## Web metrics

<h3>FP (synthetic)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.FP.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=28, μ=582.4ms, s=62.80ms, min=333.6ms, max=707.6ms'>582.4ms
<tr>
<th>servo1
<td title='n=30, μ=699.7ms, s=140.3ms, min=29.63ms, max=948.4ms'>699.7ms
<tr>
<th>servo2
<td title='n=30, μ=399.7ms, s=58.14ms, min=364.1ms, max=592.4ms'>399.7ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=28, μ=582.4ms, s=62.80ms, min=333.6ms, max=707.6ms'>333.6ms
<tr>
<th>servo1
<td title='n=30, μ=699.7ms, s=140.3ms, min=29.63ms, max=948.4ms'>29.63ms
<tr>
<th>servo2
<td title='n=30, μ=399.7ms, s=58.14ms, min=364.1ms, max=592.4ms'>364.1ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.FP.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=29, μ=451.3ms, s=145.9ms, min=146.1ms, max=984.6ms'>451.3ms
<tr>
<th>servo1
<td title='n=28, μ=1.274s, s=105.7ms, min=902.3ms, max=1.476s'>1.274s
<tr>
<th>servo2
<td title='n=29, μ=1.274s, s=147.6ms, min=968.8ms, max=1.480s'>1.274s
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=29, μ=451.3ms, s=145.9ms, min=146.1ms, max=984.6ms'>146.1ms
<tr>
<th>servo1
<td title='n=28, μ=1.274s, s=105.7ms, min=902.3ms, max=1.476s'>902.3ms
<tr>
<th>servo2
<td title='n=29, μ=1.274s, s=147.6ms, min=968.8ms, max=1.480s'>968.8ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.FP.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=26, μ=532.0ms, s=185.2ms, min=212.9ms, max=1.209s'>532.0ms
<tr>
<th>servo1
<td title='n=30, μ=1.457s, s=95.24ms, min=1.251s, max=1.729s'>1.457s
<tr>
<th>servo2
<td title='n=30, μ=150.3ms, s=7.452ms, min=134.5ms, max=161.4ms'>150.3ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=26, μ=532.0ms, s=185.2ms, min=212.9ms, max=1.209s'>212.9ms
<tr>
<th>servo1
<td title='n=30, μ=1.457s, s=95.24ms, min=1.251s, max=1.729s'>1.251s
<tr>
<th>servo2
<td title='n=30, μ=150.3ms, s=7.452ms, min=134.5ms, max=161.4ms'>134.5ms
</table>

<h3>FCP (synthetic)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.FCP.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=28, μ=582.4ms, s=62.80ms, min=333.6ms, max=707.6ms'>582.4ms
<tr>
<th>servo1
<td title='n=30, μ=699.7ms, s=140.3ms, min=29.63ms, max=948.4ms'>699.7ms
<tr>
<th>servo2
<td title='n=30, μ=399.7ms, s=58.14ms, min=364.1ms, max=592.4ms'>399.7ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=28, μ=582.4ms, s=62.80ms, min=333.6ms, max=707.6ms'>333.6ms
<tr>
<th>servo1
<td title='n=30, μ=699.7ms, s=140.3ms, min=29.63ms, max=948.4ms'>29.63ms
<tr>
<th>servo2
<td title='n=30, μ=399.7ms, s=58.14ms, min=364.1ms, max=592.4ms'>364.1ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.FCP.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=29, μ=451.3ms, s=145.9ms, min=146.1ms, max=984.6ms'>451.3ms
<tr>
<th>servo1
<td title='n=28, μ=1.274s, s=105.7ms, min=902.3ms, max=1.476s'>1.274s
<tr>
<th>servo2
<td title='n=29, μ=1.274s, s=147.6ms, min=968.8ms, max=1.480s'>1.274s
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=29, μ=451.3ms, s=145.9ms, min=146.1ms, max=984.6ms'>146.1ms
<tr>
<th>servo1
<td title='n=28, μ=1.274s, s=105.7ms, min=902.3ms, max=1.476s'>902.3ms
<tr>
<th>servo2
<td title='n=29, μ=1.274s, s=147.6ms, min=968.8ms, max=1.480s'>968.8ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.FCP.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=26, μ=532.0ms, s=185.2ms, min=212.9ms, max=1.209s'>532.0ms
<tr>
<th>servo1
<td title='n=30, μ=1.457s, s=95.24ms, min=1.251s, max=1.729s'>1.457s
<tr>
<th>servo2
<td title='n=30, μ=150.3ms, s=7.452ms, min=134.5ms, max=161.4ms'>150.3ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=26, μ=532.0ms, s=185.2ms, min=212.9ms, max=1.209s'>212.9ms
<tr>
<th>servo1
<td title='n=30, μ=1.457s, s=95.24ms, min=1.251s, max=1.729s'>1.251s
<tr>
<th>servo2
<td title='n=30, μ=150.3ms, s=7.452ms, min=134.5ms, max=161.4ms'>134.5ms
</table>

## Raw tracing events

<h3>Compositing (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Servo.Compositing.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=30, μ=6.617ms, s=6.366ms, min=3.930ms, max=39.96ms'>6.617ms
<tr>
<th>servo2
<td title='n=30, μ=60.98ms, s=2.152ms, min=57.05ms, max=65.60ms'>60.98ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=30, μ=6.617ms, s=6.366ms, min=3.930ms, max=39.96ms'>3.930ms
<tr>
<th>servo2
<td title='n=30, μ=60.98ms, s=2.152ms, min=57.05ms, max=65.60ms'>57.05ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Servo.Compositing.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=28, μ=88.50ms, s=2.424ms, min=84.05ms, max=92.95ms'>88.50ms
<tr>
<th>servo2
<td title='n=29, μ=84.63ms, s=3.688ms, min=78.24ms, max=94.84ms'>84.63ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=28, μ=88.50ms, s=2.424ms, min=84.05ms, max=92.95ms'>84.05ms
<tr>
<th>servo2
<td title='n=29, μ=84.63ms, s=3.688ms, min=78.24ms, max=94.84ms'>78.24ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Servo.Compositing.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=30, μ=41.66ms, s=1.623ms, min=38.90ms, max=45.83ms'>41.66ms
<tr>
<th>servo2
<td title='n=30, μ=42.91ms, s=1.813ms, min=40.29ms, max=48.38ms'>42.91ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=30, μ=41.66ms, s=1.623ms, min=38.90ms, max=45.83ms'>38.90ms
<tr>
<th>servo2
<td title='n=30, μ=42.91ms, s=1.813ms, min=40.29ms, max=48.38ms'>40.29ms
</table>

<h3>LayoutPerform (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Servo.LayoutPerform.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=30, μ=502.7ms, s=142.7ms, min=6.096ms, max=762.6ms'>502.7ms
<tr>
<th>servo2
<td title='n=30, μ=27.42ms, s=4.075ms, min=22.01ms, max=35.43ms'>27.42ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=30, μ=502.7ms, s=142.7ms, min=6.096ms, max=762.6ms'>6.096ms
<tr>
<th>servo2
<td title='n=30, μ=27.42ms, s=4.075ms, min=22.01ms, max=35.43ms'>22.01ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Servo.LayoutPerform.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=28, μ=6.372s, s=659.0ms, min=3.923s, max=7.311s'>6.372s
<tr>
<th>servo2
<td title='n=29, μ=6.482s, s=221.3ms, min=5.938s, max=6.894s'>6.482s
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=28, μ=6.372s, s=659.0ms, min=3.923s, max=7.311s'>3.923s
<tr>
<th>servo2
<td title='n=29, μ=6.482s, s=221.3ms, min=5.938s, max=6.894s'>5.938s
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Servo.LayoutPerform.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=30, μ=1.473s, s=71.87ms, min=1.296s, max=1.552s'>1.473s
<tr>
<th>servo2
<td title='n=30, μ=243.0ms, s=20.29ms, min=187.0ms, max=276.6ms'>243.0ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=30, μ=1.473s, s=71.87ms, min=1.296s, max=1.552s'>1.296s
<tr>
<th>servo2
<td title='n=30, μ=243.0ms, s=20.29ms, min=187.0ms, max=276.6ms'>187.0ms
</table>

<h3>ScriptEvaluate (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Servo.ScriptEvaluate.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=30, μ=10.61ms, s=2.066ms, min=0.000ns, max=12.69ms'>10.61ms
<tr>
<th>servo2
<td title='n=30, μ=11.77ms, s=3.213ms, min=10.50ms, max=28.48ms'>11.77ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=30, μ=10.61ms, s=2.066ms, min=0.000ns, max=12.69ms'>0.000ns
<tr>
<th>servo2
<td title='n=30, μ=11.77ms, s=3.213ms, min=10.50ms, max=28.48ms'>10.50ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Servo.ScriptEvaluate.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=28, μ=5.522s, s=757.3ms, min=3.630s, max=6.530s'>5.522s
<tr>
<th>servo2
<td title='n=29, μ=7.066s, s=408.5ms, min=5.576s, max=7.566s'>7.066s
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=28, μ=5.522s, s=757.3ms, min=3.630s, max=6.530s'>3.630s
<tr>
<th>servo2
<td title='n=29, μ=7.066s, s=408.5ms, min=5.576s, max=7.566s'>5.576s
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Servo.ScriptEvaluate.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=30, μ=13.69ms, s=404.5μs, min=12.97ms, max=14.40ms'>13.69ms
<tr>
<th>servo2
<td title='n=30, μ=13.66ms, s=443.7μs, min=13.03ms, max=14.52ms'>13.66ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=30, μ=13.69ms, s=404.5μs, min=12.97ms, max=14.40ms'>12.97ms
<tr>
<th>servo2
<td title='n=30, μ=13.66ms, s=443.7μs, min=13.03ms, max=14.52ms'>13.03ms
</table>

<h3>ScriptParseHTML (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Servo.ScriptParseHTML.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=30, μ=40.98ms, s=12.24ms, min=234.5μs, max=55.13ms'>40.98ms
<tr>
<th>servo2
<td title='n=30, μ=7.457ms, s=2.896ms, min=5.882ms, max=21.17ms'>7.457ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=30, μ=40.98ms, s=12.24ms, min=234.5μs, max=55.13ms'>234.5μs
<tr>
<th>servo2
<td title='n=30, μ=7.457ms, s=2.896ms, min=5.882ms, max=21.17ms'>5.882ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Servo.ScriptParseHTML.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=28, μ=862.0ms, s=48.99ms, min=762.6ms, max=948.1ms'>862.0ms
<tr>
<th>servo2
<td title='n=29, μ=550.3ms, s=69.90ms, min=398.9ms, max=699.4ms'>550.3ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=28, μ=862.0ms, s=48.99ms, min=762.6ms, max=948.1ms'>762.6ms
<tr>
<th>servo2
<td title='n=29, μ=550.3ms, s=69.90ms, min=398.9ms, max=699.4ms'>398.9ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Servo.ScriptParseHTML.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=2>μ
<th>servo1
<td title='n=30, μ=9.456ms, s=182.5μs, min=9.162ms, max=9.918ms'>9.456ms
<tr>
<th>servo2
<td title='n=30, μ=9.829ms, s=208.7μs, min=9.305ms, max=10.23ms'>9.829ms
<tr>
<th rowspan=2>min
<th>servo1
<td title='n=30, μ=9.456ms, s=182.5μs, min=9.162ms, max=9.918ms'>9.162ms
<tr>
<th>servo2
<td title='n=30, μ=9.829ms, s=208.7μs, min=9.305ms, max=10.23ms'>9.305ms
</table>

<h3>EvaluateScript (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Chromium.EvaluateScript.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=28, μ=9.802ms, s=2.638ms, min=7.994ms, max=22.24ms'>9.802ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=28, μ=9.802ms, s=2.638ms, min=7.994ms, max=22.24ms'>7.994ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Chromium.EvaluateScript.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=29, μ=152.8ms, s=10.75ms, min=138.1ms, max=188.0ms'>152.8ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=29, μ=152.8ms, s=10.75ms, min=138.1ms, max=188.0ms'>138.1ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Chromium.EvaluateScript.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=26, μ=9.455ms, s=878.4μs, min=8.079ms, max=12.06ms'>9.455ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=26, μ=9.455ms, s=878.4μs, min=8.079ms, max=12.06ms'>8.079ms
</table>

<h3>FunctionCall (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Chromium.FunctionCall.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=28, μ=1.312ms, s=576.1μs, min=858.0μs, max=3.841ms'>1.312ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=28, μ=1.312ms, s=576.1μs, min=858.0μs, max=3.841ms'>858.0μs
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Chromium.FunctionCall.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=29, μ=732.3ms, s=42.64ms, min=610.1ms, max=813.2ms'>732.3ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=29, μ=732.3ms, s=42.64ms, min=610.1ms, max=813.2ms'>610.1ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Chromium.FunctionCall.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=26, μ=105.3ms, s=3.443ms, min=99.58ms, max=113.9ms'>105.3ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=26, μ=105.3ms, s=3.443ms, min=99.58ms, max=113.9ms'>99.58ms
</table>

<h3>Layerize (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Chromium.Layerize.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=28, μ=488.8μs, s=117.4μs, min=337.0μs, max=958.0μs'>488.8μs
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=28, μ=488.8μs, s=117.4μs, min=337.0μs, max=958.0μs'>337.0μs
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Chromium.Layerize.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=29, μ=12.24ms, s=1.311ms, min=10.50ms, max=17.41ms'>12.24ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=29, μ=12.24ms, s=1.311ms, min=10.50ms, max=17.41ms'>10.50ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Chromium.Layerize.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=26, μ=3.140ms, s=390.2μs, min=2.424ms, max=4.064ms'>3.140ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=26, μ=3.140ms, s=390.2μs, min=2.424ms, max=4.064ms'>2.424ms
</table>

<h3>Layout (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Chromium.Layout.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=28, μ=49.02ms, s=4.159ms, min=41.98ms, max=59.65ms'>49.02ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=28, μ=49.02ms, s=4.159ms, min=41.98ms, max=59.65ms'>41.98ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Chromium.Layout.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=29, μ=145.0ms, s=14.91ms, min=126.6ms, max=189.2ms'>145.0ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=29, μ=145.0ms, s=14.91ms, min=126.6ms, max=189.2ms'>126.6ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Chromium.Layout.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=26, μ=135.4ms, s=39.21ms, min=123.0ms, max=327.3ms'>135.4ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=26, μ=135.4ms, s=39.21ms, min=123.0ms, max=327.3ms'>123.0ms
</table>

<h3>Paint (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Chromium.Paint.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=28, μ=1.669ms, s=215.9μs, min=1.185ms, max=2.075ms'>1.669ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=28, μ=1.669ms, s=215.9μs, min=1.185ms, max=2.075ms'>1.185ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Chromium.Paint.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=29, μ=28.54ms, s=3.879ms, min=21.34ms, max=40.05ms'>28.54ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=29, μ=28.54ms, s=3.879ms, min=21.34ms, max=40.05ms'>21.34ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Chromium.Paint.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=26, μ=14.72ms, s=991.9μs, min=12.87ms, max=16.11ms'>14.72ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=26, μ=14.72ms, s=991.9μs, min=12.87ms, max=16.11ms'>12.87ms
</table>

<h3>ParseHTML (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Chromium.ParseHTML.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=28, μ=11.23ms, s=1.642ms, min=8.923ms, max=16.59ms'>11.23ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=28, μ=11.23ms, s=1.642ms, min=8.923ms, max=16.59ms'>8.923ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Chromium.ParseHTML.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=29, μ=159.1ms, s=11.19ms, min=142.0ms, max=193.7ms'>159.1ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=29, μ=159.1ms, s=11.19ms, min=142.0ms, max=193.7ms'>142.0ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Chromium.ParseHTML.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=26, μ=5.900ms, s=664.1μs, min=5.107ms, max=7.442ms'>5.900ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=26, μ=5.900ms, s=664.1μs, min=5.107ms, max=7.442ms'>5.107ms
</table>

<h3>PrePaint (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Chromium.PrePaint.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=28, μ=1.190ms, s=197.4μs, min=839.0μs, max=1.771ms'>1.190ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=28, μ=1.190ms, s=197.4μs, min=839.0μs, max=1.771ms'>839.0μs
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Chromium.PrePaint.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=29, μ=28.32ms, s=4.181ms, min=20.44ms, max=40.08ms'>28.32ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=29, μ=28.32ms, s=4.181ms, min=20.44ms, max=40.08ms'>20.44ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Chromium.PrePaint.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=26, μ=5.432ms, s=506.7μs, min=4.411ms, max=6.133ms'>5.432ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=26, μ=5.432ms, s=506.7μs, min=4.411ms, max=6.133ms'>4.411ms
</table>

<h3>TimerFire (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Chromium.TimerFire.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=28, μ=665.6μs, s=516.4μs, min=453.0μs, max=3.220ms'>665.6μs
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=28, μ=665.6μs, s=516.4μs, min=453.0μs, max=3.220ms'>453.0μs
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Chromium.TimerFire.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=29, μ=509.3ms, s=25.98ms, min=464.6ms, max=572.8ms'>509.3ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=29, μ=509.3ms, s=25.98ms, min=464.6ms, max=572.8ms'>464.6ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Chromium.TimerFire.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=26, μ=26.72ms, s=2.001ms, min=23.74ms, max=31.52ms'>26.72ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=26, μ=26.72ms, s=2.001ms, min=23.74ms, max=31.52ms'>23.74ms
</table>

<h3>UpdateLayoutTree (real)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/Chromium.UpdateLayoutTree.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=28, μ=18.78ms, s=3.585ms, min=15.29ms, max=31.89ms'>18.78ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=28, μ=18.78ms, s=3.585ms, min=15.29ms, max=31.89ms'>15.29ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/Chromium.UpdateLayoutTree.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=29, μ=114.0ms, s=8.730ms, min=102.2ms, max=141.6ms'>114.0ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=29, μ=114.0ms, s=8.730ms, min=102.2ms, max=141.6ms'>102.2ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/Chromium.UpdateLayoutTree.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=1>μ
<th>chromium
<td title='n=26, μ=20.97ms, s=1.067ms, min=19.17ms, max=23.09ms'>20.97ms
<tr>
<th rowspan=1>min
<th>chromium
<td title='n=26, μ=20.97ms, s=1.067ms, min=19.17ms, max=23.09ms'>19.17ms
</table>

<h3>Parse (synthetic)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Parse.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=28, μ=11.09ms, s=1.596ms, min=8.810ms, max=16.12ms'>11.09ms
<tr>
<th>servo1
<td title='n=30, μ=40.98ms, s=12.24ms, min=234.5μs, max=55.13ms'>40.98ms
<tr>
<th>servo2
<td title='n=30, μ=7.457ms, s=2.896ms, min=5.882ms, max=21.17ms'>7.457ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=28, μ=11.09ms, s=1.596ms, min=8.810ms, max=16.12ms'>8.810ms
<tr>
<th>servo1
<td title='n=30, μ=40.98ms, s=12.24ms, min=234.5μs, max=55.13ms'>234.5μs
<tr>
<th>servo2
<td title='n=30, μ=7.457ms, s=2.896ms, min=5.882ms, max=21.17ms'>5.882ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Parse.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=29, μ=159.1ms, s=11.19ms, min=142.0ms, max=193.7ms'>159.1ms
<tr>
<th>servo1
<td title='n=28, μ=862.0ms, s=48.99ms, min=762.6ms, max=948.1ms'>862.0ms
<tr>
<th>servo2
<td title='n=29, μ=550.3ms, s=69.90ms, min=398.9ms, max=699.4ms'>550.3ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=29, μ=159.1ms, s=11.19ms, min=142.0ms, max=193.7ms'>142.0ms
<tr>
<th>servo1
<td title='n=28, μ=862.0ms, s=48.99ms, min=762.6ms, max=948.1ms'>762.6ms
<tr>
<th>servo2
<td title='n=29, μ=550.3ms, s=69.90ms, min=398.9ms, max=699.4ms'>398.9ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Parse.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=26, μ=5.900ms, s=664.1μs, min=5.107ms, max=7.442ms'>5.900ms
<tr>
<th>servo1
<td title='n=30, μ=9.456ms, s=182.5μs, min=9.162ms, max=9.918ms'>9.456ms
<tr>
<th>servo2
<td title='n=30, μ=9.829ms, s=208.7μs, min=9.305ms, max=10.23ms'>9.829ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=26, μ=5.900ms, s=664.1μs, min=5.107ms, max=7.442ms'>5.107ms
<tr>
<th>servo1
<td title='n=30, μ=9.456ms, s=182.5μs, min=9.162ms, max=9.918ms'>9.162ms
<tr>
<th>servo2
<td title='n=30, μ=9.829ms, s=208.7μs, min=9.305ms, max=10.23ms'>9.305ms
</table>

<h3>Script (synthetic)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Script.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=28, μ=11.13ms, s=3.008ms, min=9.204ms, max=24.66ms'>11.13ms
<tr>
<th>servo1
<td title='n=30, μ=10.59ms, s=2.062ms, min=0.000ns, max=12.68ms'>10.59ms
<tr>
<th>servo2
<td title='n=30, μ=11.75ms, s=3.213ms, min=10.48ms, max=28.46ms'>11.75ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=28, μ=11.13ms, s=3.008ms, min=9.204ms, max=24.66ms'>9.204ms
<tr>
<th>servo1
<td title='n=30, μ=10.59ms, s=2.062ms, min=0.000ns, max=12.68ms'>0.000ns
<tr>
<th>servo2
<td title='n=30, μ=11.75ms, s=3.213ms, min=10.48ms, max=28.46ms'>10.48ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Script.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=29, μ=936.1ms, s=49.10ms, min=803.0ms, max=1.049s'>936.1ms
<tr>
<th>servo1
<td title='n=28, μ=5.483s, s=746.4ms, min=3.598s, max=6.468s'>5.483s
<tr>
<th>servo2
<td title='n=29, μ=7.015s, s=403.1ms, min=5.554s, max=7.508s'>7.015s
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=29, μ=936.1ms, s=49.10ms, min=803.0ms, max=1.049s'>803.0ms
<tr>
<th>servo1
<td title='n=28, μ=5.483s, s=746.4ms, min=3.598s, max=6.468s'>3.598s
<tr>
<th>servo2
<td title='n=29, μ=7.015s, s=403.1ms, min=5.554s, max=7.508s'>5.554s
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Script.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=26, μ=116.2ms, s=3.682ms, min=109.8ms, max=124.3ms'>116.2ms
<tr>
<th>servo1
<td title='n=30, μ=13.69ms, s=404.5μs, min=12.97ms, max=14.40ms'>13.69ms
<tr>
<th>servo2
<td title='n=30, μ=13.66ms, s=443.7μs, min=13.03ms, max=14.52ms'>13.66ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=26, μ=116.2ms, s=3.682ms, min=109.8ms, max=124.3ms'>109.8ms
<tr>
<th>servo1
<td title='n=30, μ=13.69ms, s=404.5μs, min=12.97ms, max=14.40ms'>12.97ms
<tr>
<th>servo2
<td title='n=30, μ=13.66ms, s=443.7μs, min=13.03ms, max=14.52ms'>13.03ms
</table>

## Rendering phases model

<h3>Layout (synthetic)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Layout.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=28, μ=70.66ms, s=5.601ms, min=60.90ms, max=83.28ms'>70.66ms
<tr>
<th>servo1
<td title='n=30, μ=502.7ms, s=142.7ms, min=6.096ms, max=762.6ms'>502.7ms
<tr>
<th>servo2
<td title='n=30, μ=27.42ms, s=4.075ms, min=22.01ms, max=35.43ms'>27.42ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=28, μ=70.66ms, s=5.601ms, min=60.90ms, max=83.28ms'>60.90ms
<tr>
<th>servo1
<td title='n=30, μ=502.7ms, s=142.7ms, min=6.096ms, max=762.6ms'>6.096ms
<tr>
<th>servo2
<td title='n=30, μ=27.42ms, s=4.075ms, min=22.01ms, max=35.43ms'>22.01ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Layout.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=29, μ=315.9ms, s=24.22ms, min=273.3ms, max=394.8ms'>315.9ms
<tr>
<th>servo1
<td title='n=28, μ=6.372s, s=659.0ms, min=3.923s, max=7.311s'>6.372s
<tr>
<th>servo2
<td title='n=29, μ=6.482s, s=221.3ms, min=5.938s, max=6.894s'>6.482s
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=29, μ=315.9ms, s=24.22ms, min=273.3ms, max=394.8ms'>273.3ms
<tr>
<th>servo1
<td title='n=28, μ=6.372s, s=659.0ms, min=3.923s, max=7.311s'>3.923s
<tr>
<th>servo2
<td title='n=29, μ=6.482s, s=221.3ms, min=5.938s, max=6.894s'>5.938s
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Layout.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=26, μ=176.5ms, s=39.73ms, min=162.1ms, max=370.7ms'>176.5ms
<tr>
<th>servo1
<td title='n=30, μ=1.473s, s=71.87ms, min=1.296s, max=1.552s'>1.473s
<tr>
<th>servo2
<td title='n=30, μ=243.0ms, s=20.29ms, min=187.0ms, max=276.6ms'>243.0ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=26, μ=176.5ms, s=39.73ms, min=162.1ms, max=370.7ms'>162.1ms
<tr>
<th>servo1
<td title='n=30, μ=1.473s, s=71.87ms, min=1.296s, max=1.552s'>1.296s
<tr>
<th>servo2
<td title='n=30, μ=243.0ms, s=20.29ms, min=187.0ms, max=276.6ms'>187.0ms
</table>

<h3>Rasterise (synthetic)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Rasterise.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=28, μ=488.8μs, s=117.4μs, min=337.0μs, max=958.0μs'>488.8μs
<tr>
<th>servo1
<td title='n=30, μ=6.617ms, s=6.366ms, min=3.930ms, max=39.96ms'>6.617ms
<tr>
<th>servo2
<td title='n=30, μ=60.98ms, s=2.152ms, min=57.05ms, max=65.60ms'>60.98ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=28, μ=488.8μs, s=117.4μs, min=337.0μs, max=958.0μs'>337.0μs
<tr>
<th>servo1
<td title='n=30, μ=6.617ms, s=6.366ms, min=3.930ms, max=39.96ms'>3.930ms
<tr>
<th>servo2
<td title='n=30, μ=60.98ms, s=2.152ms, min=57.05ms, max=65.60ms'>57.05ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Rasterise.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=29, μ=12.24ms, s=1.311ms, min=10.50ms, max=17.41ms'>12.24ms
<tr>
<th>servo1
<td title='n=28, μ=88.50ms, s=2.424ms, min=84.05ms, max=92.95ms'>88.50ms
<tr>
<th>servo2
<td title='n=29, μ=84.63ms, s=3.688ms, min=78.24ms, max=94.84ms'>84.63ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=29, μ=12.24ms, s=1.311ms, min=10.50ms, max=17.41ms'>10.50ms
<tr>
<th>servo1
<td title='n=28, μ=88.50ms, s=2.424ms, min=84.05ms, max=92.95ms'>84.05ms
<tr>
<th>servo2
<td title='n=29, μ=84.63ms, s=3.688ms, min=78.24ms, max=94.84ms'>78.24ms
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Rasterise.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=26, μ=3.140ms, s=390.2μs, min=2.424ms, max=4.064ms'>3.140ms
<tr>
<th>servo1
<td title='n=30, μ=41.66ms, s=1.623ms, min=38.90ms, max=45.83ms'>41.66ms
<tr>
<th>servo2
<td title='n=30, μ=42.91ms, s=1.813ms, min=40.29ms, max=48.38ms'>42.91ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=26, μ=3.140ms, s=390.2μs, min=2.424ms, max=4.064ms'>2.424ms
<tr>
<th>servo1
<td title='n=30, μ=41.66ms, s=1.623ms, min=38.90ms, max=45.83ms'>38.90ms
<tr>
<th>servo2
<td title='n=30, μ=42.91ms, s=1.813ms, min=40.29ms, max=48.38ms'>40.29ms
</table>

## Overall rendering time model

<h3>Renderer (synthetic)</h3>

<h4>servo.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Renderer.servo.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=28, μ=84.89ms, s=7.801ms, min=73.90ms, max=113.1ms'>84.89ms
<tr>
<th>servo1
<td title='n=30, μ=520.4ms, s=144.1ms, min=13.52ms, max=780.4ms'>520.4ms
<tr>
<th>servo2
<td title='n=30, μ=102.8ms, s=7.779ms, min=93.01ms, max=135.8ms'>102.8ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=28, μ=84.89ms, s=7.801ms, min=73.90ms, max=113.1ms'>73.90ms
<tr>
<th>servo1
<td title='n=30, μ=520.4ms, s=144.1ms, min=13.52ms, max=780.4ms'>13.52ms
<tr>
<th>servo2
<td title='n=30, μ=102.8ms, s=7.779ms, min=93.01ms, max=135.8ms'>93.01ms
</table>

<h4>www.amazon.com</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Renderer.www.amazon.com.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=29, μ=1.145s, s=54.87ms, min=1.015s, max=1.273s'>1.145s
<tr>
<th>servo1
<td title='n=28, μ=8.247s, s=598.0ms, min=5.285s, max=8.703s'>8.247s
<tr>
<th>servo2
<td title='n=29, μ=8.473s, s=204.8ms, min=8.146s, max=8.853s'>8.473s
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=29, μ=1.145s, s=54.87ms, min=1.015s, max=1.273s'>1.015s
<tr>
<th>servo1
<td title='n=28, μ=8.247s, s=598.0ms, min=5.285s, max=8.703s'>5.285s
<tr>
<th>servo2
<td title='n=29, μ=8.473s, s=204.8ms, min=8.146s, max=8.853s'>8.146s
</table>

<h4>zh.wikipedia.org</h4>

<img src='benchmarking-2024-12-11/SyntheticOrInterpreted.Renderer.zh.wikipedia.org.svg'>

<table border=1 cellpadding=3>
<tr>
<th colspan=2>
<th>4cpu
<tr>
<th rowspan=3>μ
<th>chromium
<td title='n=26, μ=295.6ms, s=39.07ms, min=275.6ms, max=485.2ms'>295.6ms
<tr>
<th>servo1
<td title='n=30, μ=1.505s, s=67.22ms, min=1.321s, max=1.581s'>1.505s
<tr>
<th>servo2
<td title='n=30, μ=270.4ms, s=19.92ms, min=216.5ms, max=302.6ms'>270.4ms
<tr>
<th rowspan=3>min
<th>chromium
<td title='n=26, μ=295.6ms, s=39.07ms, min=275.6ms, max=485.2ms'>275.6ms
<tr>
<th>servo1
<td title='n=30, μ=1.505s, s=67.22ms, min=1.321s, max=1.581s'>1.321s
<tr>
<th>servo2
<td title='n=30, μ=270.4ms, s=19.92ms, min=216.5ms, max=302.6ms'>216.5ms
</table>