# Brand Email Builder

Turn a rough thought into email copy and HTML that follow your brand and fit your sending tool. The skill covers [seven illustrated editions](gallery.html) plus [additional email formats](brand-email-builder/references/campaigns.md). It works through your AI assistant without a build step.

**[Read the complete user guide](brand-email-builder/README.md)** for installation, an example conversation, a reusable brief, output options and sending checks.

## How the interview works

Start with a rough idea. The assistant reads your prompt and files, asks about missing campaign details and waits for your reply before drafting. It skips questions you have already answered. You can provide a complete brief or explicitly delegate decisions to get a first draft immediately.

## See the seven main designs

Open [the gallery](gallery.html) after extraction. Click a preview for its full HTML. The [design guide](brand-email-builder/references/editions.md) covers newsletters, product updates, release notes, campaigns, launches, festivals and New Year greetings. Images live next to each HTML file for offline viewing. Replace the sample content and links, host the final images, and configure the sending tool’s footer before use.

![Seven email designs](previews/collection.png)

## Get started

Unzip the kit. Copy the entire `brand-email-builder` folder to `~/.codex/skills/` for Codex or `~/.claude/skills/` for Claude Code. Start a new session in your campaign project. For project instructions instead, keep CLAUDE.md next to the skill folder and merge its short instruction into any existing project instructions.

Try this in Codex.

> Use $brand-email-builder. I have an idea for an email but no draft. Interview me, suggest two directions and help me choose.

Or give a detailed brief.

> Use $brand-email-builder with our design.md and attached release notes. Write a short update for existing customers. Keep the beta caveat. Deliver a Mailchimp full HTML template, subject, preview text and plain text. Use the attached export for merge tags.

In Claude Code, invoke `/brand-email-builder` with the same brief.

## Bring your brand

Attach brand.md or design.md, or keep either or both in the campaign folder. Existing files work as written. If you are starting from scratch, copy the [brand starter](examples/brand-starter.md) or [design starter](examples/design-starter.md) into your project, rename it and fill in what you know. A short description works too.

Share the target tool and where you will paste or import the HTML. An exported template with sample data helps match custom fields. Remove private customer data. The skill can provide copy alone, a complete HTML file, or a reusable block. Review missing links and system fields, then preview in the sending tool before sending.

## Earlier examples

- [Margin Notes newsletter](examples/newsletter.html) uses a serif masthead and numbered reading list.
- [Offcut Studio invitation](examples/invitation.html) highlights the workshop time and booking action.
- [Fieldform pickup receipt](examples/receipt.html) puts pickup instructions and the order total first.

All three are fictional layout previews with example.org links. Supply your own sender details, destinations and required footer fields for real campaigns.
