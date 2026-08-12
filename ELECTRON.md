# Electron compatibility

Fork of [`tojocky/node-printer`](https://github.com/tojocky/node-printer) with:

- `nan@2.28.0` (V8 13+ / Electron 42+ ExternalPointerTypeTag)
- C++20 in `binding.gyp` (required by current Electron/Node headers)
- Soft `install` script so host Node does not need to compile during `yarn install`

Host apps should rebuild with `electron-builder install-app-deps` or `@electron/rebuild`.
