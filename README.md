# REST Explorer — Releases

Public VSIX releases of **REST Explorer**, a VS Code extension to explore, send
and inspect REST APIs from plain-text `.http` / `.rest` files: CodeLens send,
rich response viewer, environments and variables, request history, GraphQL,
Swagger/OpenAPI import, and code snippet generation.

## Install

1. Download `vscode-restexplorer-0.1.0.vsix` from the latest release.
2. In VS Code: Extensions view → `...` menu → **Install from VSIX...** → pick the file.
3. Or from a terminal: `code --install-extension vscode-restexplorer-0.1.0.vsix`

Requires VS Code `^1.150.0`.

## Verify download

Each release includes a `.sha256` file. Check it before installing:

```bash
sha256sum -c vscode-restexplorer-0.1.0.vsix.sha256
```

## Source

REST Explorer is a continuation of the MIT-licensed
[REST Client](https://github.com/Huachao/vscode-restclient) extension.
The source repository is private; this repository only carries release packages.
