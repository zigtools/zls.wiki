# Install ZLS

> [!NOTE]
> Visual Studio Code users do not need to install Zig or ZLS manually and can continue [here](#visual-studio-code).

> [!WARNING]
> A tagged release of ZLS is **only** compatible with the same tagged release of Zig.
> 
> A nightly/master build of ZLS is **only** compatible with nightly/master Zig. Do **not** use it with a tagged release of Zig and always update Zig and ZLS together.

## Prebuilt Binaries

> [!TIP]
> It is recommended to add Zig to your `PATH` before installing ZLS.

### Latest nightly

> [!NOTE]
> **LINUX**: The `zls` file is not executable by default, but that is needed to be functional. Run `chmod +x zls` to make `zls` executable.

|         | x86-64                                                                                                    | x86                                                                                                 | AArch64                                                                                             |
| ------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Linux   | [x86-64 Linux](https://zigtools-releases.nyc3.digitaloceanspaces.com/zls/master/x86_64-linux/zls)         | [x86 Linux](https://zigtools-releases.nyc3.digitaloceanspaces.com/zls/master/x86-linux/zls)         | [AArch64 Linux](https://zigtools-releases.nyc3.digitaloceanspaces.com/zls/master/aarch64-linux/zls) |
| Windows | [x86-64 Windows](https://zigtools-releases.nyc3.digitaloceanspaces.com/zls/master/x86_64-windows/zls.exe) | [x86 Windows](https://zigtools-releases.nyc3.digitaloceanspaces.com/zls/master/x86-windows/zls.exe) | -                                                                                                   |
| MacOS   | [x86 MacOS](https://zigtools-releases.nyc3.digitaloceanspaces.com/zls/master/x86_64-macos/zls)            | -                                                                                                   | [AArch64 Macos](https://zigtools-releases.nyc3.digitaloceanspaces.com/zls/master/aarch64-macos/zls) |

A [JSON Index](https://zigtools-releases.nyc3.digitaloceanspaces.com/zls/index.json) of all recent ZLS versions is also available.

### Release

Head to the [`Releases`](https://github.com/zigtools/zls/releases) tab and select the right executable in the `Assets` section at the bottom of the latest release.

```bash
tar -x --strip-components=1 -f [archive] [output_path]
```

## From Source

> [!IMPORTANT]
> The master branch **cannot** be build with a tagged release of Zig. 
>
> Use `git checkout $TAGGED_VERSION` (example: `git checkout 0.11.0`) to checkout a tagged release of ZLS.

Building ZLS requires [a build of Zig master](https://ziglang.org/download/). 

```bash
git clone https://github.com/zigtools/zls
cd zls
zig build -Doptimize=ReleaseSafe
```

# Install Editor Extension

> [!TIP]
> Many editor extensions can find Zig and ZLS automatically by adding them to your `PATH`.

## Visual Studio Code

Using ZLS in Visual Studio Code is as simple as installing the [official Zig Language extension](https://marketplace.visualstudio.com/items?itemName=ziglang.vscode-zig) ([open in VSCode](vscode:extension/ziglang.vscode-zig)).

## Sublime Text

1. install the [LSP](https://github.com/sublimelsp/LSP) and [sublime-zig-language](https://github.com/ziglang/sublime-zig-language) package ([Package Control Usage](https://packagecontrol.io/docs/usage))
2. place the following snippet in the `LSP.sublime-settings` (Preferences -> Package Settings -> LSP -> Settings)
3. place the following snippet in the `Zig.sublime-settings` (Preferences -> Package Settings -> Zig -> Settings)

<details>
<summary>show <b>Zig.sublime-settings</b></summary>

```json5
// Zig.sublime-settings
{
    // ZLS will run format on save
    "zig.fmt.on_save": false,
    // automatically hide the build/fmt output panel 
    "zig.quiet": true,
}
```

</details>

### Sublime Text 4

<details>
<summary>show <b>LSP.sublime-settings</b></summary>

```json5
// LSP.sublime-settings
{
    // General settings
    // Keep in mind that these settings apply to any language and not just Zig.

    // ZLS uses `zig fmt` as the formatter.
    // The Zig FAQ answers some questions about `zig fmt`:
    // https://github.com/ziglang/zig/wiki/FAQ
    "lsp_format_on_save": true,
    "lsp_code_actions_on_save": {
      // Enable code actions that currently supports adding and removing discards.
      "source.fixAll": true,
    },
    // Show inlay hints in the editor. Inlay hints are short annotations within the code,
    // which show variable types or parameter names.
    "show_inlay_hints": true,
    "semantic_highlighting": true,

    "clients": {
        "zig": {
            // Enable or disable this client configuration.
            "enabled": true,
            // The command line required to run the server.
            "command": ["/path/to/zls_executable"],
            "selector": "source.zig",
            // There are two ways to set config options:
            //   - edit your `zls.json` that applies to any editor that uses ZLS
            //   - set in-editor config options with the `settings` field below.
            //
            // Further information on how to configure ZLS:
            // https://github.com/zigtools/zls/wiki/Configuration
            "settings": {
                // Whether to enable build-on-save diagnostics
                // "enable_build_on_save": true,

                // omit the following line if `zig` is in your PATH
                "zig_exe_path": "/path/to/zig_executable"
            }
        }
    }
}
```

</details>

### Sublime Text 3

<details>
<summary>show <b>LSP.sublime-settings</b></summary>

```json5
// LSP.sublime-settings
{
    "clients": {
        "zig": {
            "command": ["/path/to/zls_executable"],
            "enabled": true,
            "languageId": "zig",
            "scopes": ["source.zig"],
            "syntaxes": ["Packages/Zig Language/Syntaxes/Zig.tmLanguage"]
        }
    }
}
```

</details>

## CLion / other JetBrains IDEs

- Install the [ZigBrains](https://plugins.jetbrains.com/plugin/22456-zigbrains) plugin from the marketplace
- Restart the IDE (necessary for the plugin to integrate itself correctly)

If you have both `zig` and `zls` on $PATH, then the plugin should automatically detect both.

If not, Go to `Settings` -> `Languages & Frameworks` -> `Zig`, and point the `Toolchain Location` and `ZLS path` to the zig compiler's directory and the ZLS executable, respectively.

If everything is set up correctly, an LSP status indicator should appear in the bottom right corner and turn to green when you open a .zig file in the editor.

## Helix

If `zls` and `zig` are in your `PATH`, everything should work out of the box.

To apply in-editor configuration or manually specify paths to `zls` or `zig`, open `<config_dir>/helix/languages.toml` and add the following:

<details>

<summary>show <b>languages.toml</b></summary>

```toml
[language-server.zls]
# omit the following line if `zls` is in your PATH
command = "/path/to/zls_executable"
# There are two ways to set config options:
#   - edit your `zls.json` that applies to any editor that uses ZLS
#   - set in-editor config options with the `config.<name>` fields below.
#
# Further information on how to configure ZLS:
# https://github.com/zigtools/zls/wiki/Configuration

# Whether to enable build-on-save diagnostics
# config.enable_build_on_save = true
# omit the following line if `zig` is in your PATH
config.zig_exe_path = "/path/to/zig_executable"
```

</details>

Further information on [languages.toml files](https://docs.helix-editor.com/languages.html#languagestoml-files)

To make sure that Zig and ZLS are set up as expected you should run the Helix [health check](https://github.com/helix-editor/helix/wiki/Healthcheck):
```
hx --health zig
```

For more information on the health check results refer to [Health check](https://github.com/helix-editor/helix/wiki/Healthcheck).

## Neovim / Vim8

> [!WARNING]
> The [mason](https://github.com/williamboman/mason.nvim) package manager can only install the latest tagged release of ZLS which should **not** be used with Zig master.
> Do **not** use ZLS from mason with Zig master. 

### nvim-lspconfig

The following two configs **only** contain the necessary ZLS specific configuration. Please refer to [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) on how to setup everything else like [keybindings](https://github.com/neovim/nvim-lspconfig?tab=readme-ov-file#suggested-configuration) or [autocompletion](https://github.com/neovim/nvim-lspconfig/wiki/Autocompletion).

Install vim-plug plugin manager from [here](https://github.com/junegunn/vim-plug).

#### `init.lua` with [vim-plug](https://github.com/junegunn/vim-plug)

<details>

<summary>show config</summary>

```lua
local vim = vim
local Plug = vim.fn['plug#']

vim.call('plug#begin')
Plug('neovim/nvim-lspconfig') -- https://github.com/neovim/nvim-lspconfig
Plug('ziglang/zig.vim') -- https://github.com/ziglang/zig.vim
vim.call('plug#end')

local lspconfig = require('lspconfig')
lspconfig.zls.setup {
  -- Server-specific settings. See `:help lspconfig-setup`

  -- omit the following line if `zls` is in your PATH
  cmd = { '/path/to/zls_executable' },
  -- There are two ways to set config options:
  --   - edit your `zls.json` that applies to any editor that uses ZLS
  --   - set in-editor config options with the `settings` field below.
  --
  -- Further information on how to configure ZLS:
  -- https://github.com/zigtools/zls/wiki/Configuration
  settings = {
    zls = {
      -- omit the following line if `zig` is in your PATH
      zig_exe_path = '/path/to/zig_executable',
    }
  }
}
```

</details>

#### `init.vim` with [vim-plug](https://github.com/junegunn/vim-plug)

<details>

<summary>show config</summary>

```lua
call plug#begin('~/.config/nvim/plugged')
Plug 'neovim/nvim-lspconfig' " https://github.com/neovim/nvim-lspconfig
Plug 'ziglang/zig.vim' " https://github.com/ziglang/zig.vim
call plug#end()

:lua << EOF
  local lspconfig = require('lspconfig')
  lspconfig.zls.setup {
    -- Server-specific settings. See `:help lspconfig-setup`

    -- omit the following line if `zls` is in your PATH
    cmd = { '/path/to/zls_executable' },
    -- There are two ways to set config options:
    --   - edit your `zls.json` that applies to any editor that uses ZLS
    --   - set in-editor config options with the `settings` field below.
    --
    -- Further information on how to configure ZLS:
    -- https://github.com/zigtools/zls/wiki/Configuration
    settings = {
      zls = {
        -- omit the following line if `zig` is in your PATH
        zig_exe_path = '/path/to/zig_executable',
      }
    }
  }
EOF
```

</details>

### CoC

Add ZLS in your `coc-settings.json` (open it using `:CocConfig`) like this:

```json5
{
    // Show inlay hints in the editor. Inlay hints are short annotations within the code,
    // which show variable types or parameter names.
    "inlayHint.enable": true,
    "semanticTokens.enable": true,

    "languageserver": {
        "zls" : {
            "command": "zls",
            "filetypes": [ "zig", "zon" ]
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

### LanguageClient-neovim

- Install the LanguageClient-neovim from [here](https://github.com/autozimu/LanguageClient-neovim).
- Edit your neovim configuration and add `zls` for zig filetypes:

```vim
let g:LanguageClient_serverCommands = {
        \\ 'zig': ['/path/to/zls_executable'],
        \\ }
```

## Emacs

- Use the inbuilt eglot mode. Make sure Zls is in your path.
- [zig mode](https://github.com/ziglang/zig-mode) is also useful.

Use `M-x eglot` in a zig-mode buffer to start the server.

## Doom Emacs

- Enable `:tools lsp` module.
- Enable `:lang (zig +lsp)` module.
- Run `doom sync` in a terminal.

## Spacemacs

- Add `lsp` and `zig` to `dotspacemacs-configuration-layers` in your `.spacemacs` file.
- If you don't have `zls` in your `PATH`, add the following to `dotspacemacs/user-config` in your `.spacemacs` file:

```elisp
(setq lsp-zig-zls-executable "/path/to/zls_executable")
```

## Kate

Kate has builtin support for Zig and automatically asks you to enable ZLS if if is found in your `$PATH`.

You can enable some LSP related settings like "Inlay Hints" or "Format on Save" under `Settings -> LSP Client -> Client Settings`

If you wish to manually specify the path to the ZLS executable, open `Settings -> LSP Client -> User Server Settings` and add the following snippet:

```json
{
    "servers": {
        "zig": {
            "command": ["/path/to/zls_executable"],
            "url": "https://github.com/zigtools/zls",
            "highlightingModeRegex": "^Zig$"
        }
    }
}
```
