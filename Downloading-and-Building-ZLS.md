This page describes how to download or clone zls and where it should be within your computer. In order to use it, you will need a client plugin for your text editor or IDE. To install zls for your editor, select the appropriate page from the right side of the wiki.


***


`zls` can be obtained via an official release on the GitHub Releases page, or by cloning the latest development version with Git.

If you are unsure, or don't care, we recommend using an official release.

### Using an Official Release

Go to https://github.com/zigtools/zls/releases and click the one for your computer. The name will begin with x86_64 for 64-bit computers, and i386 for 32-bit computers.

Open the archive to see what it holds! It should be about 5 different files. We need to make a folder to hold `zls`.

**If you are on Windows:** open the File Explorer and create a folder in `C:\Program Files\` called `zls`. It will ask you to confirm.

**If you are on macOS:** open the Finder and create a folder called `zls` in the [Downloads folder](https://support.apple.com/guide/mac-help/aside/glos170bc29a/11.0/mac/11.0).

Or, **if you are on Linux, a BSD, or some Unix-like:** create a folder called `zls` in your home directory, or anywhere else you like.

Now copy all of the files from the archive into that folder you made.

### Cloning With Git

If you want to use latest version of zls then you will need to have Git installed to clone from source.

Open a terminal (Command Prompt on Windows) and navigate to your projects directory or somewhere you don't mind zls being for a long while. Then, to download zls with Git:

```
git clone --recurse-submodules https://github.com/zigtools/zls.git
```

A directory named `zls` will be made. Change into it (`cd zls`) and build it using [Zig master](https://ziglang.org/download/):

```bash
zig build -Drelease-safe
```

The executable will be saved to `zig-out/bin/zls`.

In the future you can update zls source by running this in your `zls` directory:

```bash
git pull
git submodule update --init --recursive
```

*For more information about configuring zls, please see [the section on the readme page](https://github.com/zigtools/zls/blob/master/README.md#configuration-options).*

#### Build Options
| Option | Type | Default Value | What it Does |
| --- | --- | --- | --- |
| `-Ddata_version` | string (`master`, `0.7.0` or `0.7.1`) | master | The verison of the Zig code that you want to use zls on. Selects the used definition file from the `src/data` folder.|