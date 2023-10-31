<div align="center">
    <a href="https://github.com/WehrWolff/babel"><img src="https://github.com/WehrWolff/vscode-babel/blob/main/media/hint.png"></a>
</div>

# Welcome to the vscode-babel wiki!

This is the official wiki for the Babel Language Support VS Code Extension. It aims to provide information about both this repository 
and the extension itself. You can use the sidebar to navigate through this wiki and find the pages you are looking for.

This home page is going over how the vscode-babel repository works.

## Resources and Guidelines

### Resources

- **Website:** `COMING SOON`
- **Source Code:** <https://github.com/WehrWolff/vscode-babel>
- **Packages:** `COMING SOON`
- **Code Coverage:** `COMING SOON`

This repository also provides a place for [discussions](https://github.com/WehrWolff/vscode-babel/discussions) and documentation (at this wiki).

#### External Resources

- **StackOverflow:** <https://stackoverflow.com/tags/babel-lang> `COMING SOON`

### License

The code of this repository is licensed under the BSL-1.0 license (Boost Software License). It is simple permissive license only requiring preservation of copyright and license notices for source (and not binary) distribution. It allows licensed works, modifications, and larger works to be distributed under different terms and without source code. It permits private as well as commercial use and allows modification and distribution of the source code under the condition that there is a license and copyright notice for the source. The license does not guarantee liabilities or warranties.

You can find the license file of this repository [here](https://github.com/WehrWolff/vscode-babel/blob/main/LICENSE.md). <br>
You can find more information for this license [here](https://www.boost.org/users/license.html).

**Please note that this is only a fundamental summary of the license and _not_ legal advise.**

### New developers

New developers may find the notes in [CONTRIBUTING](https://github.com/WehrWolff/vscode-babel/blob/main/CONTRIBUTING.md) helpful to start contributing to this repository. You can also check out this repositories [Security Policy](https://github.com/WehrWolff/vscode-babel/blob/main/SECURITY.md). Please make sure to follow the [Code of Conduct](https://github.com/WehrWolff/vscode-babel/blob/main/CODE_OF_CONDUCT.md).

## Installation

### From the VS Code extensions tab

Navigate to the VS Code extension tab and search for `Babel`. Alternatively you can find the extension on the VS Code [marketplace](https://marketplace.visualstudio.com/vscode).
`This is currently not available as the extension is not released to the marketplace.`

### From .vsix file

Head over to the [releases](https://github.com/WehrWolff/vscode-babel/releases) of this repository. Once there you can choose the version you want to install (we recommend you use the [latest release](https://github.com/WehrWolff/vscode-babel/releases)). You will find a .vsix file in every release, which you can download.

Navigate to the VS Code extensions tab and click on the three dots above the search bar. Then select Install from VSIX..., select the file and click Install.

### Installing an unreleased version

- :warning: Most of the time it is not advised that you install an unreleased version, as these are are more likely to include bugs and potentially security issues. Everything that is unreleased can differ from previous versions, some functionalities might be (temporarily) removed, so there is not even a guarantee that your installation will work at all.

If you still want to proceed you can follow the steps below:

- :rotating_light: **<u>Make sure that the latest commit was not too recent, that all checks have passed and that you are on the</u> `main` 
  <u>branch.</u>** :rotating_light:

**If this is not the case there really are no guarantees anymore. You better know damn well what you are doing! And you reading this guide is probably already a massive red flag.**

Head over to the [source code](https://github.com/WehrWolff/vscode-babel/tree/main). Click on the green Code button and press Download ZIP (make sure you are in the Local tab). Extract all files once your download has finished.

Alternatively you can run the following command ([install git if the command wasn't found](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)):

    git clone https://github.com/WehrWolff/vscode-babel.git

Using the terminal navigate into the installed folder (`cd /path/to/folder`), then run:

    vsce package

After running `vsce package` successfully follow the steps at [From .vsix file](https://github.com/WehrWolff/vscode-babel/wiki#from-vsix-file) (second paragraph) <br>
In case the vsce command is not found, install it via [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm):

    npm install --global @vscode/vsce

## Source Code Organization

The source code is organized as follows:

| Directory         | Contents                                           |
| -                 | -                                                  |
| `dist/`           | compiled files                                     |
| `media/`          | design for the repository                          |
| `resources/`      | design for the extension (logos, file icons, etc.) |
| `src/`            | source for Babel Language Support core             |
| `syntaxes/`       | tmLanguage.json files for syntax highlighting      |