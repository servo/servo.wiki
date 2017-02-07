# Report new contributors across a whole organization

**Background information**: For the weekly [This Week in Servo](https://blog.servo.org/2017/02/06/twis-91/) blog post, we list the new contributors to the [servo/servo](https://github.com/servo/servo/) repository. We want to be able to track this information across [all repositories](https://github.com/servo/) in the servo organization. The goal of this work is to build a system that uses the Github API to determine this information on a regular basis.

**Tracking issue**: TODO

**Initial steps**:
* email the [mozilla.dev.servo](https://www.mozilla.org/en-US/about/forums/#dev-servo) mailing list (be sure to subscribe to it first!) introducing your group and asking any necessary questions 
* TODO

**Subsequent steps**:
* TODO
* derived from https://github.com/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Amerged+closed%3A2017-01-30..2017-02-06+user%3Aservo+ but using API
* `curl -i "https://api.github.com/orgs/servo/issues?filter=all&state=closed&sort=updated&since=2017-02-05T00:00:00Z" -u [user]:[token]` (token must have private repo permissions)
* create json file to hold list of known authors 
* make it easy to initialize json file from existing git repository (up to particular date/commit)
* for each pull request in list of closed issues:
  * get each commit present
  * for each commit, get the author/committer present (name and email)
    * if email not present in json file, add it to list of new contributors
* return list of new contributors with names and links to github profiles