# Implement support for creating HTTP archive files from Servo sessions

**Background information**: Major browsers support [creating HTTP archive files](https://confluence.atlassian.com/kb/generating-har-files-and-analysing-web-requests-720420612.html) which can be analyzed by other tools. Adding native support for this feature to Servo will allow us to compare our network performance more precisely against other browsers.

**Tracking issue**: https://github.com/servo/servo/issues/4004 (please ask questions here)

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 
* TODO

**Subsequent steps**:
* TODO
* add support to hyper for timing things
* add support to servo for timing things
* dump all HARs when exiting Servo
