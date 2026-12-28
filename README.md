# PrismCV

Check a resume on its own or compare it against a job description you paste, save improved resume versions to your PrismCV account, and privately track job applications and next steps directly from Google Antigravity.

> **Eligibility:** You must be **16 or older** to use PrismCV, even without an account.

## What's Included

- **Hosted MCP server (`prismcv`):** Connects over Streamable HTTP to `https://prismcv.com/api/mcp/assistant` using OAuth 2.1 + PKCE (Dynamic Client Registration).
- **Five focused tools:**
  - `check_resume` — Evaluate resume text on its own or against a pasted job description (works without a PrismCV account).
  - `save_resume` — Save a confirmed resume copy to your PrismCV Documents (requires sign-in and confirmation).
  - `track_application` — Privately record an application as `prepared` or `applied` by title and company (requires sign-in and confirmation; never contacts employers).
  - `list_applications` — View your tracked applications with timezone-aware dates (requires sign-in).
  - `update_application` — Update status, append a note, or set a dated next step on a confirmed application (requires sign-in and confirmation).
- **Skill (`/resume-for-a-job`):** Guides fact-preserving resume improvements, privacy notices, explicit write confirmations, and timezone-safe application tracking.

## Setup & Authentication

1. Install the plugin from the Antigravity Marketplace (or via `agy plugin install`).
2. **Resume checks** work without connecting a PrismCV account.
3. **Saving resumes and tracking applications** will prompt you to sign in to PrismCV via OAuth 2.1 and review three narrow permissions (`applications:read`, `applications:write`, `resumes:write`). This plugin cannot read your existing saved resumes, search external job boards, or submit applications on your behalf.

## Privacy & Support

- **Documentation:** https://prismcv.com/assistants
- **Privacy Policy:** https://prismcv.com/privacy
- **Terms of Service:** https://prismcv.com/terms
- **Support:** hello@endpaperlabs.com
