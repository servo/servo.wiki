When a profile shows significant time every frame being spent in JIT compilation methods, it's time to dig into _why_ the JIT is always compiling.

1. Use the `jitspew` [mozjs](https://github.com/jdm/mozjs/tree/jitspew) and [rust-mozjs](https://github.com/jdm/rust-mozjs/tree/jitspew) branches
1. Add cargo features for `jitspew` to ports/libsimpleservo/{api,capi}, components/servo, and components/script that enable js/jitspew
1. Build with `--features jitspew`
1. Add a `SetEnvironmentVariable(L"IONFLAGS", L"");` to the start of `Servo::Servo()` in support/hololens/ServoApp/ServoControl/Servo.cpp
1. Useful IONFLAGS values:
* `scripts` - print a message every time IonMonkey starts compiling a script. Useful to determine if the JIT is actually thrashing a bunch when performance is poor.
* `bailouts,osi` - print messages that point out specific JITted functions that get invalidated at runtime. These end up trigger recompilations if they keep being run, and contain line and column numbers.
* `bl-bails` - print messages that provide information about _why_ bailouts occur that trigger invalidations. These provide insight into the kind of problems the JIT is encountering such as polymorphic use of types or numeric specializations becoming invalid over time.
* All IONFLAGS values can be combined with , for maximal output.
1. Use https://github.com/servo/servo/issues/25971#issuecomment-599788397 and https://github.com/servo/servo/issues/25971#issuecomment-600659203 to post-process the output logs of IONFLAGS-enabled builds to identify the most frequent JIT invalidation offenders and narrow the focus of the investigation.
1. With the help of [#spidermonkey](https://chat.mozilla.org/#/room/#spidermonkey:mozilla.org), solicit help in understanding the context for the bailouts and create a minimal testcase if possible.