This FAQ will cover transient build errors. If you have a build error that isn't discussed here or doesn't have an [issue](https://github.com/servo/servo/issues), feel free to submit one or ping us in [#servo](http://chat.mibbit.com/?server=irc.mozilla.org&channel=%23servo).

## Compiling mozjs_sys error 
*  Error includes:
 * Failed to run custom build command for mozjs_sys
 * too many levels of symbolic links
* What does it mean?
 * There was a Spidermonkey upgrade and previous build directories are incompatible
* How do I fix it? 
 * Remove the directory `$rm -rf target/{debug,release}/build/mozjs*`