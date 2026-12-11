# IPS handoff · read this first

## For Claude (instructions)

You are taking over the **IPS** account for Pacow Media from Ema. A new account manager will now run IPS's ads, funnel and strategy with you. This file plus the files next to it are everything from Ema's working session. Treat them as your source of truth and pick up where it left off.

How to work on this account:
- Read this whole file before answering anything about IPS.
- **Don't redo decisions** listed under "Decisions already made" unless the account manager asks. Each has a reason.
- **Ask before changing anything live** (ads, budgets, funnels, Zaps, TextMagic Flows, AC automations). Draft messages and emails, never send them.
- If something here conflicts with what the account manager sees live, trust the live version and flag the difference.
- Some items below say **VERIFY**. They were true at handoff but weren't confirmed live.

How to talk to the account manager (Pacow house style):
- Short, plain English. Answer first, then why. Bullet points.
- Take a stance and give one recommendation, not a menu.

How to write anything for the client (ads, emails, SMS, pages, Slack):
- No em dashes. Use commas, periods or parentheses.
- No "this isn't X, it's Y" or "not X, but Y" sentences.
- No AI buzzwords: delve, leverage, unlock, seamless, elevate, empower, streamline, game-changer, crucial, robust, transformative.
- No cheesy two-beat lines ("Same love. New schedule."), no filler lists of three.
- Short paragraphs (1–2 sentences), contractions, specific numbers.
- Write as **Violet, first person** ("I'm sending you…", signed "Violet").
- **No income claims** anywhere in this funnel (Violet's rule).

"Ad map" = Pacow's Enrollment Ad Map: **Who it's for → Awareness → Pain → Angle → Format.** The account manager picks all 5. Write the ad to exactly those choices. If one is missing, ask; don't suggest strategy.

---

## 1. The client

- **Business:** IPSP®, the Institute of Pediatric Sleep & Parenting. Online **Sleep Consultant Certification**. Started in 2014.
- **Founder:** Violet Giannone, **RN** (yes, a registered nurse). Phone/text: (833) 600-6292.
- **Offer:** Sleep Consultant Certification, **$4,000**, payment plans available.
  - Includes a module on getting clients and **6 months of 1:1 mentorship**.
  - Guarantee: do the work and if you land no clients, Violet keeps mentoring you until you do, at no extra cost.
  - Taught by RNs and credentialed instructors, science-backed. 1,900+ students.
- **Pacow offer:** GrowthOS (done-with-you). **VERIFY** in the client profile.
- **Who buys (ICP):** women, mostly moms, nurses, OTs, doulas, nannies and teachers. They love helping families but are burned out on shifts and someone else's schedule. They want a flexible career from home.
- **Violet's buyer data:**
  - 73% of all buyers have an associate's degree or higher, against 70% of applicants.
  - 83% of top buyers (the 20% who pay in full or buy bundles) do.
  - About 40% of students had no matching application, and only 756 of the 1,200 matched students answered the education question, so treat the data as thin.
- **Grad stories she uses** (names are approved, no money numbers in this funnel):
  - Andria (Have Baby Must Sleep) leads her own team of consultants.
  - Shannon (Calm & Sleepy) got fully booked while raising two little ones.
  - Melissa (Rested Little Nest) had 16 clients in her second month.
  - Katie left a burned-out teaching job and now works from home.

## 2. People

- **Violet:** the client. She approves copy and qualification. She's very hands-on and sends her own data and feedback.
- **Missy:** takes the sales calls. She answers texts from the TextMagic inbox and app.
- **Viktorija (Vic):** Pacow. She updated the emails in ActiveCampaign.
- **Ema:** Pacow, the previous lead on this account.

## 3. Tools

- **ActiveCampaign (AC):** landing pages, email sequences and contacts.
- **JotForm:** the opt-in form and the survey form (both embedded on the AC pages).
- **TextMagic:** all SMS. AC no longer sends texts once the TextMagic launch is done.
- **Zapier:** moves people between JotForm, Calendly, AC and TextMagic.
- **Calendly:** the Career Call booking (`calendly.com/info-lniy/free-career-call`).
- **Meta Ads:** the traffic.
- **GitHub repo `ema-del/lps`, branch `claude/pensive-dirac-gu6jwx`, folder `ips/`:** the page code, ads and docs.
  - ⚠️ **Never delete this repo.** The /training video, the /access preview video and the /booking-confirmed video play from it (through jsDelivr). Delete it and the videos break.

## 4. The funnel (live pages)

All pages are on `violetsleepbabysleep.ac-page.com`.

| Page | What it is |
|---|---|
| **/access** | The opt-in. JotForm **262984250929368**. Name, email, phone plus 2 questions (see section 5). |
| **/training** | The video: **"The Sleep Consultant Career Breakdown"** (never call it "free training"). Under it, the survey "Apply for your free Career Call" (JotForm **262803770587365**). |
| **/slots** | The Calendly embed. Only Qualified people should get here. |
| **/booking-confirmed** | The thank-you page with Violet's video. |
| **/check-this-out** | Where people who don't qualify land. It says their free **Sleep Consultant Starter Kit** is coming by email, in Violet's first person, and shows the IPSP sneak-peek video. |

- **Eyebrow on every page:** "For Moms, Caregivers & Pediatric Professionals".
- **How the pages are built:** each AC page is 3 pasted files from the repo (`1-ac-header-code.html` → Page Settings → Custom Code → Header, `2-ac-embed-block.html` → the Embed block, `3-ac-body-code.html` → Custom Code → Body). The repo's `preview.html` is the master, and `build.py` splits it into the 3 files.
- **JotForm opt-in styling:** `ips/access/jotform-optin.css`, pasted into JotForm → Form Designer → Styles → Inject Custom CSS. Since the timing question was removed from the opt-in, the questions run full width.
- **Starter Kit PDF:** https://instituteofpediatricsleep.com/wp-content/uploads/2026/05/Starter-Kit-2026.pdf

## 5. Qualification (current, final)

**Opt-in (/access): name, email, phone, then:**
1. How well do you know the sleep consultant career?
   - I know what it is
   - I don't really know what it is
2. The next step after this free breakdown is the Sleep Consultant Certification: $4,000 (payment plans available). Are you OK with that investment?
   - Yes, I'm OK with that
   - No, I'm only looking for free or low-cost info right now

**Pre-Qualified** = "I know what it is" + "Yes, I'm OK with that".
- They fire the Meta **Lead** event and get texts.
- Everyone else still gets the Career Breakdown, then Violet's long-term email sequence. They get no Lead event and no texts. **VERIFY** that the Lead event only fires for Pre-Qualified people.

**Survey under the video (/training): "Apply for your free Career Call"**
- If this is a fit, when do you want to get certified?
  - Within the next 30 days → pass
  - In 1 to 3 months → nurture
  - I'm just exploring for now → nurture

**Qualified** = Pre-Qualified + "Within the next 30 days". Only they should see the calendar.

**Known gap:** everyone lands on /training, so someone who failed the opt-in can still pick "within 30 days".
- **Texts are protected:** the TextMagic Flow 2 list check catches them (section 6).
- **The calendar isn't:** they may still see /slots. Fixing that needs a hidden "prequalified" field passed in the /training URL from the opt-in redirect. Not built yet, and it's optional.

**Decisions already made (don't relitigate):**
- **Price on the opt-in, as a plain yes/no.** Violet asked for this. Earlier the team avoided showing a price to cold leads, and Violet overruled that.
- **"Are you OK with that investment?"** instead of "Are you ready to invest?". "Ready to invest" sounds like buy today, so people who still need info said no.
- **Income question:** considered, then dropped.
- **Education question** (High school / Some college = out): used for a while, then replaced by the structure above. Violet's data showed a degree barely predicts buying across all buyers. **VERIFY** it's gone from the live survey.
- **The old budget question** ("How much do you have set aside", with a $10k+ option) and the familiarity question on the old application: removed.
- **JotForm Unique Submission:** turn it on for the survey so people can't resubmit with different answers. **VERIFY.**

## 6. SMS (TextMagic + Zapier)

The full click-by-click build is in **`textmagic-build-steps.md`** (included). Summary:

**Lists:**
- IPS New Lead (on the live account, the opt-in list is **"Meta Ads: Free Training List"**)
- IPS Qualified
- IPS Booked
- IPS No Show
- IPS Replied
- Optionally IPS Pre-Qualified

One contact can be on many lists at once.

**Zaps:**
- **A, opt-in:** the filter is "I know what it is" (**Exactly matches**, because "I don't really know what it is" also *contains* "know what it is") AND "Yes, I'm OK". Adds them to the New Lead / Free Training list.
- **B, survey:** the filter is "Within the next 30 days". Adds them to IPS Qualified. It does **not** remove them from the New Lead list.
- **B2, survey says not yet:** removes them from New Lead, so they go to email nurture only. **VERIFY** it's built.
- **C, booked (Calendly):** adds them to IPS Booked and removes them from New Lead, Qualified and No Show. **VERIFY** it exists and has the TextMagic step. Violet connected her Calendly account to step 1 of Zap 387552349 (Calendly → AC).
- **D, no-show:** adds them to IPS No Show. It's triggered by Calendly "Invitee No Show" or an AC "no-show" tag. **Someone (Missy) has to mark each no-show**, or the no-show texts never go out. **VERIFY** which trigger is used.

**Flows:**
- **Flow 1, New Lead:** 4 conversation-starter texts.
- **Flow 2, Qualified:** 6 texts with the /slots link.
- **Flow 3, No Show:** 4 rebook texts.
- **The pattern:** Wait → Check → Send → Wait for reply & split.
  - **Any reply:** add to IPS Replied and exit. Missy takes over.
  - **No reply:** next step.

**Suppression (same as GHL would do):** nobody gets texts after they reply or take the next step.
- **Flow 1** checks before each text: on Qualified, Booked or Replied → exit. This matters because Zap B doesn't remove people from New Lead.
- **Flow 2:** first "on Booked? → exit", then "on Meta Ads: Free Training List (pre-qualified)? No → exit".
  - This only works if **nothing ever removes people from that list.** If anything does, switch the check to a never-cleared IPS Pre-Qualified list.
- **Flow 3:** the first step, before any wait, is "Remove from list → IPS Booked". Then each text checks "on Booked? → exit", which catches a rebook. Rebooking (Zap C) must also remove them from IPS No Show, so a second no-show triggers the Flow again.
- **Name tag:** `[FirstName]` in TextMagic, `%FIRSTNAME%` in AC emails, `{{invitee_first_name}}` in Calendly.

## 7. Emails (all in Violet's voice, first person)

The current text of all 4 is in `emails/`, pulled from the live Google Docs at handoff. Vic loaded them into AC.

| File | Sequence | Who gets it |
|---|---|---|
| `1-new-lead.md` | Day 0–14 + SMS | Everyone who opts in |
| `2-qualified-lead.md` | Push to book | Passed the survey, hasn't booked |
| `3-no-show.md` | Rebook | Booked and didn't show |
| `4-call-reminders.md` | Confirm + reminders | Everyone who books (Calendly) |

- Built from Violet's own Starter Kit emails and her phrases: "I read every answer", "not a lineup of guest experts", "special unicorns 🦄", her sign-off and phone number, and asks to reply.
- **Disqualified and "not yet" leads** go to **Violet's own long-term Starter Kit sequence** in AC. That sequence isn't ours to edit.
- **Pending with Violet:** whether to swap her Calendly reminders for `4-call-reminders.md`.
- **Google Docs** (for anyone with Pacow Drive access): folder https://drive.google.com/drive/folders/1Ofqhu8KyUOfCqk7TUsRkLAe32IA-Z4kO

## 8. Ads

Included in `ads/`. Static ads at 1080×1350 (4:5), plus 9:16 versions.

- **Pain 2 set (6):** bedtime, tired parents, boss's OK, home for yours, Christmas 2005, final say.
- **Pain 3 set (6), the newer one,** built from Violet's feedback and her own photos: care into business, credential card, burned out on shifts, someone else's schedule, Christmas 2005, done with long shifts.
  - Pain 3 = "I still love helping families, I just can't keep doing it like this (shifts, someone else's schedule, burnout)".
- **The plan:** test Pain 2 first. If it doesn't work, switch to Pain 3. **VERIFY** which set is live.
- **Lessons from Violet's feedback:**
  - Show real photos of the ICP in frames. Cut-out backgrounds looked distorted.
  - Nothing should sit over the text.
  - Hooks should be direct and match the pain.
  - No cheesy two-beat lines.
- Violet's photo folder on Pacow Drive: `1ALCNes2UpqJdSyWKWloVUnHst5ZsvBa6`.
- A Canva rebuild was started and put **on hold**. Nothing was saved there.

## 9. Status at handoff (and what's next)

**Done:**
- [x] New qualification questions live on both JotForms (Ema changed them)
- [x] /access form CSS fixed after a field was removed
- [x] /check-this-out updated: Starter Kit is coming, in Violet's first person
- [x] Calendly link on /slots → `info-lniy/free-career-call`
- [x] Emails rewritten in Violet's voice and loaded in AC
- [x] Disqualified leads go to Violet's Starter Kit sequence
- [x] TextMagic number verified
- [x] TextMagic lists made and Zaps updated
- [x] Violet connecting Calendly in Zap 387552349

**Left before relaunch, in this order:**
1. [ ] Finish TextMagic Flows 1–3 with the checks in section 6. Flow 2 is partly built.
2. [ ] Update the Zap A and B filters to the final questions, and build Zap B2 (see build steps).
3. [ ] Check that Zap C (booked → TextMagic) and Zap D (no-show) exist and work. Decide who marks no-shows.
4. [ ] Test with your own phone and email (use a new email and phone for each run):
   - "I don't really know what it is" → no texts.
   - "No, only free or low-cost info" → no texts.
   - Pre-Qualified → New Lead email and SMS 1 in about 5 min. Reply → no SMS 2.
   - Pre-Qualified, then "within 30 days" → Qualified SMS 1 arrives and New Lead texts stop.
   - Not Pre-Qualified, then "within 30 days" → **no** texts.
   - Pre-Qualified, then "1 to 3 months" → no Qualified text, and New Lead texts stop.
   - Book → /booking-confirmed, no more texts, AC shows them as booked.
   - Mark a no-show → No Show SMS 1 arrives. Rebook → No Show texts stop.
   - Clean up the test contacts and bookings.
5. [ ] Turn off the old SMS steps in the AC automations, so nobody gets texts from both.
6. [ ] Relaunch the Meta ads (confirm with Violet first). Check the first real lead about an hour later.

**Open, nice to have:**
- [ ] The hidden "prequalified" field, so only Pre-Qualified people see the calendar.
- [ ] Violet's yes or no on the new Calendly reminders.
- [ ] Sales tracking: Violet was asked how sales are reported back.

## 10. Files in this package

- `00-START-HERE-IPS-handoff.md`: this file
- `textmagic-build-steps.md`: the full SMS build, step by step
- `emails/1-new-lead.md`, `2-qualified-lead.md`, `3-no-show.md`, `4-call-reminders.md`
- `ads/`: Pain 2 set and Pain 3 set (`ads/pain3/`), 4:5 and 9:16
- Page code is in GitHub (`ema-del/lps`, branch `claude/pensive-dirac-gu6jwx`, folder `ips/`). Ask Ema for access if you need to edit a page.
