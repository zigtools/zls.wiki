- [Visual Studio Code](#visual-studio-code)
- [Sublime Text](#sublime-text)
  - [Sublime Text 3](#sublime-text-3)
  - [Sublime Text 4](#sublime-text-4)
- [Neovim / Vim8](#neovim--vim8)
  - [CoC](#coc)
    - [With Extension](#with-extension)
    - [Manually](#manually)
  - [YouCompleteMe](#youcompleteme)
  - [nvim-lspconfig](#nvim-lspconfig)
  - [LanguageClient-neovim](#languageclient-neovim)
- [Kate](#kate)
- [Emacs](#emacs)
- [Doom Emacs](#doom-emacs)
- [Spacemacs](#spacemacs)
- [Helix](#helix)
- [Prebuilt Binaries](#prebuilt-binaries)
  - [Latest](#latest)
  - [Release](#release)
- [From Source](#from-source)

## Visual Studio Code

Using ZLS in Visual Studio Code is as simple as installing the [official Zig Language extension](https://marketplace.visualstudio.com/items?itemName=ziglang.vscode-zig) ([open in VSCode](vscode:extension/ziglang.vscode-zig)).

## Sublime Text

### Sublime Text 3

```json
{
    "clients": {
        "zig": {
            "command": ["zls"],
            "enabled": true,
            "languageId": "zig",
            "scopes": ["source.zig"],
            "syntaxes": ["Packages/Zig Language/Syntaxes/Zig.tmLanguage"]
        }
    }
}
```

### Sublime Text 4

```json
{
    "clients": {
        "zig": {
            "command": ["zls"],
            "enabled": true,
            "selector": "source.zig"
        }
    }
}
```

## Neovim / Vim8

### CoC

#### With Extension

Run `:CocInstall coc-zls` to install [coc-zls](https://github.com/xiyaowong/coc-zls). This extension supports the same functionality as the VS Code extension.

#### Manually

```json
{
    "languageserver": {
        "zls" : {
            "command": "command_or_path_to_zls",
            "filetypes": ["zig"]
        }
    }
}
```

### YouCompleteMe

- Install YouCompleteMe from [here](https://github.com/ycm-core/YouCompleteMe.git).
- Add these lines to your vimrc:

```vim
"ensure zig is a recognized filetype
autocmd BufNewFile,BufRead *.zig set filetype=zig
let g:ycm_language_server =
    \\ [
    \\{
    \\     'name': 'zls',
    \\     'filetypes': [ 'zig' ],
    \\     'cmdline': [ '/path/to/zls_executable' ]
    \\    }
    \\ ]
```

### nvim-lspconfig

Requires Nvim 0.5 (HEAD)!

- Install nvim-lspconfig from [here](https://github.com/neovim/nvim-lspconfig).
- Install zig.vim from [here](https://github.com/ziglang/zig.vim).

nvim-lspconfig already ships a configuration for zls. A simple `init.vim` might look like this:
```vim
call plug#begin('~/.config/nvim/plugged')
Plug 'neovim/nvim-lspconfig'
Plug 'nvim-lua/completion-nvim'
Plug 'ziglang/zig.vim'
call plug#end()
:lua << EOF
    local lspconfig = require('lspconfig')
    local on_attach = function(_, bufnr)
        vim.api.nvim_buf_set_option(bufnr, 'omnifunc', 'v:lua.vim.lsp.omnifunc')
        require('completion').on_attach()
    end
    local servers = {'zls'}
    for _, lsp in ipairs(servers) do
        lspconfig[lsp].setup {
            on_attach = on_attach,
        }
    end
EOF
" Set completeopt to have a better completion experience
set completeopt=menuone,noinsert,noselect
" Enable completions as you type
let g:completion_enable_auto_popup = 1
```

### LanguageClient-neovim

- Install the LanguageClient-neovim from [here](https://github.com/autozimu/LanguageClient-neovim).
- Edit your neovim configuration and add `zls` for zig filetypes:

```vim
let g:LanguageClient_serverCommands = {
        \\ 'zig': ['~/code/zls/zig-out/bin/zls'],
        \\ }
```

## Kate

- Install language support for Zig from [here](https://github.com/ziglang/kde-syntax-highlighting).
- Enable `LSP client` plugin in Kate settings.
- Add this snippet to `LSP client's` user settings (e.g. `/$HOME/.config/kate/lspclient`)
    (or paste it in `LSP client's` GUI settings)

```json
{
    "servers": {
        "zig": {
            "command": ["zls"],
            "url": "https://github.com/zigtools/zls",
            "highlightingModeRegex": "^Zig$"
        }
    }
}
```

## Emacs

- Install [lsp-mode](https://github.com/emacs-lsp/lsp-mode) from melpa.
- [zig mode](https://github.com/ziglang/zig-mode) is also useful.

```elisp
;; Setup lsp-mode as desired.
;; See https://emacs-lsp.github.io/lsp-mode/page/installation/ for more information.
(require 'lsp-mode)
;; Either place zls in your PATH or add the following:
(setq lsp-zig-zls-executable "<path to zls>")
```

## Doom Emacs

- Enable the `lsp` module.
- Install the [zig-mode](https://github.com/ziglang/zig-mode) package (add `(package! zig-mode)` to your `packages.el` file.
- Add the following to your `config.el`:

```elisp
(use-package! zig-mode
  :hook ((zig-mode . lsp-deferred))
  :custom (zig-format-on-save nil)
  :config
  (after! lsp-mode
    (add-to-list 'lsp-language-id-configuration '(zig-mode . "zig"))
    (lsp-register-client
      (make-lsp-client
        :new-connection (lsp-stdio-connection "<path to zls>")
        :major-modes '(zig-mode)
        :server-id 'zls))))
```

## Spacemacs

- Add `lsp` and `zig` to `dotspacemacs-configuration-layers` in your `.spacemacs` file.
- If you don't have `zls` in your `PATH`, add the following to `dotspacemacs/user-config` in your `.spacemacs` file:

```elisp
(setq lsp-zig-zls-executable "<path to zls>")
```

## Helix

- Just add `zls` to your `PATH`.
- run `hx --health` to check if helix found `zls`.

## Prebuilt Binaries

### Latest

> **Note**
> We currently recommend using the latest binaries as Zig and ZLS are fast-evolving.

|          | x86-64 | AArch64 | x86 |
| -------- | ------ | ------- | ---- |
| Linux    | [x86-64 Linux](https://zig.pm/zls/downloads/x86_64-linux/bin/zls) | [AArch64 Linux](https://zig.pm/zls/downloads/aarch64-linux/bin/zls) | [x86 Linux](https://zig.pm/zls/downloads/x86-linux/bin/zls) | 
| Windows  | [x86-64 Windows](https://zig.pm/zls/downloads/x86_64-windows/bin/zls.exe) | - | [x86 Windows](https://zig.pm/zls/downloads/x86-windows/bin/zls.exe) |
| MacOS    | [x86-64 Macos](https://zig.pm/zls/downloads/x86_64-macos/bin/zls) | [AArch64 MacOS](https://zig.pm/zls/downloads/aarch64-macos/bin/zls) | - |

### Release

Head to the [`Releases`](https://github.com/zigtools/zls/releases) tab and select the right executable in the `Assets` section at the bottom of the latest release.

To `untar` the release artifact, simply install `zstd` with your package manager of choice or other means, and then:

```bash
tar --use-compress-program unzstd -x --strip-components=1 -f [archive] [output_path]
```

## From Source

See [this section](https://github.com/zigtools/zls#from-source) in the README.
