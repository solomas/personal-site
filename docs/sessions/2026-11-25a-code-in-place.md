# 2026-11-25a: Code in Place X in the Training block

Tomás finished Stanford's Code in Place X and wanted his final project on the site, more visible than a certificate alone but not as a card under Projects. He chose to link it from the Training block on /about/.

## Changed

- `public/certificates/code-in-place-x-2026.pdf`, copied from the certificate in Drive (Leren/Code in Place X).
- `src/data/training.ts` has an optional `project` field (title, url, description) and Code in Place X as the newest entry.
- `src/pages/about.astro` renders "Final project: Professor Hmmmm, a small text adventure in Python set in the Department of Very Uncertain Science." after the certificate link, with the title linking to the playable project on the Code in Place site.

Built in fb54dac on branch `code-in-place`. Prose check clean. `npm run build` passed in a clean clone in Claude's workspace (the Mac's node_modules hold macOS binaries, so the build cannot run in the Cowork shell).

## Open

- Push the branch for a Cloudflare preview. The Cowork shell has no SSH key for the `git@github.com` remote, and Claude could not attach the repo to its own workspace this session, so Tomás pushes from his Mac.
- Tomás approves the preview, then Claude merges into `main`.
- The project lives on Stanford's platform. A copy of `confused_chatbot.py` in a repo of his own would guard against the share link going dead.
