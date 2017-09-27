We (and the [Rust](https://github.com/rust-lang/rust) team) use GitHub today and enjoy it for its seamless git integration and especially its strong connection to the community, which makes it easier to get new volunteers. But, it has a number of challenges for us.

## User interface

* We don't like the downvote / frowny emoji and would love to be able to turn it off.
* Topological order of commits.

## Issue tracking

* Issues cannot be assigned to members outside the team of repository owners, making new contributors have a hard time getting involved in their first task.
* Members without write access cannot assign an issue, close an issue, tag an issue with labels, etc. This means that the  owners and members with write access have to perform all triage ourselves.

## Notifications

* E-mails cannot be filtered down from the whole-project firehose. e.g., to say "notifications for anything in the Servo project under the components/DOM directory" or "anything tagged with A-DOM."

## Attachments

* Issue reporters have no way to attach their HTML/JS/CSS that shows the bug involved to the issue. We understand the security issues - maybe something integrated with gists?