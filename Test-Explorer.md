
## Implementation (src/goTest)
### Mapping tests

`TestItem`s themselves cannot be used with `Map`s. For non-primitive (object)
keys, Map uses strict equality. Two objects are only strictly equal to each
other if they are the exact same object. Because of this, `TestItem`s cannot be
used as map keys, as the extension host may provide different objects for the
same test. Therefore, if we want to use `TestItem`s as a map key, we must use
their ID instead.
---

Want to contribute to this wiki?</b> <a href="https://github.com/golang/vscode-go/edit/master/docs/Test-Explorer.md" style="right: -5px; z-index: 2">
<svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-pencil"><path fill-rule="evenodd" d="M11.013 1.427a1.75 1.75 0 012.474 0l1.086 1.086a1.75 1.75 0 010 2.474l-8.61 8.61c-.21.21-.47.364-.756.445l-3.251.93a.75.75 0 01-.927-.928l.929-3.25a1.75 1.75 0 01.445-.758l8.61-8.61zm1.414 1.06a.25.25 0 00-.354 0L10.811 3.75l1.439 1.44 1.263-1.263a.25.25 0 000-.354l-1.086-1.086zM11.189 6.25L9.75 4.81l-6.286 6.287a.25.25 0 00-.064.108l-.558 1.953 1.953-.558a.249.249 0 00.108-.064l6.286-6.286z"></path></svg>
</a>

Update [the source](https://github.com/golang/vscode-go/edit/master/docs/Test-Explorer.md) and send a PR.