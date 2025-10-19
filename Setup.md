# Table of Contents
- [Prerequisites](#prerequisites)
  - [MacOS](#macos)
  - [Windows](#windows)
- [IDE Integration](#ide-integration)
  - [VSCode](#vscode)
  - [IntelliJ](#intellij)
  - [Neovim](#neovim)

# Prerequisites

The following general software needs to be installed on your local machine:
1. `JDK 21` - We use `openjdk`, but feel free to use `coretto` or any other distribution if you would like. 
1. `maven` - Package manager to manage all our Java dependencies
1. `just` - The runner for `Justfiles`, which we use to consolidate our run commands.
1. `dotenvx` - Used to load environment variables from the root `.env` file.
1. `node` - Javascript runtime to run our frontend TypeScript code.
1. `corepack` - A package manager for package managers (???) to help us set a consistent `pnpm` version across all devs.
1. `pnpm@9` - Package manager that works faster than the default npm package manager.

## MacOS

The following instructions are using `homebrew` ([install instructions here](https://brew.sh/)), but it is not a requirement; you can follow along by installing all packages manually (though we would recommend against it).

1. Install `openjdk@21`:
   ```bash
   brew install openjdk@21
   ```

1. Install `maven`:
   ```bash
   brew install maven
   ```

1. Install `node`:
   ```
   brew install node
   ```

1. You must then setup `corepack`. You can follow the instructions [here](https://github.com/nodejs/corepack?tab=readme-ov-file#how-to-install) on how to install and setup `corepack`. Once setup, simply enable `pnpm` on `corepack` like so:
   ```
   corepack enable pnpm
   ```

1. Install `dotenvx`:
   ```bash
   brew install dotenvx/brew/dotenvx
   ```

1. Install `just`:
   ```bash
   brew install just
   ```

## Windows

Unfortunately, I don't have a Windows machine that I develop on anymore, so I am unable to provide solid instructions for setup. However, you should be able to follow the exact same directions for [MacOS](#MacOS) but with `WinGet`/`Scoopy` or manually installing each software.

# IDE Integration

## VSCode

> **NOTE**: If you launch the codebloom workspace in VSCode, it will prompt you to install recommended extensions to the workspace, which will include everything below.
> <br /><img width="470" height="135" alt="image" src="https://github.com/user-attachments/assets/c017f866-e7ee-4f02-b978-32ebe318db2f" />



You need to install the following plugins:
1. **EditorConfig** - Applies consistent spacing width and type across all editors 
1. **Checkstyle for Java** - Java static analyzer
1. **Prettier** - Javascript formatter
   - Helps maintain consistent styling
   - Configure format on save [following these instructions](https://stackoverflow.com/questions/39494277/how-do-you-format-code-on-save-in-vs-code)
1. **ESLint** - Javascript linter
   - Integrates with your project's ESLint configuration
1. **Babel JavaScript** - Improves JSX syntax highlighting
1. **Docker** - Provides Dockerfile IntelliSense
1. **DotENV** - `.env` file syntax highlighting
1. **Prettier Typescript Errors**: Simplifies complex TypeScript error messages
1. **Extension Pack for Java**
   - Includes debuggers, formatters, and managers
   - Supports format on save
1. **Spring Boot Extension Pack** - Additional Spring Boot-specific tooling
1. **Tailwind CSS IntelliSense** - Provides intelligent suggestions for Tailwind classes
1. **XML by RedHat**
   - Official XML language support and formatter
   - Important for editing Java XML files like pom.xml

[.vscode/](https://github.com/tahminator/codebloom/tree/main/.vscode) defines some workspace defaults to help make development consistent.

## IntelliJ

You need to install the following plugins:
1. **EditorConfig** - Applies consistent spacing width and type across all editors 
1. **Checkstyle-IDEA** - Java static analyzer

The Eclipse formatter and everything else should just work out of the box. You may need to install some plugins for TypeScript support, including Prettier, ESLint, Babel, Prettier, Tailwind, and more.

## Neovim

> **NOTE**: This may vary greatly by the current configuration of Neovim, but the following setup _should_ work out the box using `LazyVim`.

You need to install the following plugins:
1. **nvim-jdtls** - LSP for Java in Neovim (Install as a plugin, not `Mason`)
   - `nvim-jdtls` may require some additional configuration. If it helps, my current config can be found [here](https://github.com/tahminator/dotfiles/blob/main/.config/nvim/lua/plugins/jdtls.lua)
1. **none-ls** - Provide a code bridge to formatting & LSP diagonostics. (Specifically used for Checkstyle formatting)
1. **vtsls** - LSP for TypeScript in Neovim (can install through `Mason`)
1. **eslint-lsp** - LSP Protocol for ESLint (can install through `Mason`)
1. **tailwindcss-language-server** - LSP for Tailwind (can install through `Mason`)
1. **json-lsp** - (Optional) LSP for JSON (can install through `Mason`)
1. **dockerfile-language-server** - (Optional) LSP for Dockerfile (can install through `Mason`)

There is a [.lazy.lua](https://github.com/tahminator/codebloom/tree/main/.lazy.lua) file in the root directory that will apply some default, but only for `LazyVim`. Of course, you may replicate the behavior in your own distribution (and maybe even create a pull request with the changes if you would like).


