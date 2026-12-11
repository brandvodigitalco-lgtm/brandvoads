# Kochi WhatsApp Leads Campaign: Configuration and Pre-launch Review

Status: **NOT BUILT IN ADS MANAGER YET.** No browser was connected to this session, so nothing was created, uploaded, published or spent in the Meta account. Everything below is ready to enter (by you, or by Claude once Claude in Chrome is connected to a browser that is logged in to Meta Business Suite).

Prepared: 11 Dec 2026. Every number marked **[estimate]** is an assumption, not account data. No campaign results exist yet.

Files in this folder:
- `README.md` (this file): full campaign configuration and review
- `ad-copy.md`: final English and Malayalam ad copy
- `whatsapp-qualification-flow.md`: WhatsApp questions, auto-messages, quick replies and labels
- `lead-scoring.md`: Hot / Warm / Low priority / Unqualified rules and follow-up SLAs
- `lead-tracker-template.csv`: sales sheet for CPQL tracking

---

## 1. Campaign objective and structure

| Level | Setting |
|---|---|
| Campaign name | `BV_KOCHI_LEADS_WA_DEC26` |
| Buying type | Auction |
| Objective | **Leads** |
| Campaign budget | Ad set budgets (not Advantage campaign budget) while testing, so each audience gets a fair share |
| Special ad category | None |
| A/B test | Off (we compare ad sets manually on CPQL, not on Meta's cost per result) |

**Ad set A: `KOCHI_BROAD_ADV+`** (Advantage+ audience, no interest suggestions)
**Ad set B: `KOCHI_BIZ_INTERESTS`** (Advantage+ audience with business-owner suggestions, see section 4)

Both ad sets:
| Setting | Value |
|---|---|
| Conversion location | **Messaging apps** |
| Messaging app | **WhatsApp** (the number already connected to the Brandvo Facebook Page; do not change it) |
| Performance goal | **Maximise number of leads** if Ads Manager offers it for WhatsApp. Otherwise **Maximise number of conversations**. |
| Cost per result goal | Leave empty for the first 14 days |
| Attribution | Default |
| Schedule | Start when approved; no end date, review on day 7 and day 14 |
| Ads per ad set | 2 (same video, English copy and Malayalam copy) |

Why the "leads" goal: Meta now lets Leads campaigns that send people to WhatsApp optimise for people likely to share their details or finish a short Q&A, instead of anyone who opens a chat. That matches the "qualified over cheap" rule. It is only shown to eligible accounts, so check the dropdown.

If the budget you approve is below ₹1,200/day, run **only ad set A** (one ad set learns faster than two starved ones).

## 2. Location and radius

- Location: **dropped pin at Palarivattom, Kochi (approx. 9.998 N, 76.310 E), radius 18 km**.
- Covers MG Road, Kaloor, Edappally, Kakkanad / Infopark, Vyttila, Tripunithura, Fort Kochi and Mattancherry, Kalamassery, Eloor, and Aluva on the edge. Leaves out Angamaly, Perumbavoor, Muvattupuzha, Cherthala.
- Why a pin and not "Kochi" + city radius: the city radius centres on Meta's city point (Fort Kochi side, much of it water), wasting reach; Palarivattom sits in the commercial middle.
- Location type: choose **"People living in this location"** if Ads Manager shows it. Meta has simplified this to "living in or recently in" in many accounts; if that is the only option, keep it and rely on the location question in WhatsApp to filter.
- Do not add other cities or the Kerala state.

## 3. Age and gender

- Age: **28 to 60** (you suggested 25 to 55; see section 11). Advantage+ audience treats age above the minimum as a suggestion, so set the hard **minimum age to 25** under audience controls.
- Gender: All.
- Languages: leave blank (Malayalam speakers often run phones in English).

## 4. Detailed targeting

Ad set A: none. Location and creative do the targeting; the WhatsApp questions filter.

Ad set B: Advantage+ audience with these **suggestions** (search each in the account; Meta removed many business options in 2024 and 2025, so skip any that no longer exist):
- Interests: Small business, Entrepreneurship, Small and medium-sized enterprises, Business owner, Startup company, Digital marketing, Real estate, Interior design, Restaurant, Retail, Online shopping / E-commerce, Franchising
- Behaviours (if still listed): Small business owners, Facebook page admins (Business / Local business categories)
- Job titles / employer: skip (very thin in Kerala).

Exclusions (both ad sets, if you have them): people who already messaged the page in the last 30 days, current clients list.

Interests do not prove someone owns a business. That is why the qualification questions carry the real filtering and why ad set B must beat ad set A on **cost per qualified lead**, not on cost per chat.

## 5. Video and placements

Uploaded file: `Brandvo Digital - All-in-one digital marketing - edited.mp4`
- 1080x1920 (9:16), 25 fps, H.264 + AAC stereo, 47.6 s, 43.6 MB, about 7.3 Mbps. Within Meta's limits for Reels and Stories.
- Malayalam voiceover by a presenter, burned-in Malayalam subtitles, Brandvo logo top right.

What the video says (scene by scene):
| Time | Content |
|---|---|
| 0:00 to 0:03 | Hand writing in a notebook, text cards "Website / Ads / Design / Videos" pop in. VO: "Isn't this what your business needs?" |
| 0:03 to 0:10 | Presenter: you need a website, social media marketing, creative designs, promotional work |
| 0:10 to 0:15 | "One person for each?" Do you have to search for all of them separately? |
| 0:15 to 0:18 | "Separate salary / A lot of cash" |
| 0:18 to 0:22 | Brandvo Digital Co. gives A to Z digital solutions in one place |
| 0:22 to 0:26 | Notebook: Ads **"LOWEST COST"**: Digital Marketing, Google Ads, SEO, Social Media Management, Meta Ads. VO: "at the lowest cost" |
| 0:26 to 0:35 | Website Design: websites, e-commerce, graphic design, posters, brochures, visiting cards |
| 0:35 to 0:38 | Videos: shooting, editing, reels, promotional videos, product photography |
| 0:38 to 0:43 | "Now in one place": all creative and digital services together |
| 0:43 to 0:45 | "Contact us today" |
| 0:45 to 0:47.6 | End card: +91 94955 36480, +91 62820 70376, brandvodigital.com, info@brandvodigital.com |

Creative review:
- Strong: real person, local language, clear "one team instead of many freelancers" message, good production.
- **Weak hook**: the first 3 seconds show a notebook, no face and small text. Reels viewers decide in about 1 to 2 seconds.
- **"Lowest cost" works against the goal**: it invites price shoppers, which is exactly the low-budget lead you want to avoid. The ad copy below sells outcomes and fit instead, to balance it.
- Subtitles sit about 420 to 450 px from the bottom, so in Reels the caption/CTA overlay partly covers them. Readable on Stories.
- End card shows +91 94955 36480, which is not on the website. Confirm it is a live sales number.
- No claims of results, so no compliance issue.

Placements (manual, because the video is 9:16 only):
- ON: Instagram Reels, Instagram Stories, Facebook Reels, Facebook Stories, Instagram Explore and Explore home, Instagram Feed, Facebook Feed (Meta crops to 4:5; check the preview keeps the face and the text cards)
- OFF: Audience Network, Messenger, Facebook right column, in-stream, search results, Threads, Marketplace (low business-owner intent and poor fit for a 48 s talking-head video)
- Advantage+ creative enhancements: turn **off** "music" (the video has its own track), "visual touch-ups" and "text improvements" (so English vs Malayalam results stay clean).

## 6. Ad copy

See `ad-copy.md`. Summary: Ad 1 English, Ad 2 Malayalam, same video, CTA **Send WhatsApp message**, each with its own pre-filled message containing a reference code so you can tell which ad a chat came from.

## 7. WhatsApp qualification

See `whatsapp-qualification-flow.md`. Summary:
- **Route 1 (best, if available)**: the Q&A questions inside the Leads + WhatsApp ad setup (5 tap-to-answer questions: category, services, budget, start time, area). Then name, business name and challenge in the chat.
- **Route 2 (works on the plain WhatsApp Business app)**: auto greeting message, then one question at a time sent with saved quick replies and numbered options, then labels.
- **Route 3 (later, needs your approval)**: WhatsApp Flows form or chatbot. Needs the WhatsApp Business Platform (Cloud API) via a provider, which touches the WhatsApp number setup, so not done.

Nothing has been tested. Section 12 lists the test to run before launch.

## 8. Lead scoring

See `lead-scoring.md`. Hot: real business, Kochi/Ernakulam, budget ₹20,000+ per month, starting now or within 15 days. Warm: ₹10,000 to ₹20,000 or starting within a month. Low priority: below ₹10,000 or just exploring (kept for nurture). Unqualified: job seekers, students, vendors, outside area with no fit, spam.

## 9. Recommended budget **[estimate]**

I could not see the ad account, its history or payment status, so these are planning numbers, not account data.

- Assumed cost per WhatsApp conversation in Kochi for a B2B offer: **₹60 to ₹150** [estimate]. Assumed share of chats that turn qualified (Hot or Warm): **15% to 30%** [estimate].
- **Recommended test: ₹1,500 per day for 14 days (₹750 per ad set) = ₹21,000 plus 18% GST (about ₹24,780 total).** Expected 140 to 350 conversations and roughly 20 to 100 qualified leads [estimate].
- Minimum viable: **₹1,000 per day, ad set A only, 14 days = ₹14,000 plus GST**.
- Do not change budgets for the first 7 days except to stop a broken ad.

Decision rules (on real data only):
- Day 7: if an ad set has spent ₹5,000 and produced zero Hot or Warm leads, pause it.
- Day 14: keep the ad set and ad with the lowest **cost per qualified lead**. Ask before raising budget; raise at most 20% every 3 to 4 days, and only with at least 10 qualified leads behind the decision.

## 10. Tracking

| Item | Status | Action |
|---|---|---|
| Meta Pixel on brandvodigital.com | **Not verified** (site could not be reached from here; no access to Events Manager) | Check in Events Manager > Data sources. Not required for this campaign because the conversion happens in WhatsApp. |
| Conversions API | Not needed for this campaign | For WhatsApp "lead" signals, CAPI for business messaging needs the WhatsApp Business Platform; revisit with Route 3. |
| Website events / UTM | Not applicable | People go to WhatsApp, not the site. |
| WhatsApp conversation tracking | Native | Ads Manager columns: Messaging conversations started, Cost per conversation, Leads (if lead goal), Results. |
| Ad attribution per chat | Set up via pre-filled messages | Each ad pre-fills a ref code (`KOCHI-EN`, `KOCHI-ML`). Ad set is seen from the ad's "From ad" banner in the chat. |
| CRM | None found | Use `lead-tracker-template.csv` in Google Sheets daily; sales team fills in score, meeting, won, revenue. |
| Offline conversions | Later | Once you have 20+ qualified leads, upload Hot/Won leads to Events Manager as an offline event set. |

Reporting columns to add in Ads Manager: Amount spent, Reach, Frequency, CTR (link), Messaging conversations started, Cost per messaging conversation, Results, Cost per result, Video plays at 25%/50%/95%, Hook rate (3-second plays / impressions).
CPQL = Amount spent / (Hot + Warm leads from the tracker).

## 11. Changes to your original plan, and why

1. **Age 28 to 60 instead of 25 to 55.** Decision-makers with real budgets in Kerala skew older; 25 to 27 brings more freelancers and job seekers. 55 to 60 adds many established owners. Hard minimum stays 25.
2. **Dropped pin at Palarivattom, 18 km** instead of "Kochi + radius": better coverage of the commercial belt, less water and rural area.
3. **Five tap-answer questions first, typed questions last.** Budget and timeline are tap answers so drop-off is low; name and business name come after commitment.
4. **Budget question uses ranges and starts at "Below ₹10,000"**, framed as "so we can suggest the right plan", to keep low-budget people honest rather than inflating.
5. **Ad copy counters "lowest cost"**: it states we work with businesses ready to invest in growth, which should cut price-only enquiries.
6. **Reference codes in pre-filled messages** so English vs Malayalam can be compared on qualified leads, not just chats.
7. **Manual placements** limited to placements where a 9:16 talking-head video displays well.
8. **Video edits suggested (not made)**: start on the presenter (cut 0:00 to 0:03) and drop or re-voice the "lowest cost" segment for a second version. Test it only after this video has 7 days of data.

## 12. Missing access and limits

- **No browser connected to Meta.** To let Claude build the draft: install/sign in to the Claude in Chrome extension on the computer where you are logged in to Meta Business Suite, keep Chrome open, then reply in this thread.
- Not checked (needs that access): Page and Instagram connection, ad account status and payment method, WhatsApp number connected to the Page, account spending limit, existing campaigns, whether "Maximise number of leads" and in-ad Q&A are offered.
- Phone numbers differ between the video end card (+91 94955 36480, +91 62820 70376) and website (+91 62354 34787; WhatsApp +91 62820 70376). Confirm which number is the WhatsApp Business number on the Page.
- Pixel status unknown (see section 10).
- WhatsApp Flows and automated multi-step bots are not available on the plain WhatsApp Business app.

### Pre-launch test (must pass before you approve launch)
1. In Ads Manager, open the ad preview and tap "Send WhatsApp message" from a phone that is not the business phone.
2. Confirm the pre-filled message appears with the ref code.
3. Confirm the greeting arrives (Route 2) or the Q&A shows (Route 1).
4. Answer every question; confirm answers are visible on the business phone and in the tracker.
5. Apply a label; confirm it shows in the chat list.
Until these 5 steps pass, the flow is **untested**.
