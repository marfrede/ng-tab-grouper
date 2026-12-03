# Publishing a new version

1. commit code changes.
2. test locally (with F5 in VS Code)
3. `npm version patch` (or `minor` / `major`, see `npm version --help`)
4. `git push --follow-tags`
5. wait for the **Release** run under [Actions](https://github.com/marfrede/ng-tab-grouper/actions) to finish.
6. download the `.vsix` from the new [GitHub Release](https://github.com/marfrede/ng-tab-grouper/releases).
7. go to [publishers page](https://marketplace.visualstudio.com/manage/publishers/marvinfrede) → ⋮ → Update → upload the `.vsix`.
8. wait until verification is done and the new version shows a green check.

_never reuse a version number. If a release fails, bump again._
