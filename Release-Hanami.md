This is the procedure that describes how to release Hanami.

**For this example, we pretend to release the version `1.0.0`.**

1. Prepare the announcement blog post
1. If it's a major/minor release prepare the mailing list issue
1. [Release all the other gems](/hanami/hanami/wiki/Release-a-Hanami-gem) except `hanami`.
1. [Release](/hanami/hanami/wiki/Release-a-Hanami-gem) `hanami`, and remember to update `FEATURES.md`.
1. Publish the blog post
1. Tweet the blog post (including the same cover image)
1. If it's major/minor announce on HackerNews/Reddit/Lobsters and publish the mailing list
1. Announce in chat

**Because some Hanami gems have dependencies with other gems, please release in the following order:**

1. `hanami-utils`
1. `hanami-validations`
1. `hanami-router`
1. `hanami-controller`
1. `hanami-view`
1. `hanami-helpers`
1. `hanami-cli`
1. `hanami-mailer`
1. `hanami-assets`
1. `hanami-model`
1. `hanami`

**Please note that each gem has its own Semantic Version number.** That means, `hanami` version can be different from `hanami-utils` etc..

**If a gem doesn't need to be released, skip it from the list above.**