> [!TIP]
> A non-debug build of ZLS will report info, warn and error log messages.
>
> It is recommended to [building from source](https://github.com/zigtools/zls#from-source) without `-Doptimize` to include more verbose log messages.

| Code Editor         | Instructions                                  | Notes                                                                                                             |
| ------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Visual Studio Code  | Bottom Panel -> Output -> Zig Language Server | requires the `ziglang.vscode-zig` extension                                                                       |
| Sublime Text        | `LSP: Toggle Log Panel`                       | requires the `LSP` package                                                                                        |
| JetBrains IDE with ZigBrains | Start the editor through the terminal |                                                                                                                   |
| Helix               | `Open the helix log file. [:log-open]`        |                                                                                                                   |
| nvim-lspconfig      | `:LspLog`                                     | [nvim-lspconfig Troubleshooting](https://github.com/neovim/nvim-lspconfig#troubleshooting)                        |
| NeoVim/Vim with CoC | `:CocCommand workspace.showOutput`            | [CoC Debug language server](https://github.com/neoclide/coc.nvim/wiki/Debug-language-server#using-output-channel) |
| Emacs with LSP-Mode | `lsp-workspace-show-log`                      | [LSP Mode Troubleshooting](https://emacs-lsp.github.io/lsp-mode/page/troubleshooting/#troubleshooting)            |
| Kate                | Bottom Sidebar -> Output                      |                                                                                                                   |


If your code editor or extension is not included in the above table, feel free to open an issue about it or edit this page directly.