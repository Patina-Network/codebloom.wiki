# Prerequisites

The following general software needs to be installed on your local machine:
1. `JDK 21`: We use `openjdk`, but feel free to use `coretto` or any other distribution if you would like. 
1. `maven`: Package manager to manage all our Java dependencies
1. `just`: The runner for `Justfiles`, which we use to consolidate our run commands.
1. `dotenvx`: Used to load environment variables from the root `.env` file.
1. `node`: Javascript runtime to run our frontend TypeScript code.
1. `corepack`: A package manager for package managers (???) to help us set a consistent `pnpm` version across all devs.
1. `pnpm@9`: Package manager that works faster than the default npm package manager.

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

Unfortunately, I don't have a Windows machine that I develop on anymore, so I am unable to provide solid instructions for setup. However, you should be able to follow the exact same directions for [MacOS](#MacOS) but with `WinGet`/`Scoopy` or manual installations.

# IDE Integration

## VSCode

You need to install the following plugins:
1. EditorConfig: 
1. Prettier: Javascript formatter
   - Helps maintain consistent styling
   - Configure format on save [following these instructions](https://stackoverflow.com/questions/39494277/how-do-you-format-code-on-save-in-vs-code)
1. ESLint: Javascript linter
   - Integrates with your project's ESLint configuration
1. Babel JavaScript: Improves JSX syntax highlighting
1. Docker: Provides Dockerfile IntelliSense
1. DotENV: .env file syntax highlighting
1. Pretty Typescript Errors: Simplifies complex TypeScript error messages
1. Extension Pack for Java:
1. - Includes debuggers, formatters, and managers
   - Supports format on save
1. Spring Boot Extension Pack: Additional Spring Boot-specific tooling
1. SQL Formatter: Formats SQL files with format on save
1. Tailwind CSS IntelliSense: Provides intelligent suggestions for Tailwind classes
1. XML by RedHat:
   - Official XML language support and formatter
   - Important for editing Java XML files like pom.xml

## IntelliJ

You need to install the following plugins:
1. EditorConfig

## Neovim