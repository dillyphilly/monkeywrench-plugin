# Monkey Wrench for Claude

Run your body shop's [Monkey Wrench](https://monkeywrench.repair) board by talking to Claude: a morning rundown of what
is late or stuck, walk-around updates, customer messages and tickets. For a shop's admins.

## Set it up on the web or desktop

1. In Claude, open **Customize > Plugins**.
2. Choose **Add > Add marketplace** and enter `dillyphilly/monkeywrench-plugin`.
3. Install **monkeywrench**.
4. On the plugin's **Connectors** tab, connect **monkeywrench**. Sign in with the email you use for Monkey Wrench, pick
   your shop and press **Allow**.
5. In a new chat, type `/monkeywrench`.

## Set it up in Claude Code

```
/plugin marketplace add dillyphilly/monkeywrench-plugin
/plugin install monkeywrench@monkeywrench
```

Then run `/mcp` to sign in, and `/monkeywrench`.

## What it can do

It acts as you, so it can only do what your sign-in can do on your shop's site. It asks before anything that emails
someone. Closing or renaming the shop, removing people, deleting cars and uploading photos stay on the website.

What you ask it about, which can include customers' details, goes to Anthropic to be answered. See the
[privacy policy](https://monkeywrench.repair/privacy/).
