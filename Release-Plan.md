Use the following template to create an issue for release.

```
# Release candidate (DATE)
-   [ ] Announce the release, leave enough time for teams to surface any last minute issues that need to get in before freeze. Make sure debugger and gopls teams are looped in as well.
-   [ ] Create a milestone with the issues that are fixed by this release
-	[ ] Update `master` for the release
	-	[ ] Update hardcoded latest version for `dlv-dap` and `gopls`
	-   [ ] Update [`CHANGELOG.md`](https://github.com/golang/vscode-go/blob/master/CHANGELOG.md)
        -   [ ] Make sure the "Thanks" section is up-to-date
        -   [ ] Check the Markdown rendering to make sure everything looks good
-   [ ] Update `release` for the release
    -   [ ] Create a branch against `release` for a pull request
    -   [ ] Merge changes from `master` to prepare for the release
    -   [ ] Change the version in [`package.json`](https://github.com/golang/vscode-go/blob/master/package.json) from a `-dev` suffix
    -   [ ] Run `npm install` to make sure [`package-lock.json`](https://github.com/golang/vscode-go/blob/master/package.json) is up-to-date
    -   [ ] Update the license file (`$ tools/license.sh; mv LICENSE.prod LICENSE`)
-   [ ] Check the [Long Tests status](https://github.com/golang/vscode-go/actions?query=workflow%3A%22Long+Tests%22)  is green. Otherwise, fix the tests, send cls for review, submit them, and repeat. 
-   [ ] Perform manual [smoke tests]( https://github.com/golang/vscode-go/wiki/SmokeTest.md)
-   [ ] Create new version tag for X.XX.X-rc.1 at gerrit’s vscode-go [repo management page](https://go-review.googlesource.com/admin/repos/vscode-go,tags)
-   [ ] Go to the release page https://github.com/golang/vscode-go/releases and check if the new release candidate is up. If necessary, you can manually edit the comment by clicking the “Edit” button. Don’t mutate uploaded vsix.
-   [ ] Ask editor team and contributors to this release to test the release candidate

# Release Candidate >1 (if necessary)
- 	[ ] Fix any bugs on `master` and cherry pick changes to `release
-   [ ] Create new version tag for X.XX.X-rc.1 at gerrit’s vscode-go [repo management page](https://go-review.googlesource.com/admin/repos/vscode-go,tags)
-   [ ] Go to the release page https://github.com/golang/vscode-go/releases and check if the new release candidate is up. If necessary, you can manually edit the comment by clicking the “Edit” button. Don’t mutate uploaded vsix.
-   [ ] Ask editor team and contributors to this release to test the release candidate


# Final (DATE)
-	[ ] Tag the new release
-	[ ] Update the release description with CHANGELOG contents
-	[ ] Close the milestone

# Prepare for the Next Release
-   [ ] Update `master` post-release
    -   [ ] Bump the version number to the next monthly ("X.XX.X-dev") release in the `master` branch
        -   [ ] `package.json`
        -   [ ] `package-lock.json`
```
---

Want to contribute to this wiki?</b> <a href="https://github.com/golang/vscode-go/edit/master/docs/Release-Plan.md" style="right: -5px; z-index: 2">
<svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-pencil"><path fill-rule="evenodd" d="M11.013 1.427a1.75 1.75 0 012.474 0l1.086 1.086a1.75 1.75 0 010 2.474l-8.61 8.61c-.21.21-.47.364-.756.445l-3.251.93a.75.75 0 01-.927-.928l.929-3.25a1.75 1.75 0 01.445-.758l8.61-8.61zm1.414 1.06a.25.25 0 00-.354 0L10.811 3.75l1.439 1.44 1.263-1.263a.25.25 0 000-.354l-1.086-1.086zM11.189 6.25L9.75 4.81l-6.286 6.287a.25.25 0 00-.064.108l-.558 1.953 1.953-.558a.249.249 0 00.108-.064l6.286-6.286z"></path></svg>
</a>

Update [the source](https://github.com/golang/vscode-go/edit/master/docs/Release-Plan.md) and send a PR.