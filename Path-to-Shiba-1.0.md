## `watcher` refactorings

Send only path to renderer process from main process.  Currently whole text is sent to renderer process but ipc of Electron is not fast.  Converting markdown document to HTML will be performed in renderer process asynchronously.

## Add gantt charts support for mermaid.js