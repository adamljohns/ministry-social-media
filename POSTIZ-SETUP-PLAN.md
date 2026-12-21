# Postiz Setup Plan

Version 0.1, December 20, 2026.

**To Max:** Adam has chosen Postiz, the free self-hosted social media scheduler, in place of Buffer. Please set it up on his MacBook Pro by following this plan, so that Claude, Hermes and the OpenClaw agents can draft and schedule posts for every brand from one place. You may hand single steps to other OpenClaw agents. Read [SOCIAL-MEDIA-PLAYBOOK.md](SOCIAL-MEDIA-PLAYBOOK.md) in the same repository first: its rules still apply.

**Nothing in this plan has been done yet.** Start each phase only on Adam's yes, and tell Adam when a step is his. This repository is public: never write a password, token, API key, app secret or email address into it. Secrets go in Adam's password manager and in the Postiz settings file on the Mac only.

Who does each step:

- **Adam:** anything that signs in as him, creates an account, accepts a platform's terms, or verifies a business. Only he can do these.
- **Max:** installs, settings files and checks on the Mac, after Adam's yes.

Source for the steps: the Postiz documentation at docs.postiz.com, read December 20, 2026. Where the docs did not answer a question, the step says **CHECK**.

---

## Phase 0: Decisions before starting (Adam)

1. Which web address Postiz will live at. Suggested: a subdomain of a domain already on Cloudflare, such as `social.` plus one of the ministry domains. **OPEN**
2. Which brands go in first. Suggested order: ministry (Telegram, Instagram, YouTube), then Bow & Arrow (Facebook Page), then Nimble Station once the company gives its written OK.
3. Whether X is worth paying for. X's developer access may not include posting for free. Suggested: keep X by hand for now. **OPEN**

## Phase 1: Postiz running on the Mac, private (Max, after Adam's yes)

1. Install Docker Desktop for Mac (Apple Silicon). It is free for personal use and small businesses. In its settings, turn on **Start Docker Desktop when you sign in**.
2. Keep the Mac awake: System Settings > Battery > Options, turn on **Prevent automatic sleeping on power adapter when the display is off**. Scheduled posts only go out while the Mac is on and awake.
3. Get the official Postiz Docker Compose files:
   ```bash
   git clone https://github.com/gitroomhq/postiz-docker-compose
   ```
   Keep this folder outside any public repository, because its settings file will hold secrets.
4. In the settings (the `postiz.env` file or the compose file), set at least:
   - `JWT_SECRET` to a long random string (store a copy in the password manager).
   - `FRONTEND_URL`, `MAIN_URL` and `NEXT_PUBLIC_BACKEND_URL` to `http://localhost:4007` and `http://localhost:4007/api` for now. They change to the public address in Phase 2.
   - `STORAGE_PROVIDER` to `local` (uploads stay on the Mac).
5. Start it from that folder:
   ```bash
   docker compose up -d
   ```
