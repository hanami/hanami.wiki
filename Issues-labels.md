This document describes how the labels for **issues** and **pull requests** should be used.

### bug

This is for.. well, bugs 😉 🐛 . Use it to label issues that report a broken feature.

Sometimes people open pull requests that fix something broken. In this case use both `bug` and `fix`.

Assign a milestone to it.

### discussion

Use this to label discussions about Hanami enhancements or features. At this stage **we haven't decided yet** if implement that enhancement/feature or not.

This is the first step for proposals, that may eventually be labeled with `enhancement` or `feature`. **Please don't use this label in combination with the other two**.

### documentation

Use this for issues/pull requests concerning the documentation.

Assign a milestone to it.

### duplicate

Use this to mark a duplicate issue/pull request that has already been submitted by somebody else.

When you label an issue/pull request with `duplicate`, please close it, and comment with a reference to the original item (eg. "Ref #123")

Assign a milestone to it.

### enhancement

Use this to label issues/pull request that are improvements to the existing features.

This should be used **only after we agreed** that the proposal is worth to be included. If undecided, please use `discussion` instead.

Assign a milestone to it.

### feature

Use this to label issues/pull request that want to introduce a new feature.

This should be used **only after we agreed** that the proposal is worth to be included. If undecided, please use `discussion` instead.

Assign a milestone to it.

### fix

Use this for pull requests **only** to label a fix to an already reported bug.

Please make sure to create the reference to the original issue, if the contributor didn't. You are allowed to edit the original description with ("Fix #123").

If the PR was already merged, don't worry. Add a comment with a reference to the original issue (eg "Fix #123").

Assign a milestone to it.

### help-wanted

Use this for low priority bugs/enhancements/features that **we have already agreed to work on**, but we're looking for contributors to make it happen.

Again, this shouldn't be the first step in triaging issues/pull requests, we want first to **agree** and only **then** ask for contributions.

### invalid

Use this for false positive bugs. When people report an issue that they think it's a bug, but it isn't.

When you label an issue as `invalid`, please close it with the explanation of why that isn't a bug.

### question

Use this to label issues that people open to ask questions about Hanami.

Please reply and politely point them to the [chat](http://chat.hanamirb.org) or the [forum](https://discourse.hanamirb.org) for the **next time**.

### waiting

Use this to mark an issue/pull request opened long time ago (at least a few weeks) and the author didn't replied in the mean time.

**Important:** when you ping the author asking for a reply, please ask them questions about the subject of the issue/pull request. Remember **questions are actionable**, because the author is called to reply about specific technical details. Pinging without any extra detail discourages the author to reply back.

If they still won't come back after a couple of months, close the issue and ask the author to reopen the issue and reply when they have time.

### wontfix

Use this for issues/pull requests that **we agreed** they don't make sense for Hanami.

In this case, politely explain why that isn't a good idea and close the issue.

If the issue previously had one of the following labels, please remove them: `bug`, `discussion`, `enhancement`, `feature`.