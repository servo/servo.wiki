# Track intermittent test failures over time

**Background information**: Servo has a [large number](https://github.com/servo/servo/labels/I-intermittent) of automated tests that intermittently fail. These are ignored as part of our continuous integration, but we do not track how often these failures occur. The goal of this work is to record this information and expose this data in a way that allows the Servo developers to act on it and fix the most frequent failures.

**Tracking issue**: TODO

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 
* TODO

**Subsequent steps**:
* TODO
* build flask service with query and record capability
  * record accepts: test, platform, builder, pull request number
  * query accepts optional test name, or date range and limit - if name present, return data for all recorded failures for test. if not present, return top N intermittent failures during date range
* make filter-intermittents command record a separate failure for each intermittent failure encountered
* propagate the required information for recording in saltfs
* build a simple querying front-end that presents the information from the service in a useful manner