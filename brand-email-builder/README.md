# Brand Email Builder

Create email copy and responsive HTML from a campaign idea, a brand guide, release notes or an existing draft. The skill runs inside your AI assistant. It does not send or schedule email.

## Start here

1. Unzip the package. Find the folder named `brand-email-builder` containing `SKILL.md`.
2. Copy that whole folder into your assistant’s skills directory. Keep `assets`, `references` and `agents` together.
3. Start a new session in your campaign project and use the prompt below.

| Assistant | Installed file | Invoke with |
| --- | --- | --- |
| Codex | `~/.codex/skills/brand-email-builder/SKILL.md` | `$brand-email-builder` |
| Claude Code | `~/.claude/skills/brand-email-builder/SKILL.md` | `/brand-email-builder` |

> Use $brand-email-builder. I’m planning a launch email. Ask me what you need before drafting it.

If the skill is already installed, you can skip setup. If it does not appear, check for an extra nested folder between the skill name and `SKILL.md`.

## What the skill asks before writing

The assistant reads your prompt and attachments first. If important details are missing, it asks a short set of questions and waits for your reply before drafting copy or building HTML. A complete brief lets it start immediately. You can also ask it to suggest a direction or make reasonable assumptions.

| Topic | What you might be asked |
| --- | --- |
| Idea | What are you announcing? Is it available now, open for preorder or coming soon? |
| Audience | Who will read this, and what do they already know? |
| Goal | What should readers do next? Where should the button take them? A greeting can have no button. |
| Content | What facts, dates, offers, limitations, links or approved wording must stay? |
| Brand | Can you share a brand guide, logo, screenshots, tone preferences or an email you like? |
| Delivery | Which sending tool and editor will you use? Do you need copy only, a full HTML document or a block for an existing template? |

Answer in your own words. A brand guide can describe how you sound while leaving the launch details open. If you answer only the platform question, the skill will still ask for the missing campaign details. For copy alone, it skips editor questions.

### Example conversation

**You** — “Create a launch email using the attached design.md.”

**Assistant** — “What’s launching, who is it for and when can they use it? What should the main button do, and where should it link? Which email editor will you use?”

**You** — “Our shared review tool is now available to existing Pro customers. They can compare two versions and approve the final one. Use the review link in the release notes. Keep it concise. Give me portable HTML and plain text.”

The assistant can now draft the announcement using the supplied design and source material. If the link is absent, it flags the missing destination instead of inventing one.

## Bring your brand

Attach either file, both files or a short description. You can also put the files in the campaign project. No special schema is required.

- **brand.md** can cover audience, voice, naming, approved claims, examples and signoff.
- **design.md** can cover colors, typography, logo placement, imagery, spacing and buttons.

Share approved assets or public image URLs when available. For a conversion, include the existing HTML and identify any copy that must remain unchanged. Remove customer data and credentials from example exports.

## Explore the templates

Open these HTML examples in a browser after extraction. Keep the PNG files alongside them. The examples use fictional brands and sample links.

| Format | Design approach |
| --- | --- |
| [Newsletter](assets/editions/newsletter.html) | Editorial lead and curated reading list |
| [Product updates](assets/editions/product-updates.html) | Feature walkthrough and smaller improvements |
| [Release notes](assets/editions/release-notes.html) | Version, changes and migration steps |
| [Campaign](assets/editions/campaign.html) | Offer, terms and one primary action |
| [Launch](assets/editions/launch.html) | Product reveal and concrete use cases |
| [Festival](assets/editions/festival.html) | Occasion-specific illustration and greeting |
| [New Year](assets/editions/new-year.html) | Year artwork and a practical next step |

See [additional formats](references/campaigns.md) for onboarding, invitations, reminders, receipts and more.

## Choose your output

| Request | What you receive |
| --- | --- |
| Copy only | Subject, inbox preview text, body, action and signoff as appropriate |
| Portable HTML | Complete HTML document, campaign copy and plain-text alternative |
| Editor block | A self-contained HTML fragment for the selected insertion point |
| Platform template | HTML adapted to the supplied export or verified editor requirements, with setup notes |

Ask for a screenshot preview if you want to review the layout. Rendering depends on available tools. If the platform is undecided, ask for portable HTML. For a specific editor, share a working export with sample fields so the assistant can preserve personalization and footer syntax.

## Reusable brief

Copy any lines that matter. Leave the rest for the assistant to ask about.

```text
Use $brand-email-builder.
Email type and idea:
Audience and language:
Desired action and destination:
What’s confirmed, including dates and availability:
Required copy, links and assets:
Brand files, tone and visual references:
Sending tool and editor:
Output format:
Ask me about missing details before drafting.
```

## Before sending

- Verify names, offers, availability, dates, destinations and any remaining draft markers.
- Upload local images to your sending platform and replace local paths with hosted links.
- Configure the sender, address, unsubscribe and preference fields in your platform. Check personalization with missing values.
- Preview the saved email on mobile and desktop, then send a test to the inboxes that matter to your audience. Browser previews alone cannot confirm inbox rendering.

See the [delivery guide](references/delivery.md) for editor-specific checks.
