Welcome to the VSCode Go Wiki!

### 📣 News and Upcoming Changes

[Remote attach debugging](./debugging#connecting-to-headless-delve-with-target-specified-at-server-start-up) is now available via Delve's native DAP implementation with Delve v1.7.3 or newer.
We plan to enable this as the default in 2022 H1 to enhance remote debugging with the same
[debugging features](./debugging) that are already in use for local debugging.
We recommend switching your remote attach configurations in `launch.json` to use
`"debugAdapter":"dlv-dap"` now to verify that this works for you.
Please [file a new issue](https://github.com/golang/vscode-go/issues/new/choose) if you encounter any problems.

### User Documentation

* [Overview of Extension Features](features)

* [Debugging Feature](debugging)
* [Diagnostics](https://github.com/golang/tools/blob/master/gopls/doc/analyzers.md)
* [Setting Up Your Workspace](https://github.com/golang/tools/blob/master/gopls/doc/workspace.md)

* [Available Settings](settings)
* [List of Extension Commands](commands)
* [Commonly Used `tasks.json` Setup](tasks)
* [3rd-party Tools Used By Extension](tools)
* [User Interface](ui)
* [FAQs](faq)
* [Troubleshooting](troubleshooting)
* [Advanced Topics](advanced)
* [How to Contribute](contributing)


---
[*✏️ Want to contribute to this wiki?*](https://github.com/golang/vscode-go/edit/master/docs/Home.md)

Update [the source](https://github.com/golang/vscode-go/edit/master/docs/Home.md) and send a PR.