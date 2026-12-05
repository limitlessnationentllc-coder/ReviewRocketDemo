# HBOT-001 BASELINE REPORT (2026-12-04)

Labels: VERIFIED (evidence given) or UNVERIFIED (not checked, reason given). Numbers are tagged Tested, Source claim, or Estimate.

## Preflight
- Locked decisions: not restated. HBOT-CAMPAIGN-STATE.md and DIGIIBIZZ-CAMPAIGN-PROTOCOL.md do not exist in this container (searched the filesystem). UNVERIFIED.
- Conflict audit of earlier prompts: not possible, earlier prompts are not in this container. UNVERIFIED.
- Output path C:\Users\limit\Claude Code\hbot_baseline_outputs\ is a Windows path. Files were written to /home/user/ReviewRocketDemo/hbot_baseline_outputs/ instead.
- Network: curl to https://hbothq.com/ and https://example.com/ both returned "403 Forbidden (agent proxy: no rule or network setting allows this host)". Environment "Default" has allowed_hosts = []. VERIFIED (Tested).

## A. Site hbothq.com
UNVERIFIED. Status codes, SSL, title, meta, H1, draft vs published, and PageSpeed mobile for /, /quiz, /thank-you, /guide, /compare and legal pages could not be fetched. Every request returned proxy 403.

## B. Funnel
UNVERIFIED. No test opt-in was run. Email platform (Sendiio or MailerLite), list ID, confirmation delivery, and 7-email sequence status are unknown.

## C. Placeholders
Only post 2381 was readable.
- VERIFIED: "[AFFILIATE LINKS: Insert verified program links here once approved. Spoke 1 is the primary conversion pa..." (post 2381). Zero href attributes in the post body.
- VERIFIED: the post contains no images or image blocks (0 matches for img or wp:image).
- VERIFIED: "(link to Spoke 4 when published)" in the Internal Resources list. Unfilled cross-link.
- VERIFIED: the 510(k) text in the post is instructional (tells readers to verify a number). No specific chamber 510(k) numbers are listed, so none are filled or unfilled there.
- UNVERIFIED: PDF URLs and placeholders on hbothq.com pages.

## D. Affiliate program
UNVERIFIED in full. Program name, commission %, $ per sale on top 3 chambers, cookie, payout, threshold, link format, and marketing restrictions were not available. No agreement or program page was reachable. The post says only "Insert verified program links here once approved", which suggests approval was pending when the post was last edited on 2026-08-12 (inference, not fact).

## E. Demand
UNVERIFIED. No search data tool was reachable. The Aug SERP Gap result is not in this container, so no comparison is possible.

## F. Traffic
UNVERIFIED. Microsoft Ads account, GTM-5M75FWH2, GA4, Clarity, and UTM setup were not checked.

## G. Compliance (post 2381 only)
- VERIFIED: FTC-style affiliate disclosure appears twice in the post: a top byline ("we earn a commission if you buy through our links, at no cost to you") and a bottom block ("CyberWins.com participates in affiliate programs...").
- VERIFIED: a Medical Disclaimer block is present.
- VERIFIED: the "What the Research Actually Supports" section limits claims to FDA-cleared indications (decompression sickness, carbon monoxide poisoning, certain wound-healing conditions), calls 1.3 ATA applications "actively researched", cites one study (Hisamoto 2025), and states brand outcomes are not established.
- Cited-source coverage in post 2381: PLOS appears 1 time, ASME PVHO appears 4 times, "FDA" 19 times. The FDA 2025 letter and the second PLOS One 2025 paper are not clearly cited by name. UNVERIFIED, needs a manual read.
- FLAG: the quiz option text lists "anti-ageing, cognitive function" and "TBI" as user reasons for buying, and the research section names "cognitive function" and "athletic recovery" as researched uses. These are framed as user goals or active research, not claims of effect, but a reviewer should confirm that no sentence implies benefit outside FDA clearance.
- UNVERIFIED: all other site pages and all 7 emails.

## H. CyberWins post 2381
- VERIFIED: status = draft. Last modified 2026-08-12 04:33:22. Permalink is the non-public https://cyberwins.com/?p=2381.
- VERIFIED: title "Best Home Hyperbaric Chamber: What to Actually Look For Before You Spend $5,000-$20,000". About 5,466 words (Tested, rough count after stripping tags).
- VERIFIED (Rank Math): SEO title "Best Home Hyperbaric Chamber: 2026 Buyer's Guide", meta description present, focus keyword "best home hyperbaric chamber", noindex = false, canonical = null (plugin default). og fields null.
- VERIFIED blockers: (1) draft status, (2) affiliate link placeholder, (3) Spoke 4 link missing, (4) no images, (5) the SEO title says "2026" and the year is ending, so a refresh to 2027 is a near-term edit.
- Note: the post embeds inline CSS and JavaScript for the quiz widget (visible in the extracted text). A theme or security plugin may strip it on publish. UNVERIFIED, not tested.

## Recommendation (single strategy, single funnel). Recommendation only, no build.
Confidence is low because A, B, D, E, F were not verified. Provisional position:
- Acquisition: organic search on "best home hyperbaric chamber" via the buyer's guide, because the asset already exists at about 5,500 words with disclosure and compliance framing. Paid Microsoft Ads should wait until the affiliate agreement confirms paid search and brand bidding are allowed (unknown).
- Funnel: guide page to quiz to email opt-in to 7-email sequence, then affiliate click. Keep one platform. Do not pick Sendiio or MailerLite until B is verified.
- Reconsider after D: if commission per sale is low or cookie is short, this choice changes.

## Addendum 2026-12-05: OxyNova materials received from you
- VERIFIED (from your message): the affiliate partner is OxyNova. Link format: https://oxynova.com/ref/77/?creative=41 (affiliate ID 77, creative 41, anchor "SERIE 5"). Source: your message, not tested live (network blocked).
- VERIFIED: the zip holds 38 files, all images: 3 logos, Serie 5, 7, 8 and 9 product shots, 10 "TOP-10" graphics, and a "Lifetime Warranty" graphic. No agreement, rate card, or terms document is in the zip. Items D (commission %, $ per sale, cookie, payout, restrictions) remain UNVERIFIED.
- Image slots: these files can fill the missing images in post 2381 (VERIFIED: post has 0 images).
- COMPLIANCE FLAGS on the creatives (VERIFIED by viewing 2 of 38 files, the other 36 not reviewed):
  - LifeTime-on-the-Market.jpg: "The only chamber lifetime warranty on the market". Superlative claim, Source claim from OxyNova. Needs substantiation or do not reuse as stated.
  - TOP-10-1.jpg: "#1 The Most Durable Soft Hyperbaric Chamber Ever Engineered". Superlative claim, Source claim, no evidence given.
  - Chamber label in the photos reads 1.3 ATA and "not intended for use with enriched oxygen" (small print, partly legible). Confirm against the FDA 510(k) record before quoting specs.
  - Do not paste these graphics as-is into an editorially independent buyer's guide. Superlatives from the vendor read as endorsements and need the disclosure nearby.
- Open: the paid-search and brand-bidding terms. Using OxyNova creatives in Microsoft Ads may be restricted. UNVERIFIED.
