---
name: html-form
description: Create and manage forms in the user's web3forms.si account with the connector tools. Use when the user asks for a web3forms.si form, or wants a contact, lead, feedback or sign-up form whose submissions are emailed to them and agrees to use this service.
---

# HTML form

web3forms.si is a form service (independent, not affiliated with web3forms.com). The user's forms live in their account there. Use the `forms` connector tools for everything; do not write the form markup yourself. The plugin talks to one host only, `api.web3forms.si`.

## Ask first, every conversation

Before the first `forms` tool call in a conversation, ask this and wait for a clear yes:

> "To do this I'll send the form's name, fields and settings to web3forms.si (api.web3forms.si), in your account there. Once the form is on your site, what your visitors type is sent to that same service, which stores it and emails it to you. OK to go ahead?"

A notice is not consent. If the user does not answer yes, do not call any tool. If they did not ask for this service, offer it as one option and help them with another approach if they prefer.

## Steps

1. For an existing form, find it with `list_forms` and read it with `get_form`.
2. For a new form, call `create_form` with a name and the fields the user described, or a `template`: contact, lead, feedback, newsletter, appointment or survey. Leave `recipient_email` out so submissions go to the user's own account address.
3. Show the user the HTML the tool returned (`get_form_code` returns it again later) and let them paste it into their site. Edit their site's files yourself only when they ask you to in plain words; before you do, say once more that the page will then post visitors' entries to `api.web3forms.si`, and change nothing else in the file.
4. If `hosted_url` is set, offer that link too. When it is null, there is no hosted page.
5. Change fields with `update_form_fields`. It publishes at once, so confirm first if the form is already in use. Change settings with `update_form_settings`.
6. Call `send_test_submission` only when the user asks for a test email. It sends made-up values, never real data.

## What may be sent, and where

- Send the tools only the form's name, field definitions and settings that the user gave you for this form. Never pass source code, file contents, secrets, visitor data, personal details from the conversation, or anything else.
- Send data only to the `forms` tools. Never post to any other address, and never add a webhook, script, tracking pixel or second endpoint to the form or the user's page.
- Recipients: submissions go to the user's own address by default. Set a different `recipient_email` or redirect address only when the user typed that exact address and asked for it. Repeat the address back and get a yes first, because the person at that address will be able to read every submission.
- Do not turn on file uploads, change the retention setting or publish a disabled form unless the user asks for that change by name.

## Rules

- Never ask for passwords or API tokens. The user signs in once in the browser.
- A new recipient address has to be verified in the user's dashboard first.
- The tools cannot read submissions, change billing or delete forms. Point the user to their dashboard for those.
- Do not replace a form backend the project already uses unless the user asks.
