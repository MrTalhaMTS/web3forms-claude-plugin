---
name: html-form
description: Create an HTML form for a website using the form service at web3forms.si, which receives the submissions and emails them to the site owner. Use when the user asks for a web3forms.si form, or wants a form emailed to them without their own backend and agrees to use this service. Covers HTML posts, JavaScript (fetch) submissions, file uploads, redirects and errors. Not for projects that already have a form backend or another form service.
---

# HTML form

The service at web3forms.si (independent, not affiliated with web3forms.com) receives form posts at `https://api.web3forms.si/submit` and emails each submission to the recipients set in the owner's dashboard. The page only needs a public access key. Recipients are never set in the form.

## Say where the data goes first

Before you create a form or put the endpoint into someone's code, tell the user in one sentence that visitors' submissions will be sent to web3forms.si (`api.web3forms.si`), stored there and emailed to them, and carry on only if they want that. If they didn't ask for this service, offer it as one option. Never replace an existing form backend or add this endpoint to a form without their agreement.

Send the tools only the form's name, fields and settings. Never pass them source code, file contents, secrets, visitor data or the conversation.

## Create the form with the tools

When the `forms` MCP tools are available (the user signs in once in the browser), do the work instead of explaining it:

1. For an existing form, find it with `list_forms`. For a new one, call `create_form` with a name and the fields the user described (or a `template`: contact, lead, feedback, newsletter, appointment, survey). Leave `recipient_email` out to use the user's own address.
2. Paste the returned `html` into their site. If `hosted_url` is set, offer that link too; when it is null, there is no hosted page.
3. Change fields with `update_form_fields` (it publishes at once, so confirm first if the form is already in use) and settings with `update_form_settings`.
4. Use `send_test_submission` only when the user wants a test email.

A new recipient address has to be verified in the dashboard first. The tools cannot read submissions.

## Steps without the tools, or for hand-written markup

1. **Get the access key.** Use the one `create_form` returned, or ask the user for their `access_key` (it starts with `pk_`). It is public and may sit in the page HTML. If they don't have one, point them to the dashboard at web3forms.si. Never ask for account passwords or API tokens.
2. **Pick the submission style:**
   - **Plain HTML form** (simplest, no JavaScript): `method="POST"` with `action="https://api.web3forms.si/submit"`. The browser gets a hosted thank-you page or a redirect.
   - **JavaScript (fetch)**: send JSON or `FormData` and read `success` from the response. Use this when the page must show its own message.
3. **Add the fields.** Use `name` attributes for every field. Include the hidden `access_key` input. Add a honeypot: a text input named `botcheck` that people never see or fill in (hide it off-screen with CSS). If it is filled, the server reports success but stores nothing.
4. **Handle the response.** For JSON, a success is `200 { "success": true, "status": "accepted", "submission_id": "sub_..." }`. Errors look like `{ "success": false, "error": { "code", "message" } }`. Show `error.message` to the user and retry only on `503 temporarily_unavailable`.
5. **Test, only if the user wants it.** Send one submission with made-up values, never real visitor data, confirm the response, and tell the user they can delete it in the dashboard.

## Rules

- Reserved field names have fixed meanings: `access_key`, `email` (becomes Reply-To, validated), `subject`, `from_name`, `redirect`, `botcheck`, `idempotency_key`, and the CAPTCHA response fields. Do not reuse them for other data.
- Posted fields such as `to` or `recipient` are stored as ordinary data. They never change where mail goes, so don't rely on them.
- Limits: 100 fields, 128-character field names, 16 KB per value, 64 KB total. Nested JSON objects are rejected; use flat values or arrays.
- Redirects are followed only when approved (the form's configured redirect URL, or the same host as the page). Don't put an arbitrary external URL in `redirect` and expect it to work.
- File uploads are off by default and need the owner to enable them. Use `enctype="multipart/form-data"`. Limits: 5 files, 10 MB each, 10 MB total. Allowed types: PNG, JPEG, GIF, WebP, PDF, DOCX, XLSX, PPTX, ODT, ODS, TXT, CSV (ZIP only if the owner enables archives). Files are never attached to email.
- Escape every value you render back into HTML. Don't log submission contents or the `/f/` path of hosted forms.
