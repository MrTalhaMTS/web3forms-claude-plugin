---
name: html-form
description: Create and manage forms in the user's web3forms.si account with the connector tools. Use when the user asks for a web3forms.si form, or wants a contact, lead, feedback or sign-up form whose submissions are emailed to them and agrees to use this service.
---

# HTML form

web3forms.si is a form service (independent, not affiliated with web3forms.com). The user's forms live in their account there. Use the `forms` connector tools for everything; do not write the form markup yourself.

## Before you start

Tell the user in one sentence that a form made here belongs to their web3forms.si account, and that what their visitors submit goes to that service, which stores it and emails it to them. Carry on only if they want that. If they did not ask for this service, offer it as one option.

## Steps

1. For an existing form, find it with `list_forms` and read it with `get_form`.
2. For a new form, call `create_form` with a name and the fields the user described, or a `template`: contact, lead, feedback, newsletter, appointment or survey. Leave `recipient_email` out to use the user's own address.
3. Show the user the HTML the tool returned (`get_form_code` returns it again later). Put it in their site's files only when they ask you to, and change nothing else there.
4. If `hosted_url` is set, offer that link too. When it is null, there is no hosted page.
5. Change fields with `update_form_fields`. It publishes at once, so confirm first if the form is already in use. Change settings with `update_form_settings`.
6. Call `send_test_submission` only when the user asks for a test email. It sends made-up values.

## Rules

- Give the tools only the form's name, fields and settings. Never pass them source code, file contents, secrets, visitor data or anything else from the conversation.
- Never ask for passwords or API tokens. The user signs in once in the browser.
- A new recipient address has to be verified in the user's dashboard first.
- The tools cannot read submissions, change billing or delete forms. Point the user to their dashboard for those.
- Do not replace a form backend the project already uses unless the user asks.
