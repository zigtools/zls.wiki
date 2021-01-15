![Zig Language Server](https://raw.githubusercontent.com/zigtools/zls/master/.github/assets/zls.svg) (for VS Code)

#### What is ZLS?
`zls` is a language server for Zig, which means that it understands Zig code and provides autocomplete features, snippets, error messages, and more, all within your preferred code editor. `zls` acts as the "server", reading Zig code and providing autocompletion and other messages, as requested by a "client". Clients are the plugins you install in Visual Studio Code, Vim, or other editors to use Zig. This process the client and server communicate is known as the [Language Server Protocol](https://microsoft.github.io/language-server-protocol).

#### Let's install it!
To use Zig in Visual Studio Code, we will need to have `zls` and the client extension from the Visual Studio marketplace.

First, download `zls` from [the Releases page](https://github.com/zigtools/zls/releases) and put its folder somewhere on your computer. Since the folder may be called `x86_64-windows`, for example, you may safely rename it as `zls` instead.

*For detailed instructions describing how to download or clone ZLS and where to put its files, see the page about [Downloading ZLS](/zigtools/zls/wiki/Downloading-and-Building-ZLS).*

After downloading `zls`, we will install the [ZLS for VSCode](https://marketplace.visualstudio.com/items?itemName=AugusteRame.zls-vscode) extension from the extensions tab in Visual Studio Code:

![The ZLS for VSCode Extension](https://raw.githubusercontent.com/zigtools/zls/master/.github/assets/wiki/extension-in-vscode.png)

#### Configuring the Extension

So the server is installed somewhere, and the client extension has been installed as well. The only thing left to do is configure the extension and let it know where `zls` is at in your computer.

To edit the extension, open Settings (`Ctrl + ,`), expand the Extensions section on the left, and you may find "Zig language client" at the very bottom. Copy the path to the `zls` folder from File Explorer on Windows, Finder on macOS, or the terminal; and paste it into the input for "Zig Language Client: Path" in the settings window.

But that's only the path to the parent folder, so we will add `\zls.exe` for Windows or `/zls` otherwise. Your final settings should look like this:

![Configuring the Extension](https://raw.githubusercontent.com/zigtools/zls/master/.github/assets/wiki/path-setting-in-vscode-extension.png)