# Monkey Wrench for Claude

Run your body shop's [Monkey Wrench](https://monkeywrench.repair) board by talking to Claude: a morning rundown of what is late or stuck, walk-around updates, customer messages and tickets. This is for a shop's **admins**.

## Before you start

- Your shop is set up on Monkey Wrench, and you're one of its admins. No shop yet? [Ask for one](https://monkeywrench.repair).
- You have a Claude account.
- You can read the email you sign in to Monkey Wrench with.

## Set it up on the web or desktop

Use [claude.ai](https://claude.ai) or the Claude desktop app, signed in to the account you want to use it from.

### 1. Add the marketplace

1. Open [**Customize > Plugins**](https://claude.ai/customize/plugins).
2. Choose **Add > Add marketplace**.
3. Enter `dillyphilly/monkeywrench-plugin` and confirm.

### 2. Install the plugin

1. Find **monkeywrench** in that marketplace.
2. Select it and choose **Add**.

### 3. Connect it to Monkey Wrench

Installing doesn't sign you in. Do this once:

1. Open the **monkeywrench** plugin under **Customize > Plugins** and go to its **Connectors** tab.
2. If the connector says **Not added**, add it. Then choose **Connect**.
3. On the Monkey Wrench page that opens, enter the email you sign in to Monkey Wrench with and press **Continue**.
4. Enter the 6-digit code we email you.
5. Check the shop (pick one if you run several) and press **Allow**.
6. Back in Claude, the connector should say **Connected**.

If your Claude account is on a Team or Enterprise plan and you can't add the connector, ask an owner of that account to
add `https://monkeywrench.repair/mcp` under their organization's connectors, then connect it yourself.

### 4. Check the skill

Open the plugin's **Skills** tab. You should see **monkeywrench**.

### 5. Try it

Start a new chat, type `/`, and pick **monkeywrench**. With nothing else typed, you get a morning rundown.

## Use it on your phone

The Claude phone app can't add marketplaces or plugins, so set it up once with the steps above. No computer handy? Open
[claude.ai/customize/plugins](https://claude.ai/customize/plugins) in your phone's browser and follow the same steps.
If you don't see the menus there, use a computer.

Then, in the app:

1. Install or update the Claude app, and sign in to the **same Claude account**.
2. Close the app and open it again, so it picks up the new plugin.
3. Start a new chat, type `/`, and pick **monkeywrench**. Try a walk-around update, such as “the blue Civic is in paint”. Your keyboard’s microphone works for dictating.
4. The first time, Claude may ask to use a Monkey Wrench tool. Allow it to continue.

## Set it up in Claude Code

A plugin added on the web also shows up in Claude Code when you sign in with the same account. To add it from the
command line instead:

```
/plugin marketplace add dillyphilly/monkeywrench-plugin
/plugin install monkeywrench@monkeywrench
```

Run `/reload-plugins`, then `/mcp` to sign in to the connector, then `/monkeywrench`.

## Get the newest version

1. On the web or desktop, go to **Customize > Skills** and open the **monkeywrench** skill.
2. Press the **…** button and choose **Check for updates**.
3. Start a new chat, so it uses the new version.

## If something isn't right

| What you see | What to do |
| --- | --- |
| “There’s no `/monkeywrench` command” | You have the connector without the plugin. Do steps 1 and 2, then start a new chat. |
| The tools are missing, or it asks you to sign in | Do step 3 again. |
| “isn’t an admin of any shop” | Sign in with the email that is an admin, or ask an admin of your shop to make you one under Team. |
| `/monkeywrench` is listed twice | You also saved it as your own skill. Delete that one under **Customize > Skills**. |
| You want the newest version | Follow [Get the newest version](#get-the-newest-version). |

A connection lasts while you use it, and lapses after 60 days unused. To disconnect, use the plugin's **Connectors**
tab. To remove the plugin, choose **Remove** from its menu.

## What it can do, and what it sees

It acts as you, so it can only do what your sign-in can do on your shop's site. It asks before anything that emails someone. Closing or renaming the shop, removing people, changing roles, deleting cars and uploading photos stay on the website.

What you ask it about, which can include customers' names, contact details and repairs, goes to Anthropic to be answered.

See the [privacy policy](https://monkeywrench.repair/privacy/).
