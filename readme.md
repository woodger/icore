# icore

[![npm version](https://img.shields.io/npm/v/icore.svg)](https://www.npmjs.com/package/icore)
[![node](https://img.shields.io/node/v/icore.svg)](https://www.npmjs.com/package/icore)
[![types](https://img.shields.io/npm/types/icore.svg)](https://www.npmjs.com/package/icore)
[![license](https://img.shields.io/npm/l/icore.svg)](LICENSE)

`icore` is a TypeScript library for building command-line interfaces in [Node.js®](https://nodejs.org/) applications. It helps an application define commands, parse arguments, run the selected command, and write text, table, JSON, or CSV output.

The library provides the shared command-line mechanics. The application provides its API calls, configuration, business rules, help text, and interactive terminal behavior.

## Installation

To use `icore` in your project, run:

```sh
npm install icore
```

## Quick Start

Create commands, collect them in a [command registry](https://woodger.org/icore/reference/command-resolution#собрать-объект-из-готовых-определений), and pass the registry to `createTerminalApp()`:

```ts
import { createCommand, createTerminalApp } from 'icore';

const command = createCommand();

const commands = command.registry([
  command.define({
    path: ['hello'],
    options: {
      name: {
        type: 'string',
        default: 'world'
      },
      uppercase: {
        type: 'boolean'
      }
    },
    handle({ options }) {
      const greeting = `Hello, ${options.name}!`;

      return `${options.uppercase ? greeting.toUpperCase() : greeting}\n`;
    }
  })
] as const);

const app = createTerminalApp({ commands });

async function main(args: readonly string[]): Promise<void> {
  process.exitCode = await app.run(args, undefined, {
    strict: true
  });
}

void main(process.argv.slice(2));
```

After building the application:

```console
$ node dist/cli.js hello
Hello, world!

$ node dist/cli.js hello --name Alice --uppercase
HELLO, ALICE!
```

The `options` object describes arguments accepted after `hello`. The `handle` function receives their parsed values.

`app.run(...)` validates the arguments, runs the selected command, formats its result, and writes it to the terminal. With `strict: true`, the command name and any subcommands must come before options: `users get --id 42`.

## Choose An API

| What the application needs | Start with | Example |
| --- | --- | --- |
| Run a command immediately | `app.run(...)` | [Quick Start](#quick-start) |
| Handle global flags or create and close resources | `app.prepare(...)` and `app.commands.run(...)` | [Set Up Command Execution And Cleanup](https://woodger.org/icore/examples/terminal-app) |
| Define commands and their options | `createCommand()`, `createCommand.withTypes()`, or `createCommands()` | [Define Command Options](https://woodger.org/icore/reference/option-schemas) |
| Prepare a command before creating application services | `commands.prepare()` and `commands.run()` | [Prepare And Run Commands Yourself](https://woodger.org/icore/examples/custom-command-flow) |
| Format JSON, table, and CSV with shared fields or separate data | `createPresentation()` for shared fields; `renderJson()`, `renderTextTable()`, or `renderCsv()` for separate data | [Format And Write Output](https://woodger.org/icore/examples/presentation-output) |
| Write directly to standard output or standard error | `createOutput()` | [Write Output](https://woodger.org/icore/reference/output-writers) |
| Parse arguments or resolve a command directly | `parseArgv()`, `resolveCommand()`, and related exports | [Direct APIs](https://woodger.org/icore/reference) |

`app.run(args, context)` passes the application's context to the selected handler. When commands in a registry require different context types, TypeScript checks `context` against their union independently of `args`. For example, if `users` requires `userId` and `projects` requires `projectId`, `app.run(['users'], { projectId: 'p42' })` can compile. To check the pairing, first get the selected command with `const prepared = await app.prepare(args)`. Inside `if (isPreparedCommandName(prepared, 'users'))`, `app.runPrepared(prepared, context)` requires the `users` context.

## Errors

`IcoreError` describes invalid command lines and invalid command definitions. Use `isIcoreError(...)` to inspect one and `isUsageError(...)` to identify errors caused by user input. For application-specific input rules, throw `CliUsageError`. The current error types and codes are defined in [the error source files](https://github.com/woodger/icore/tree/main/src/errors).

## Examples

[All examples](https://woodger.org/icore/examples) are grouped by task.

Release history is in [CHANGELOG.md](CHANGELOG.md). Design decisions are in [docs/roadmap.md](docs/roadmap.md).

See the [development policies](https://woodger.org/development) for contributor guidelines.

Licensed under the [MIT License](LICENSE).
