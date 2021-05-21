This is the procedure that describes how to release a single Hanami gem.

**For this example, we pretend to release the version `1.2.3` of `hanami-utils`.**

1. `git pull origin master && bundle update && ./script/ci` (or `bundle exec rake`)
1. Update the version in `lib/hanami/utils/version.rb`
1. Replace `@since x.x.x` with `@since 1.2.3` in API docs of the entire code base
1. Run `/script/ci` (or `bundle exec rake`) again and fix any tests that may have broken from updating the version.
1. Run `bundle exec rubocop` to ensure we're adhering to style guides (fix & commit any violations)
1. Update `CHANGELOG.md`
1. Write down all the contributors in a separate file, as we want to acknowledge them in the blog post announcing the gem release
1. Run `yardoc` and fix the potential problems (`bundle exec yardoc --no-cache --no-save --protected --private --no-api private --markup markdown lib`)
1. Commit "Prepare for v1.2.3"
1. `git push origin master`
1. `git checkout 1.2.x && git merge --no-ff master`
1. `git push origin 1.2.x`
1. Wait for the CI builds for `master` and `1.2.x` branches, ensure both builds pass
1. If you have permission to make a release on rubygems.org (Note: this is different from GitHub team permissions. You can check by logging into rubygems.org.), then, from the 1.2.x branch, run `bundle exec rake release`. _If you do not have permission, please ask someone who does to release it on your behalf (and do not run the command yourself)._
1. Close the milestone on GitHub

