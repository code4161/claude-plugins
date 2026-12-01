# memgit cloud for Claude Code

This plugin connects Claude Code to your memgit cloud memory through the hosted memgit connector at https://api.memgit.dev/mcp. Claude can search, save and verify the same versioned memories that your other machines and teammates sync. Nothing is installed or run on your computer.

## What you need

A memgit cloud account with an active trial or memgit Pro, and a store that already syncs to it. If you have not set up cloud sync yet, follow https://memgit.dev/docs/connector first.

## Connect

1. Install the plugin:

        /plugin install memgit-cloud --marketplace code4161/claude-plugins

2. In Claude Code, run /mcp and choose memgit.
3. Your browser opens app.memgit.dev. Sign in, pick the one store this connection may use, and approve.

You can see and remove connected apps at https://app.memgit.dev/connections. Removing one stops its access at once.

## Tools

The connector serves memgit's own tools: search and read memories, list them, read the change history, resume a session, save, verify and forget. Read tools are marked read-only, and forget is marked destructive.

## Data

While Claude is using the connection, the memgit server opens the store you approved in memory to answer it, so during that time it can read that store. A temporary working copy is deleted after 15 minutes without use. Your other stores, your passphrase and your account key are never sent. The full design is in the privacy policy at https://memgit.dev/privacy.

## Local memgit

To keep memory on your own machine with no account, install memgit itself instead: https://memgit.dev/docs.

## Support

https://github.com/code4161/memgit/issues