6. Open `http://localhost:4007` on the Mac. Adam creates his own Postiz account there (Adam's step: it is a new account).
7. Turn off sign-ups for anyone else: set `DISABLE_REGISTRATION=true`, then `docker compose down` and `docker compose up -d`.

Postiz uses about 2 to 8 GB of memory with its database, Redis and Temporal. The MacBook Pro can carry that alongside the fleet.

## Phase 2: A public address (Max sets up, Adam approves)

Social platforms need a fixed address to send you back to after you sign in, and Claude Duet can only reach Postiz at a public address. Postiz's sign-in also needs HTTPS when you open it from anywhere but the Mac itself.

1. Create a free Cloudflare Tunnel from the Mac to Postiz, on the address chosen in Phase 0, with HTTPS.
2. Change `FRONTEND_URL`, `MAIN_URL` and `NEXT_PUBLIC_BACKEND_URL` to the public address (the backend usually at `/api` on the same address). Leave `NOT_SECURED` unset. Restart.
3. Confirm Adam can sign in from his phone.
4. **CHECK** with Adam: whether to put Cloudflare Access (free) in front of the web pages for an extra sign-in. If so, leave the Postiz MCP path open, because agents reach it with an API key and cannot pass the extra sign-in.

From here, every platform's redirect address follows one pattern: the public address, then `/integrations/social/`, then the platform's name, for example `/integrations/social/youtube`.

## Phase 3: Telegram (Adam creates the bot, Max wires it)

1. Adam makes a **new** bot with @BotFather for Postiz only. Do not reuse a bot the OpenClaw fleet already runs: Telegram lets only one program read a bot at a time, and the two would knock each other off.
2. In BotFather, turn **Group Privacy** off for that bot.
3. Add the bot as an admin to the ministry channel @USMCMinistries (and later the C5iSR channel, if Adam wants Postiz to post there instead of the fleet bot).
4. Max sets `TELEGRAM_BOT_NAME` (the bot's username without the @) and `TELEGRAM_TOKEN` in the settings and restarts.
5. Connect the channel in Postiz.

## Phase 4: Facebook Pages and Instagram (Adam's steps, approvals can take weeks)

1. Adam creates an app at Meta for Developers under his business portfolio. On "Add use cases", choose **Other**. One app serves both Facebook and Instagram.
2. Add **Facebook Login for Business**.
3. Add the redirect addresses for `facebook` and `instagram` (and `instagram-standalone` if used).
4. Request advanced access for the posting permissions Postiz lists (pages and Instagram publishing, insights, comments). Postiz's docs say advanced access is not needed for personal use only, but the app must be switched to **Live**, or followers see posts without their pictures.
5. Business verification is needed for a public app. **CHECK** whether Adam's own-use app needs it.
6. Max puts `FACEBOOK_APP_ID` and `FACEBOOK_APP_SECRET` (and `INSTAGRAM_APP_ID` and `INSTAGRAM_APP_SECRET` for standalone) in the settings and restarts.
7. Instagram: the ministry account `alj4000bc31oct1517sep78` must be a professional account. Either link it to a ministry Facebook Page (the Facebook option) or use the standalone option and add it as an Instagram Tester until approval comes. **OPEN:** whether the ministry has, or wants, a Facebook Page.
8. Connect each Page and Instagram account in Postiz.

## Phase 5: YouTube (Adam's steps)

1. Adam creates a Google Cloud project, signed in as the Google account that owns @USMC_Ministries.
2. Turn on YouTube Data API v3, YouTube Analytics API and YouTube Reporting API.
3. Set up the OAuth consent screen as External, add himself as a test user, and create an OAuth client of type **Web application** with the `youtube` redirect address.
4. Max sets `YOUTUBE_CLIENT_ID` and `YOUTUBE_CLIENT_SECRET` and restarts.
5. If the channel is a Brand account, follow Postiz's extra steps for Brand accounts and wait at least 5 hours before connecting.
6. **CHECK:** Google sign-ins for apps left in testing usually expire after about 7 days. If the connection keeps dropping weekly, move the app to production (it will show an "unverified app" warning to Adam, which is fine for his own use).

## Phase 6: LinkedIn (optional, Adam's steps)

LinkedIn stays hand-posted unless Adam wants it in Postiz. If he does: create a LinkedIn developer app, complete LinkedIn's app verification, add **Share on LinkedIn**, **Sign in with LinkedIn using OpenID Connect** and request the **Advertising API** (Postiz needs it to keep the sign-in alive), add the `linkedin` and `linkedin-page` redirect addresses, and give Max `LINKEDIN_CLIENT_ID` and `LINKEDIN_CLIENT_SECRET`.

## Phase 7: Keep brands apart and hook up the agents (Max)

1. **CHECK:** whether Postiz lets one person own several organizations, each with its own API key. If yes, make one per brand (ministry, Nimble Station, C5iSR, Bow & Arrow, personal), so each agent's key reaches only its own brand. If not, use one organization and rely on the playbook's lane rules.
2. In Postiz, open **Settings > Developers** and create the API key(s). Store each in the password manager.
3. Give each agent only its own brand's key:
   - Chaplain Chuck and Preacher John: ministry.
   - Andrew Carnegie: Nimble Station and C5iSR.
   - Sally Mae: Bow & Arrow.
   - Hermes: **OPEN** (suggested: read-only checks and approval alerts to Adam).
4. Agents can reach Postiz three ways: the MCP server (streamable HTTP at the public address, `/mcp/` plus the key, or the key as a Bearer header), the Postiz CLI, or the REST API. Max picks whichever OpenClaw handles best. Postiz's **Developers** page builds the exact MCP settings for each client.
5. If Adam wants Claude Duet to draft for him in Postiz, he adds the same MCP address as a custom connector in Claude Duet. Claude still asks Adam before any post goes public.
6. Test: an agent saves one **draft** (not a scheduled post) for its brand. Adam checks it shows up in Postiz under the right brand. Nothing goes public in testing.

## Phase 8: Keep it healthy (Max)

1. Back up the Postiz database every night (a `pg_dump` of the Postiz Postgres container, run by a LaunchAgent) and the uploads folder, to a place outside the Mac.
2. Before any Postiz update, read its release notes. Updates from before version 2.12.0 need a Temporal migration first.
3. Once a week, check that each connected channel still shows as connected, and tell Adam if one needs him to sign in again.
4. Keep the personal Buffer as a backup until Postiz has posted reliably for two weeks, then Adam decides whether to disconnect it.

## What needs Adam's yes, in one place

- Starting each phase.
- Every new account, developer app, business verification and platform terms (Adam does these himself).
- Making Postiz reachable from the internet (Phase 2).
- Any paid plan, including X.
- Every public post, as the playbook says.

## Open items

1. The web address for Postiz.
2. Whether to pay for X or keep it by hand.
3. Whether the ministry has, or wants, a Facebook Page.
4. Whether to add LinkedIn.
5. Whether to add Cloudflare Access in front of Postiz.
6. Hermes's role.

## Change log

- 0.1 (December 20, 2026): first plan, after Adam chose to plan Postiz.
