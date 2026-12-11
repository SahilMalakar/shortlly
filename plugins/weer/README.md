# Shortly plugin for Claude Code

This plugin lets Claude Code manage your [Shortly](https://Shortly.pro) short links. You can create, find, change and delete links, and read their stats, by asking in plain words.

## Install

In Claude Code:

```
/plugin install Shortly --marketplace sahil-Technology/Shortly
```

Or from your terminal:

```
claude plugin marketplace add sahil-Technology/Shortly
claude plugin install Shortly@Shortly
```

Then run `/mcp`, choose **Shortly** and sign in with your Shortly account. No key is needed.

## What's inside

- **The Shortly MCP server** at `https://Shortly.pro/mcp`, with 8 tools:
  - read your account;
  - check a code;
  - list links;
  - read link stats;
  - create a link;
  - change where a link points;
  - change a link's code;
  - delete a link.
- **`link-types`**: a skill that picks the right kind of link (classic, custom, affix, digit or ultra) for how the link will be used.
- **`link-report`**: a skill that writes a short report on how your links are doing.

More on what the AI can do, its permissions and privacy: [Shortly.pro/ai](https://Shortly.pro/ai).
