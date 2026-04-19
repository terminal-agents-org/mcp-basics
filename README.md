# MCP Basics

Last updated: April 2026

*Your agent can already read your files and run your commands. In this module, you give it a browser — and watch it bring back a screenshot to prove it was there.*

## Prerequisites

- Completed the [Getting Started](https://github.com/terminal-agents-org/getting-started) module (required), and the [Skills Intro](https://github.com/terminal-agents-org/skills-intro) and [Instruction Files](https://github.com/terminal-agents-org/instruction-files) modules (recommended).
- `claude` or `codex` on your PATH from module 1 setup. *(If `claude` or `codex` runs from any folder in any terminal, you have this.)*
- VSCode with the integrated terminal.
- Git installed. *(If not, you can also download this repo as a ZIP from GitHub.)*
- Node.js 18 or newer. If you don't have it, the next section installs it in one line. *(Node ships `npm`, which ships `npx` — the small command you'll use later to run Playwright.)*

## Install Node.js

*Last verified: April 2026.*

Node.js ships the `npx` command that the MCP server in this module runs on. Pick your OS, run the one-liner, then verify.

**Windows (winget):**

```
winget install -e --id OpenJS.NodeJS.LTS
```

Source: [Node.js download page](https://nodejs.org/en/download) and the [OpenJS.NodeJS.LTS winget package](https://winget.run/pkg/OpenJS/NodeJS.LTS).

**macOS (Homebrew):**

```
brew install node
```

Source: [Node.js download page](https://nodejs.org/en/download) (Homebrew is one of the listed package managers).

**Linux (NodeSource setup script, pinned to Node 24 LTS):**

```
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Source: [Node.js package manager docs](https://nodejs.org/en/download/package-manager) and [NodeSource Node.js distributions](https://github.com/nodesource/distributions). The current Node.js LTS as of April 2026 is the 24.x series ("Krypton"); we pin `setup_24.x` because NodeSource's `setup_lts.x` alias trails the official LTS by a release.

**Verify** (any OS — open a *fresh* terminal first so the new PATH is picked up):

```
node -v
```

You should see something like `v24.15.0` or higher. Anything `v18.x` or newer is fine for this module.

<details>
<summary>Go deeper: what Node actually is, and why this module needs it</summary>

Node.js is a runtime that lets your computer execute JavaScript outside a browser. You won't write any JavaScript in this module — you just need the runtime, because the MCP server you'll install (Playwright MCP) is distributed as an npm package and launched with `npx`. `npx` ships with `npm`, which ships with Node — installing Node gets you all three.

A few things worth knowing for later:

- **Switching versions later.** If you start juggling projects that pin different Node versions, install [nvm](https://github.com/nvm-sh/nvm) (macOS / Linux) or [nvm-windows](https://github.com/coreybutler/nvm-windows). It lets you have multiple Node versions side by side and switch per project. Overkill for this module.
- **Uninstalling.** `winget uninstall OpenJS.NodeJS.LTS` on Windows, `brew uninstall node` on macOS, `sudo apt-get remove nodejs` on Linux. Safe to do later if you decide you don't want it around.
- **Where to read more.** [nodejs.org/en/learn](https://nodejs.org/en/learn) is the official starting point if you ever want to understand Node beyond installing it; [nodejs.org/en/download](https://nodejs.org/en/download) is where downloads live.

Come back here when one of those things becomes relevant. For the exercise, the one-liner above is enough.

</details>

## Get the module

Clone this repo, step into it, and open it in VSCode:

```
git clone https://github.com/terminal-agents-org/mcp-basics.git
cd mcp-basics
code .
```

Or open it via **File > Open Folder** in VSCode if you prefer. Either way, open the integrated terminal (**Ctrl+`**) and launch your agent from the `mcp-basics` folder:

<details open>
<summary><strong>Claude Code</strong></summary>

```
claude
```

</details>

<details open>
<summary><strong>Codex</strong></summary>

```
codex
```

</details>

Every instruction below assumes your agent is launched from the `mcp-basics` folder.

## What is an MCP?

So far your agent has been working with whatever it can reach through your file system and shell. An **MCP** — Model Context Protocol server — is how you give it more. Plug one in and the agent gains a new set of tools it can call.

A few examples to make it concrete. **Playwright MCP** (what you'll install in a minute) gives the agent a real browser — it can navigate pages, click things, take screenshots. The **GitHub MCP** lets it read and write issues, open pull requests, search code across repos. There are MCPs for filesystems, databases, Slack, Linear, and many more.

The mental model: an MCP is a small server that advertises *tools*. Your agent connects to it on startup, sees the tool list, and from then on can call those tools the same way it calls its built-in ones. You install one MCP the same way you install any of them — which is the whole reason this module exists.

> **Heads-up: there's also a Playwright CLI now.** We're teaching the MCP
> path here for two reasons you should know about up front.
>
> First, **MCP is the transferable concept** — once you've wired up one
> MCP server, you've wired up any of them (GitHub MCP, filesystem MCP,
> the next one that ships next month). Same install shape every time.
>
> Second, **MCP and the CLI are different shapes, not better and worse**.
> MCP is the better fit when you want the agent to reason iteratively
> over a live browser session; the CLI is more token-efficient for
> command-shape agent workflows. Pick whichever fits your workflow
> later — but pick it knowing the trade-off, not by default.
>
> *In early 2026 the Playwright team at Microsoft shipped
> [`@playwright/cli`](https://www.npmjs.com/package/@playwright/cli)
> as a companion to Playwright MCP. Their docs at
> [playwright.dev/docs/getting-started-cli](https://playwright.dev/docs/getting-started-cli)
> walk through it; the page also explains the token-efficiency angle
> in their own words.*

<details>
<summary>Go deeper: config files, tool names, and where to find more MCPs</summary>

- **`.mcp.json` vs `config.toml`.** Same idea, different agents. Claude
  Code reads `.mcp.json` at the repo root (project-scoped) and uses the
  shape `{ "mcpServers": { "<name>": { "command": ..., "args": [...] } } }`.
  Codex reads `~/.codex/config.toml` (user-scoped by default) and uses
  TOML tables: `[mcp_servers.<name>]` with `command` and `args` keys.
  The names of the keys are nearly identical on purpose — once you've
  written one, the other reads obvious.
- **Tool namespacing.** When an MCP exposes tools to the agent, they
  show up with a prefix so they don't collide with built-ins or with
  other MCPs. Playwright MCP itself names its tools `browser_navigate`,
  `browser_take_screenshot`, `browser_snapshot`, and so on. The host
  agent then adds an outer namespace before showing them to you —
  Claude Code surfaces them as `mcp__playwright__browser_*`, Codex as
  `playwright__browser_*`. If you ever wonder where a tool came from,
  the prefix tells you.
- **Isolated browser profile.** Playwright MCP launches its own browser
  with its own profile in a cache directory — it does not touch your
  everyday Chrome / Firefox, your cookies, or your logged-in sessions.
  Safe to play with.
- **Where to find more MCPs.** The [Where next](#where-next-the-mcp-ecosystem)
  section at the end of this module lists the registries
  (`mcpservers.org`, `awesome-mcp-servers` on GitHub, the official
  registry at `modelcontextprotocol.io`). Skim them after the exercise —
  the ecosystem is the point.
- **Chrome DevTools MCP is a different thing.** If you search around
  you'll bump into [`chrome-devtools-mcp`](https://github.com/ChromeDevTools/chrome-devtools-mcp) —
  it attaches to a running Chrome via the DevTools protocol and is
  aimed at debugging live pages. Not what we're using here. Playwright
  MCP launches its own browser and is built for automation. Same
  neighborhood, different tool.

</details>

## Install Playwright MCP

You're going to register Playwright MCP by editing your agent's config file directly. Pick your agent below.

<details open>
<summary><strong>Claude Code</strong></summary>

Config file: **`.mcp.json`** at the repo root (the same folder you launched `claude` from). This is project-scoped — Claude Code only reads it when launched from this folder.

Copy the contents of one of the template files shipped in this repo into a new file named `.mcp.json` at the repo root — pick the one for your OS:

**macOS / Linux (and most setups) — copy `.mcp.json.template`:**

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

**Native Windows — copy `.mcp.json.windows.template`:** Claude Code's MCP loader can't spawn the `npx.cmd` shim directly, so wrap it with `cmd /c`:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@playwright/mcp@latest"]
    }
  }
}
```

Source: [Claude Code MCP docs](https://code.claude.com/docs/en/mcp) and [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) (verified April 2026).

</details>

<details open>
<summary><strong>Codex</strong></summary>

Config file: **`~/.codex/config.toml`** — that is, in your home folder, inside a hidden `.codex` directory. The folder may not exist yet.

Open the file (creating it if needed) — paste this in PowerShell on Windows:

```
mkdir $env:USERPROFILE\.codex -ErrorAction SilentlyContinue
code $env:USERPROFILE\.codex\config.toml
```

…or on macOS / Linux:

```
mkdir -p ~/.codex
code ~/.codex/config.toml
```

VSCode opens the file (or a fresh blank one — it'll create it on save). Append the snippet from `codex-config.toml.template` at the top level of the file:

```toml
[mcp_servers.playwright]
command = "npx"
args = ["-y", "@playwright/mcp@latest"]
```

If you already have other `[mcp_servers.*]` tables, add this one alongside them.

Source: [Codex MCP docs](https://developers.openai.com/codex/mcp) and [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) (verified April 2026).

</details>

**Restart your agent so it picks up the new config.** Quit the running session and relaunch from the same folder. Type `/exit` (Claude Code) or `exit` (Codex) and press Enter; or press **Ctrl+D twice** in either agent. Then run `claude` or `codex` again from the `mcp-basics` folder.

**Claude Code only — approve the project server when asked.** Because `.mcp.json` is project-scoped, Claude Code prompts for approval before using it the first time you launch from this folder. Approve the `playwright` server when the prompt appears. This is *not* an OAuth or token-paste flow — Playwright doesn't need either. (If you accidentally denied it, run `claude mcp reset-project-choices` from this folder and relaunch.)

### Verify

In the running agent, type:

```
/mcp
```

Both agents ship this command and it asks the agent's runtime — not the model — which MCP servers are loaded. You should see `playwright` listed as connected (Claude Code shows server status; Codex lists active MCP servers and their tools for this session). If `playwright` shows up, the MCP is wired up. If it doesn't, jump to Troubleshooting.

*Fallback if `/mcp` doesn't behave as expected:* ask the agent `List the Playwright tools you have available.` — you should see tool names containing `browser_` (e.g. `browser_navigate`, `browser_take_screenshot`). Claude Code surfaces them as `mcp__playwright__browser_*`; Codex as `playwright__browser_*`. This is model-mediated and less reliable than `/mcp`, which is why it's the fallback.

> **The forward path: `claude mcp add` / `codex mcp add`.**
> Both agents ship a one-shot CLI for registering MCP servers. For
> day-to-day use this is the shortcut you'll reach for next time.
>
> **Codex** writes to the same `~/.codex/config.toml` you edited above:
>
> ```
> codex mcp add playwright -- npx -y @playwright/mcp@latest
> ```
>
> **Claude Code** defaults to a *user*-scoped file (`~/.claude.json`),
> not the project-scoped `.mcp.json` we set up here. Pass
> `--scope project` (and `cmd /c npx ...` on native Windows) to write
> the project file:
>
> ```
> claude mcp add --transport stdio --scope project playwright -- npx -y @playwright/mcp@latest
> ```
>
> Claude Code's `mcp add` syntax is documented at the
> [Claude Code MCP docs](https://code.claude.com/docs/en/mcp);
> Codex's is at the [OpenAI Codex MCP page](https://developers.openai.com/codex/mcp).
> Both verified April 2026.
>
> *We do it manually above so you can see where the config lives and
> what the agent is actually reading.*

## Exercise — Take a screenshot

This is the proof-of-life moment. You will ask the agent to open the Alan Turing Wikipedia page, take a screenshot, and save it next to your other module files. When the file lands on disk and you open it, you have just watched a terminal agent drive a real browser through an MCP server.

In your running agent, type this prompt verbatim:

```
Use Playwright to open "https://en.wikipedia.org/wiki/Alan_Turing", take a screenshot, and save it as alan-turing.png in this folder.
```

The agent will call one or more Playwright tools (you may see a permission prompt the first time — approve it). After a moment it should report that the screenshot has been saved.

**Checkpoint.** A file named `alan-turing.png` now exists in the `mcp-basics` folder. The simplest way to open it: in VSCode's left-hand file explorer, find `alan-turing.png` in the file list and double-click it. VSCode opens it inline as an image.

*If you'd rather open it from a shell, you'll need a **separate terminal** — typing a shell command into the running agent session would send it as a prompt, not run it. In a fresh terminal in this folder: `start alan-turing.png` (Windows), `open alan-turing.png` (macOS), or `xdg-open alan-turing.png` (Linux).*

You should see the Alan Turing Wikipedia article rendered as an image — header, infobox, body text. That is the agent's view of the page.

*On Codex you may not see a browser window appear at all — Playwright MCP runs in **headless** mode (no visible window) inside Codex's sandboxed shell by default. The screenshot still lands on disk; that's what matters.*

## Troubleshooting

First-run failures are almost always one of these. Match the symptom, apply the fix, try the prompt again.

- **`'npx' is not recognized` (Windows) or `npx: command not found` (macOS / Linux).** Cause: Node isn't on your PATH. Fix: revisit the [Install Node.js](#install-nodejs) section above and confirm `node -v` prints a version.
- **First run hangs or feels stuck for a minute or two.** Cause: Playwright is downloading Chromium on first use — a few hundred megabytes, depending on Playwright version. Fix: wait it out. Subsequent runs start almost immediately.
- **No browser window opens.** Cause: Playwright MCP is running headless (no visible window). Expected on Codex by default; can also happen on Claude Code depending on your setup. Not a failure — the screenshot still saves to disk.
- **Permission prompt the first time the agent calls a Playwright tool.** Cause: the agent is asking before running an MCP tool. Fix: approve it. Whether you'll be re-prompted later depends on each agent's approval settings — most learners can approve once and continue. If you keep getting prompted mid-session, that's a settings choice, not a bug.
- **Agent says it can't find any Playwright tools.** Cause: the agent wasn't restarted after you edited the config file. Fix: `/exit` (Claude Code) or `exit` (Codex) — or **Ctrl+D twice** in either agent — then relaunch from the same folder.

> **When you get stuck.** Paste the exact error back to the agent and ask it to fix the issue — *but* open a fresh terminal and start a new agent session first, so the failed attempts don't pollute the next try. This is the same context-discipline idea from the [instruction-files](https://github.com/terminal-agents-org/instruction-files) module: a clean session reasons better than a long one full of dead ends.

## Try your own URL

The screenshot flow works on almost any public page. Pick a site you actually care about and rerun the same prompt — swap the URL and the output filename to fit.

A few good first targets, all automation-friendly:

- A Wikipedia article on a topic you care about — for example, `https://en.wikipedia.org/wiki/Ada_Lovelace`, saved as `ada-lovelace.png`.
- An MDN docs page — for example, `https://developer.mozilla.org/en-US/docs/Web/JavaScript`, saved as `mdn-js.png`.
- An open-source project's docs or README on its own docs site — Playwright's own docs at `https://playwright.dev` work well, saved as `playwright-docs.png`.

Same prompt shape as before:

```
Use Playwright to open <your URL>, take a screenshot, and save it as <your-filename>.png in this folder.
```

Open the file. Confirm the agent actually rendered the page you asked for — not a login wall, not an error page.

<details>
<summary>Go deeper: come back when a site refuses to load</summary>

Two failure modes you will eventually hit. You do not need to solve them now — just recognize them when they happen.

**The site needs you to log in.** Anything behind an account — your email, a private dashboard, a paid article — will show Playwright the login page, not the content. Playwright *can* drive a login (it is a real browser), but the agent does not have your credentials, and you should not paste them into a chat to give it any. The right fix lives outside this module.

**The site is actively blocking bots.** Some sites detect automated browsers and respond with a Cloudflare challenge, a CAPTCHA, or a blank page. You will see Playwright land on a "checking your browser" screen instead of the real content. This is common on large e-commerce, social, and news sites. Again, the fix is not in scope here — knowing the failure mode is what saves you the next twenty minutes of debugging.

If you suspect either, switch to a site you know is open (Wikipedia, MDN, official docs) to confirm your install is fine before chasing the block.

</details>

## Optional: scrape and summarize

Same MCP, different verb. Instead of taking a picture of the page, ask the agent to read text out of it and write the result to a file.

Run this prompt in your agent:

```
Use Playwright to open https://en.wikipedia.org/wiki/Alan_Turing, extract the article headline and the first paragraph of the lead, and write them to summary.md in this folder.
```

Open `summary.md` when the agent finishes. You should see the page title and the opening paragraph as plain markdown.

A reference output ships in this repo as `summary.solution.md` — open it to compare. *Yours will differ slightly; Wikipedia edits the lead paragraph, and different agents phrase the extraction differently.* That is fine. The point is the file exists and contains real text from the page.

What you took from this: the same MCP that screenshots a page can also read text out of it. One install, two different jobs — that is the range you get from a single MCP server.

## Where next: the MCP ecosystem

You just installed one MCP. The shape repeats. Most other MCPs you will meet — for GitHub, for a database, for a design tool, for whatever — install the same way: drop a config block into `.mcp.json` or `~/.codex/config.toml`, restart the agent, verify the tools show up. Some need extra wiring for auth, environment variables, or a different transport, but the install pattern stays recognizable.

Three places to discover what is out there:

- **mcpservers.org** — community-curated directory, organized by category (search, dev tools, databases, cloud, and more). Good for browsing by what you want to do. (verified April 2026, https://mcpservers.org)
- **awesome-mcp-servers on GitHub** — the most-starred community list, maintained by punkpeye. Good when you want a flat scrollable list with short descriptions. (verified April 2026, https://github.com/punkpeye/awesome-mcp-servers)
- **The official MCP registry** — the canonical metadata index, backed by Anthropic, GitHub, Microsoft, and PulseMCP. Browse servers at https://registry.modelcontextprotocol.io, or read about how it works at https://modelcontextprotocol.io/registry. Currently in preview as of April 2026. (verified April 2026)

*More modules in this org go deeper into specific MCPs and how to compose several of them in one project.*
