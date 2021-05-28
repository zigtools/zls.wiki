![Kakoune](https://raw.githubusercontent.com/mawww/kakoune/master/doc/kakoune_logo.svg)
![Zig Language Server](https://raw.githubusercontent.com/zigtools/zls/master/.github/assets/zls.svg)

# Introduction

[Kakoune](https://kakoune.org/) is a multiple-selection, UNIX-flavored modal editor.
You can learn more about this editor on their [GitHub](https://github.com/mawww/kakoune) and about its philosophy [here](https://kakoune.org/why-kakoune/why-kakoune.html).

Kakoune supports language protocol servers via a plugin called [kak-lsp](https://github.com/kak-lsp/kak-lsp).

# Installation

Since Kakoune is a Unix editor, the following instructions don't apply to Windows (unless you're using Cygwin or WSL).

## Kakoune

Kakoune is available in several distros, such as Arch Linux, Fedora and Ubuntu. You can install it manually:

``` bash
git clone https://github.com/mawww/kakoune
cd kakoune
make
sudo make install
```

## kak-lsp

kak-lsp is also available in Arch Linux and Fedora, but you can install it manually:

``` bash
git clone https://github.com/kak-lsp/kak-lsp
cd kak-lsp
cargo install --locked --force --path .
```

# Configuration

We first need to configure Kakoune to use the kak-lsp plugin. We need to put this into `~/.config/kak/kakrc`"

``` kak

# connect kak-lsp to the kakoune session
eval %sh{kak-lsp --kakoune -s $kak_session}

# enable for all languages that we want to use the LSP, here we're enabling C++ and Zig.
hook global WinSetOption filetype=(cpp|zig) %{
    lsp-enable-window
    # the options below are optional (and self-explanatory)
    lsp-auto-hover-enable
    lsp-auto-signature-help-enable
    lsp-auto-hover-insert-mode-disable
}

# configure zls: we enable zig fmt, reference and semantic highlighting
hook global WinSetOption filetype=zig %{
    set-option buffer formatcmd 'zig fmt --stdin'
    set-option window lsp_auto_highlight_references true
    set-option global lsp_server_configuration zls.zig_lib_path="/usr/lib/zig"
    set-option -add global lsp_server_configuration zls.warn_style=true
    set-option -add global lsp_server_configuration zls.enable_semantic_tokens=true
    hook window -group semantic-tokens BufReload .* lsp-semantic-tokens
    hook window -group semantic-tokens NormalIdle .* lsp-semantic-tokens
    hook window -group semantic-tokens InsertIdle .* lsp-semantic-tokens
    hook -once -always window WinSetOption filetype=.* %{
        remove-hooks window semantic-tokens
    }
}

```

As a last step, we just need to configure the kak-lsp for zls.
We need copy the `kak-lsp.toml` file from the kak-lsp git cloned directory.

``` bash
mkdir -p ~/.config/kak-lsp
cp kak-lsp.toml ~/.config/kak-lsp/
```

And we have to add the following section at the end of ` ~/.config/kak-lsp/kak-lsp.toml`:

``` toml
[language.zig]
filetypes = ["zig"]
roots = ["build.zig"]
command = "zls"
```

You can see what this configuration looks like in action [here](https://imgur.com/a/L73dPzb).