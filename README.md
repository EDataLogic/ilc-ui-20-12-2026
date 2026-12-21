# iLive Connect Prototype (`20-12-2026`)

Updated business UI prototype in [EDataLogic/ilc-ui-20-12-2026](https://github.com/EDataLogic/ilc-ui-20-12-2026), building on [EDataLogic/ilc-ui-03-12-2026](https://github.com/EDataLogic/ilc-ui-03-12-2026).

## What's New

### 1. **iLive Circles** (Health Community Platform)
Added a self-contained community module (`iLive Circles v3`, [`index.html#L29701-L32011`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L29701-L32011)) and integrated it across the app:

- **Entry Points**:
  - **Splash Screen**: Guest preview `TgInviteCard` (`Preview` CTA) placed beneath *"Already know what you need? Explore iLive plans →"* ([`index.html#L33969-L33972`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L33969-L33972)).
  - **Bottom Navigation Bar**: New **`Community`** tab (`activeTab === 'together'`) added to the standard bottom bar ([`index.html#L46838-L46839`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L46838-L46839)).
  - **Home Dashboard (`circlesHomeCard`)**: Personalized `"YOUR COMMUNITY"` / invite card rendered on both Free and Paid `Home` views ([`index.html#L46516-L46532`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L46516-L46532)).
  - **Programme Cards & Onboarding**: Care/Recover programme cards show their linked community line via `tgPlanCommunityLine()`, and `renderReady()` includes `"Your community · Ready now"` alongside the Doctor, Nutritionist, and Physiotherapist calls ([`index.html#L34146-L34147`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L34146-L34147)).
  - **iLive Prevent (`Circles` Tab)**: Links directly to `iLive Circles` ([`index.html#L46077`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L46077)).
- **Communities & Doctor-Led Circles**:
  - **15 active communities** (`TG_COMMUNITIES_SEED`, [`index.html#L29942-L29993`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L29942-L29993)): 6 flagship communities, 7 care-plan communities, and 2 open free communities (*Walk Together* & *Emotional Wellbeing*), plus **10 waitlist communities** (`1,500`-member threshold).
  - **Doctor-Led Circles & Studio** (`TG_DOCTOR_CIRCLES_SEED`, [`index.html#L29997-L30004`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L29997-L30004)): Invite-code gated circles with a dedicated Doctor Studio (`My Circle`, `Content`, `Insights`).
- **Member Experience, Content & Sharing**:
  - 3 core tabs (`For You`, `My Circles`, `Challenges`), 9 challenges (`TG_CHALLENGES_SEED`), and 8 non-clinical badges (`TG_BADGES`).
  - Daily 60-second tips/myths/quizzes (`TG_LEARN`), simulated 60-second expert videos (`TG_VIDEOS`), live Q&A schedules (`tgSessionsSeed`), and small peer-support groups.
  - Canvas-rendered PNG *Health Moment* cards (`tgMomentPng`) and QR invite cards (`TgQR`, `tgInvitePng`) with WhatsApp sharing.
- **Safety, Privacy & Staff Consoles**:
  - **3-level safety pre-screening** (`tgModerate`, [`index.html#L30187-L30200`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L30187-L30200)): `Green` (publish), `Amber` (PII, links/promos, personal medical queries, identifiable doctor/hospital allegations or ratings), and `Red` (distress/self-harm, medical emergencies, prescribing advice, miracle cure claims, abuse).
  - Direct messages, public followers, and rankings are locked off (`TG_LOCKED_FLAGS`, [`index.html#L30219`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L30219)).
  - Includes Hindi UI support (`TG_I18N`), demo persona switcher (`TG_PERSONAS`), and Leadership Analytics / Moderation & Grievance staff consoles (`TgStaff`, [`index.html#L31898-L32010`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L31898-L32010)).

---

### 2. Clinical & Metric Fixes (`6 Dec`)
- **Max Heart Rate Formula Unified to Tanaka**: Updated `READY_CFG.maxHrFormula` and `walkWindow()` from `220 − age` to **`208 − 0.7 × age`** so daily walk HR targets align with the Heart Zones screen ([`index.html#L20068-L20240`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L20068-L20240)).
- **Live Sync on Metric Explainers (`PV_METRICS`)**: Updated `rhr`, `hrv`, `sleep`, and `steps` to read today, yesterday, and 30-day chart series from live `pvScore` data via `pvLiveToday()`, `pvLiveYest()`, and `pvLiveSeries()` (retaining static numbers only as fallbacks), and widened `rhr.band` from `[50, 70]` to `[50, 100]` ([`index.html#L36240-L36303`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L36240-L36303)).
- **Tile Label Update**: Renamed `"YOUR RECOVERY SCORE TODAY"` to **`"READINESS TODAY"`** ([`index.html#L40567`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L40567)).
- **Mobile Viewport Wrapper**: Added `<meta name="viewport">` and safe-area inset styling at the top of [`index.html`](https://github.com/EDataLogic/ilc-ui-20-12-2026/blob/main/index.html#L1).
