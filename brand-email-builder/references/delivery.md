# Prepare HTML for its destination

Identify the sending tool and the insertion point separately. Gmail or Outlook may refer to a reader, a composing window or an app sending through an API. Ask which one matters when ambiguous.

| Destination | Adaptation |
| --- | --- |
| Full HTML import or custom sender | Use the complete document in blocks.html. Supply subject and text separately. Ask which system renders variables and manages footers. |
| HTML block within a visual editor | Return only a self-contained presentation table with the selected rows. Inherit the editor's width. Drop document tags, outer canvas and duplicate preheader or footer. Set preview text in the editor if provided. |
| Coded template or theme | Start from an exported working template when available. Preserve required regions, editable fields, tracking and footer markup. Fit content into those regions. |
| Manual compose or rich text | Provide a simple rendered copy-and-paste version plus plain text. Explain how to copy the rendered content. Avoid assuming raw HTML paste works. |
| Unknown tool | Deliver static portable HTML when accepted. Flag platform integration as pending. |

## Verify the selected tool

Use a current working export or check the provider's official documentation for the chosen mode. Check allowed tags, head styles, personalization defaults, link rewriting, mandatory system fields and whether the platform inserts a footer. Record the source or export used. For example, investigate these details when relevant.

- HubSpot — distinguish a coded email from a module. Check subscription links, office location fields and contact fallbacks.
- Mailchimp — confirm the import format, audience merge fields and footer ownership.
- Klaviyo — distinguish campaign from event-triggered flow. Verify the event sample, item loop, dynamic URLs and empty cart behavior.
- Customer.io, Braze or another automation tool — confirm the actual variable scope and conditional syntax. Test missing profile fields.
- SendGrid, Postmark, Resend or an application — distinguish raw HTML from a hosted template. Match the supplied payload and escaping rules.

Never guess vendor syntax. If verification is unavailable, give a static draft with a field mapping outside the HTML and identify what remains unverified. Use a generic greeting when personalization is optional. For essential missing values, use explicit draft markers in visible text, keep missing actions unlinked and list replacements. Never use live credentials or real one-time tokens in previews.

## Assemble

In assets/blocks.html replace each [[KEY]] with escaped content or a trusted design value. Select, repeat and reorder complete rows, deleting unused markup and comments. Substitute each repeated row separately. These keys are authoring aids only. Preserve verified platform expressions separately from escaped literal text. Match the document language and direction to the copy.

Use fluid, single-column presentation tables, inline essential styles, cell padding, solid backgrounds and system font fallbacks. Aim for a 600 px reading width and 16 px body. Use a fixed-width conditional wrapper where classic Outlook is in scope and the editor permits it. Keep actions readable if rounded corners disappear. Use real headings, descriptive links, explicit image widths and useful alt text or empty alt for decoration. Use hosted HTTPS images. No scripts, forms, tracking additions or essential background images. For real data tables use scoped headers and allow wrapping.

## Check the exported file

1. Check nesting, heading order, language, escaped characters, links, alt attributes, unique IDs and inline styles. Remove authoring keys, filler, sample domains, local paths, empty destinations and foreign platform tags. Compare every link to its intended action. Do not activate personalized or state-changing links to test them.
2. Inspect narrow and desktop previews when available. Check long names, wrapping, image-off readability, contrast, touch targets and unwanted overflow. Aim for 4.5 to 1 contrast for normal text. Test missing data and populated data for dynamic sections.
3. Confirm sender identity, address, preference and unsubscribe handling appropriate to the campaign and platform. Avoid duplicating injected content. Confirm subject, preheader and plain text match the HTML, including destinations.
4. Give brief instructions for the chosen editor. Distinguish local checks from editor import and inbox tests. Recommend previewing the saved version after editor sanitization and testing in relevant clients before sending. Never claim unperformed checks.
