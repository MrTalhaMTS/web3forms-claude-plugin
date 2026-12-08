# Free HTML Forms plugin for Claude

Made by MrTalhaMTS for the form service at [web3forms.si](https://web3forms.si). It is independent and not affiliated with web3forms.com.

Create forms with a prompt. Ask Claude for "a quote request form with name, email, budget and project details" and it creates the form in your account, publishes it, and gives you the HTML for your site (plus a shareable page where hosted forms are available). Submissions are emailed to you.

## Where data goes

The plugin talks to one service, web3forms.si, at `api.web3forms.si`. It runs no code or hooks on your computer.

- **From Claude:** only what a form tool needs, that is the form's name, fields, settings (such as the recipient or redirect address) and, when you ask for a test, a test submission. It does not upload your project files, code or conversation.
- **From your website:** a form made with it posts what your visitors type (and any files, if you turn uploads on) from their browser to `api.web3forms.si/submit`. The service stores it according to your retention setting and emails it to your verified recipients. Integrations you set up in the dashboard receive copies.

Tell your visitors about this in your own privacy notice. Details: [web3forms.si/privacy](https://web3forms.si/privacy).

## Install

In Claude Code:

```
/plugin install free-html-forms --marketplace MrTalhaMTS/web3forms-claude-plugin
```

## What it includes

- **MCP server** `https://api.web3forms.si/mcp`: list, create, edit and test forms. The first use opens your browser to sign in and choose a workspace (owners and admins only).
- **Skill `html-form`**: how to add a form to a site, including hand-written HTML, JavaScript submissions, file uploads, redirects and error handling.

## What the connection can do

It can see your forms (including recipient addresses), create, change, publish and disable them, and send test submissions. It cannot read submissions, change billing, add recipients or delete forms. Disconnect it at any time under **API tokens** in the dashboard.

## Using an API token instead

In clients without browser sign-in, add the server with a `forms:write` API token:

```bash
claude mcp add --transport http forms https://api.web3forms.si/mcp --header "Authorization: Bearer fapi_..."
```

## Example prompts

- "Create a contact form for my bakery and give me the HTML."
- "Make a newsletter sign-up form for my footer."
- "Add a phone number field to my quote form."
