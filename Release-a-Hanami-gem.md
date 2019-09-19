This is the procedure that describes how to release a single Hanami gem.

**For this example, we pretend to release the version `1.2.3` of `hanami-utils`.**

1. `git pull origin master && bundle update && ./script/ci` (or `bundle exec rake`)
1. Update the version in `lib/hanami/utils/version.rb`
1. Replace `@since x.x.x` with `@since 1.2.3` in API docs of the entire code base
1. Update `CHANGELOG.md`
1. Write down in a separated file all the contributors, as we want to acknowledge them in the announcement
1. Run `yardoc` and fix the potential problems (`bundle exec yardoc --no-cache --no-save --protected --private --no-api private --markup markdown lib`)
1. Commit "Prepare for v1.2.3"
1. `git push origin master`
1. `git checkout 1.2.x && git merge --no-ff master`
1. `git push origin 1.2.x`
1. Wait for the Travis CI builds for `master` and `1.2.x` branches
1. From 1.2.x branch: `bundle exec rake release`
1. Close the milestone on GitHub