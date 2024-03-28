> [!TIP]
> It is recommended to use a debug build of ZLS which will include more verbose log messages.
> This can be achieved by [building from source](https://github.com/zigtools/zls#from-source) without `-Doptimize`.

| Code Editor         | Instructions                                  | Notes                                                                                                             |
| ------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Visual Studio Code  | Bottom Panel -> Output -> Zig Language Server | requires the `ziglang.vscode-zig` extension                                                                       |
| Sublime Text        | `LSP: Toggle Log Panel`                       | requires the `LSP` package                                                                                        |
| NeoVim/Vim with CoC | `:CocCommand workspace.showOutput`            | [CoC Debug language server](https://github.com/neoclide/coc.nvim/wiki/Debug-language-server#using-output-channel) |
| nvim-lspconfig      | `:LspLog`                                     | [nvim-lspconfig Troubleshooting](https://github.com/neovim/nvim-lspconfig#troubleshooting)                        |
| Emacs with LSP-Mode | `lsp-workspace-show-log`                      | [LSP Mode Troubleshooting](https://emacs-lsp.github.io/lsp-mode/page/troubleshooting/#troubleshooting)            |
| Kate                | Bottom Sidebar -> Output                      |                                                                                                                   |
| Helix               | `Open the helix log file.`                    |                                                                                                                   |

If your code editor or extension is not included in the above table, feel free to open an issue about it.