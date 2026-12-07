# Web3Forms.si plugin for Claude

For the service at [web3forms.si](https://web3forms.si). It is independent and not affiliated with web3forms.com.

Create forms with a prompt. Ask Claude for "a quote request form with name, email, budget and project details" and it creates the form in your [Web3Forms.si](https://web3forms.si) account, publishes it, and gives you the HTML for your site (plus a shareable page where hosted forms are available). Submissions are emailed to you.

## Install

In Claude Code:

```
/plugin install web3forms-si --marketplace MrTalhaMTS/web3forms-claude-plugin
```

## What it includes

- **MCP server** `https://api.web3forms.si/mcp`: list, create, edit and test forms. The first use opens your browser to sign in and choose a workspace (owners and admins only).
- **Skill `web3forms-form`**: how to add a form to a site, including hand-written HTML, JavaScript submissions, file uploads, redirects and error handling.

## What the connection can do

It can see your forms (including recipient addresses), create, change, publish and disable them, and send test submissions. It cannot read submissions, change billing, add recipients or delete forms. Disconnect it at any time under **API tokens** in the dashboard.

## Using an API token instead

In clients without browser sign-in, add the server with a `forms:write` API token:

```bash
claude mcp add --transport http web3forms https://api.web3forms.si/mcp --header "Authorization: Bearer fapi_..."
```

## Example prompts

- "Create a contact form for my bakery and give me the HTML."
- "Make a newsletter sign-up form for my footer."
- "Add a phone number field to my quote form."
