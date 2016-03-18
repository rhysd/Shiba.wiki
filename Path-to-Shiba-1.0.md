- [x] `watcher` refactorings

Send only path to renderer process from main process.  Currently whole text is sent to renderer process but ipc of Electron is not fast.  Converting markdown document to HTML will be performed in renderer process asynchronously.

- [ ] Add gantt charts support for mermaid.js

- [x] Task list
- [ ] [search in page](https://github.com/atom/electron/blob/master/docs/api/web-contents.md#webcontentsfindinpagetext-options) feature using [found-in-page event](https://github.com/atom/electron/blob/master/docs/api/web-contents.md#event-found-in-page)
- [ ] Replace 'open in external' hack with marked renderer customization