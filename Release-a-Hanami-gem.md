This is the procedure that describes how to release a single Hanami gem.

**For this example, we pretend to release the version `1.2.3` of `hanami-utils`.**

1. `git pull origin master && bundle update && ./script/ci` (or `bundle exec rake`)
2. Update the version in `lib/hanami/utils/version.rb`
3. Replace `@since x.x.x` with `@since 1.2.3` in API docs of the entire code base
4. Update `CHANGELOG.md`
5. Run `yardoc` and fix the potential problems
6. Commit "Prepare for v1.2.3"
7. `git push origin master`
8. `git checkout 1.2.x && git merge --no-ff master`
9. `git push origin 1.2.x`
10. Wait for the Travis CI builds for `master` and `1.2.x` branches
11. From 1.2.x branch: `bundle exec rake release`
12. Close the milestone on GitHub