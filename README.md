# Abgin for Claude

Claude builds better pages with [Abgin](https://abgin.dev) when it can look things up. With this plugin it finds the right
component, reads its real code, helps you choose a look, and checks the finished page for classes that don't exist and labels
that are missing.

## Add it

In Claude Code:

```
/plugin marketplace add abginlabs/abgin-plugin
/plugin install abgin@abgin
```

It needs [Node.js](https://nodejs.org) 22.12 or newer on your computer. Download the server once in a terminal, so that Claude
doesn't have to wait for it:

```
npx -y @abgin/mcp@0.10.0 --version
```

If the server doesn't start, a download may have been cut off. Delete the folder `_npx` in npm's cache (`npm config get cache` says
where the cache is), run the line above again, and connect the server in `/mcp`.

## Ask for a page

Say what the page is for. You don't have to know any class.

- "Build the page of one order with Abgin. People check where their order is, change the address, or cancel it."
- "Which Abgin style and theme suit a sleep app? Show me the settings page in it."
- "Check index.html for mistakes with Abgin and repair them."

You can also call the skill by its name: `/abgin:pages`.

## What is in it

| Part               | What it does                                                                          |
| ------------------ | ------------------------------------------------------------------------------------- |
| The skill `pages`  | Tells Claude when to use Abgin, and in which order to look, build and check           |
| The server `abgin` | Five tools: `abgin_start`, `abgin_find`, `abgin_read`, `abgin_look` and `abgin_check` |

The server is the npm package [`@abgin/mcp`](https://www.npmjs.com/package/@abgin/mcp), and its code is in the
[Abgin repository](https://github.com/abginlabs/abgin/tree/main/packages/mcp).

## What it runs, reads and sends

- **Runs:** `npx` downloads `@abgin/mcp` from npm, in exactly the version that this plugin names, and starts it with Node.js.
- **Reads:** in your project, the files that say what it is made of (such as `package.json` and `composer.json`), its stylesheets,
  and the pages that Claude asks it to check. It also reads the installed Abgin package, which can be in a folder above the
  project.
- **Changes:** nothing. Claude writes your files, the server never does.
- **Sends:** nothing by itself. Its answers go to Claude and become part of your conversation. What it knows about Abgin is inside
  the package.

More in the [privacy note](PRIVACY.md).

## Help

Something is wrong, or a component is missing? [Open an issue](https://github.com/abginlabs/abgin/issues).

[MIT license](LICENSE)
