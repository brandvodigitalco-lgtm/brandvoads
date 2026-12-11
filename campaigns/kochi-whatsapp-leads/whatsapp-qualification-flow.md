# WhatsApp qualification flow

**Status: not configured, not tested.** Needs access to the WhatsApp Business account (on the business phone or in Meta Business Suite). Run the pre-launch test in `README.md` section 12 before launch.

Principle: tap answers first (low effort), typing last (after commitment). One question per message. Every message is short.

---

## Route 1: Q&A inside the Leads + WhatsApp ad (use if Ads Manager offers it)

When building the ad, under the WhatsApp message template, choose the lead/Q&A option if it is shown (Meta is rolling out qualification questions for Leads campaigns that send to WhatsApp; not every account has it). Greeting:

> Hi! Thanks for reaching out to Brandvo Digital 👋 5 quick taps so we can suggest the right plan for your business.

| # | Question | Options |
|---|---|---|
| 1 | What type of business do you run? | Real Estate · Healthcare / Clinic / Hospital · Restaurant / Cafe / Hospitality · Interior / Architecture · Retail / E-commerce · Education · Other |
| 2 | Which service do you need most? | Complete Digital Marketing · Meta Ads · Social Media Management · Website Development · SEO / Google Ads · Branding & Creative · Multiple services |
| 3 | Your approximate monthly marketing budget? (helps us suggest the right plan) | Below ₹10,000 · ₹10,000–₹20,000 · ₹20,000–₹40,000 · ₹40,000–₹75,000 · Above ₹75,000 |
| 4 | When would you like to start? | Immediately · Within 15 days · Within 1 month · Just exploring |
| 5 | Where is your business located? | Kochi · Elsewhere in Ernakulam · Other |

If the tool limits options (some versions allow fewer choices per question), merge: Q1 "Healthcare / Clinic" and "Education" stay; "Interior / Architecture" moves into "Other". Q2 becomes Complete Digital Marketing · Ads (Meta / Google) · Social Media · Website · Branding / Other.

Then the team (or the greeting in Route 2) asks the three typed questions below.

## Route 2: WhatsApp Business app (works without any new tools)

The Business app has no automatic multi-step bot. It does have: an automatic **greeting message**, **quick replies** (saved messages sent by typing `/`), and **labels**. So the first message is automatic and the rest are sent by the team in seconds with quick replies. Ask people to reply with a number.

### Greeting message (Business tools > Greeting message, send to: everyone / or non-contacts)
> Hi! 👋 Thanks for contacting Brandvo Digital.
> To connect you with the right strategist, we'll ask a few quick questions (about 1 minute).
> First, what's your *name* and your *business name*?

### Quick replies (Business tools > Quick replies)

`/q2`
> Thanks, {name}! What type of business is it? Reply with a number:
> 1 Real Estate
> 2 Healthcare / Clinic / Hospital
> 3 Restaurant / Cafe / Hospitality
> 4 Interior Design / Architecture
> 5 Retail / E-commerce
> 6 Education
> 7 Other (please tell us)

`/q3`
> Where is the business located?
> 1 Kochi
> 2 Elsewhere in Ernakulam
> 3 Other (which place?)

`/q4`
> Which service do you need? (you can pick more than one)
> 1 Complete Digital Marketing
> 2 Meta Ads
> 3 Social Media Management
> 4 Website Development
> 5 SEO / Google Ads
> 6 Branding & Creative
> 7 Multiple services

`/q5`
> Roughly what monthly marketing budget are you planning? This helps us suggest the right plan.
> 1 Below ₹10,000
> 2 ₹10,000–₹20,000
> 3 ₹20,000–₹40,000
> 4 ₹40,000–₹75,000
> 5 Above ₹75,000

`/q6`
> When would you like to start?
> 1 Immediately
> 2 Within 15 days
> 3 Within one month
> 4 Just exploring

`/q7`
> Last one: what's the biggest marketing challenge your business faces right now? (a line or a voice note is fine)

`/hot`
> Thank you! Your details fit what we do well. Our strategist will call you within 2 working hours to set up your free growth consultation. What time suits you today or tomorrow?

`/warm`
> Thank you! We'll review your answers and our strategist will message you within 1 working day with a suggested plan and a consultation slot.

`/low`
> Thank you for the details! We'll share a few free tips that suit your budget, and you can message us any time when you're ready to start.

`/ml` (Malayalam greeting for people who write in Malayalam)
> നമസ്കാരം! 👋 Brandvo Digital-നെ ബന്ധപ്പെട്ടതിന് നന്ദി. ശരിയായ strategist-നെ connect ചെയ്യാൻ കുറച്ച് ചെറിയ ചോദ്യങ്ങൾ ചോദിക്കാം (ഏകദേശം 1 മിനിറ്റ്). ആദ്യം, നിങ്ങളുടെ *പേരും* *ബിസിനസിന്റെ പേരും* പറയാമോ?

Response time matters more than any setting: answer new ad chats within 10 minutes between 9 AM and 8 PM. Set an **away message** for other hours:
> Thanks for messaging Brandvo Digital! We're offline now and will reply by 10 AM. Meanwhile, please share your name and business name.

### Labels (Business tools > Labels)
`New ad lead` · `Hot` · `Warm` · `Low priority` · `Unqualified` · `Meeting booked` · `Client won`

### Where sales sees the answers
- In the chat itself (business phone and WhatsApp Web, filter by label).
- The team copies each lead into `lead-tracker-template.csv` (Google Sheet) the same day. This is the source for CPQL.

## Route 3: Automated form or bot (needs your approval)

A WhatsApp Flows form (a native in-chat form) or a fully automatic bot needs the WhatsApp Business Platform (Cloud API) through a provider such as Interakt, AiSensy, WATI or Meta's own Cloud API. Moving the number to the platform (or enabling coexistence) changes the WhatsApp number setup, so it is not done. Recommended only after the first 14 days show the lead volume is worth the provider fee.

## Status update (2026-12-12): in-ad form built

The Route 1 form now exists in Ads Manager on ad "AD_ML_ONE_TEAM | Video 9x16 | Kochi", template **Brandvo Kochi Qualification Form** (Conversations > "Collect info with a form on WhatsApp"). It holds 8 items, the platform maximum:

1. Full name
2. Company name
3. Business category (single choice): Real Estate; Healthcare / Clinic / Hospital; Restaurant / Cafe / Hotel; Interior / Architecture; Retail / E-commerce; Education / Training; Other
4. Business location (single choice): Kochi; Elsewhere in Ernakulam; Other location
5. Services needed (multiple choice): Complete Digital Marketing; Meta Ads; Social Media Management; Website Development; SEO / Google Ads; Branding & Creative
6. Monthly marketing budget (single choice): Below ₹10,000; ₹10,000 - ₹20,000; ₹20,000 - ₹40,000; ₹40,000 - ₹75,000; Above ₹75,000
7. When do you want to start? (single choice): Immediately; Within 15 days; Within one month; Just exploring
8. Biggest challenge (paragraph): "What is your biggest marketing challenge right now?"

Saved as an unpublished edit. Not tested yet. Meta notes the form template cannot run on the WhatsApp Status placement, so that one placement is skipped.
