# Shared Docs Security Rules

This repository is intentionally public-facing. Everything committed here must be safe to share externally. Follow these rules before adding or updating any document:

## 1. No Sensitive Information
- **Never commit secrets**: passwords, tokens, API keys, SSH keys, recovery phrases, access links, or private certificates.
- **No personal data**: phone numbers, personal email addresses, ID numbers, home addresses, financial data, medical information, or anything that can identify a private individual without explicit approval.
- **No confidential business data**: internal strategy decks, unreleased product specs, private financial metrics, customer lists, legal documents, or anything under NDA.

## 2. Only Share-Ready Content
- Treat every file as if it will be indexed by search engines.
- If a document references internal systems, redact hostnames, IPs, or architecture details that are not already public.
- Summaries of internal work are fine **only** after sensitive details are removed.

## 3. Sanitization Checklist (run before every commit)
1. Re-read the document and highlight anything that could be sensitive.
2. Replace or remove internal names, links, or identifiers unless they are already public.
3. Confirm screenshots or attachments have been scrubbed (no hidden metadata, no tokens in the UI).
4. Check git diff carefully before committing.

## 4. Review Process
- Prefer a second pair of eyes: request a review before merging when possible.
- If unsure whether something is safe, stop and ask CK before pushing.

## 5. Incident Handling
- If sensitive data is accidentally committed:
  1. Remove it immediately (git revert or filter if necessary).
  2. Rotate any exposed credentials.
  3. Inform CK about the leak and mitigation steps.

## 6. Automation & AI Usage
- When using AI tools to generate content for this repo, only provide sanitized prompts.
- Do not paste raw logs or transcripts unless they have been manually scrubbed first.

By pushing to this repository you acknowledge that you have followed the rules above. Treat it like a public website: when in doubt, leave it out.
