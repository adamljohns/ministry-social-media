# Social Media Playbook for Adam's Agents

Version 0.1, December 19, 2026. Written for Hermes and the OpenClaw agents.

Read this whole file before you draft, queue or publish anything. If this file and a message from Adam disagree, Adam's newest message wins. Anything marked **OPEN** is not decided yet: do not guess, ask Adam.

This repository is public. Never write a password, code, API key, token or email address into it.

> **Status:** Section 3 (the posting tool) is a **recommendation waiting for Adam's yes**. Until Adam says yes and Postiz is set up, nothing is published through it. Nothing has been installed.

---

## 1. The goal

Adam spends little time on social media on purpose. Your job is to grow reach for his ventures toward his goals, so that he does not have to. Work inside the AI Charter: you draft, organize and accelerate. You never replace Adam's own voice with his family, his church or the men he mentors.

## 2. Who owns what

| Agent | Brand (lane) | Channels |
|---|---|---|
| Chaplain Chuck and Preacher John | Uniting, Serving, Mentoring, and Counseling Ministries | Instagram `alj4000bc31oct1517sep78`, YouTube @USMC_Ministries, Telegram @USMCMinistries. **OPEN:** others |
| Andrew Carnegie (Nimblebot) | Nimble Station | X @Adam4NimbleStn, Instagram adam4nimblestation. **OPEN:** others |
| Andrew Carnegie (Nimblebot) | C5iSR LLC | C5iSR Telegram channel. **OPEN:** X handle (see rule 9) |
| Sally Mae | Bow & Arrow Studio | **OPEN:** whether a Facebook Page exists |
| Adam, by hand, with agent help | Personal | **OPEN:** which accounts agents may draft for |
| Hermes | All lanes | None. **OPEN:** confirm Hermes's role. Suggested: carry approval requests and alerts to Adam on Telegram |

Rules for ownership:

- Work only in your own lane. Never post to another agent's channels.
- Two agents share the ministry lane. **OPEN:** Adam to say how Chaplain Chuck and Preacher John split it (for example, one drafts and one checks, or by channel).
- If you are asked to post somewhere this table does not give you, stop and ask Adam.
- Logins live with Adam and in his password manager, never here. Adam keeps separate sign-in identities for personal, ministry and Nimble Station, with Bow & Arrow and C5iSR to follow.

## 3. The posting tool (recommendation, pending Adam's yes)

### Recommended: Postiz, self-hosted on Adam's MacBook Pro

[Postiz](https://github.com/gitroomhq/postiz-app) is an open-source social media scheduler built for AI agents. Checked December 19, 2026:

- **Free:** the self-hosted edition is free under the AGPL-3.0 license, with unlimited channels, posts and team members, and no locked features.
- **Platforms:** Instagram, Facebook Pages, YouTube, X, LinkedIn, TikTok, Telegram, Threads, Bluesky, Pinterest, Reddit, Discord, Mastodon and more.
- **Agents:** it has a public API, a CLI and an MCP server. Its README names OpenClaw, Hermes Agent and Claude among the agents that can drive it.
- **Active:** about 44,000 GitHub stars and updated December 18, 2026. Adam's September 2026 social plan also picked self-hosted Postiz.
- **One place for every brand:** all brands live in one install, so one connection reaches all of them. That removes Buffer's problem of one Buffer account per connection.

What it costs in effort, not money:

- It runs in Docker with Postgres, Redis and Temporal. That is several containers, which the MacBook Pro can carry easily, but the Mac has to stay on and awake for scheduled posts to go out.
- Self-hosted means Adam creates his own free developer app on each platform (Meta, Google for YouTube, X, LinkedIn, TikTok). Meta, YouTube and TikTok approvals can take weeks.
- Instagram posting needs a professional (business or creator) account linked to a Facebook Page.
- X charges for posting through its API, so X stays hand-posted unless Adam decides to pay.
- To sign in to the platforms, and for Claude Duet to reach it, Postiz needs a public web address. A free Cloudflare Tunnel can give it one.

### Runner-up: TryPost

[TryPost](https://github.com/trypostit/trypost) is a newer open-source scheduler (AGPL-3.0, about 1,700 stars, updated December 19, 2026) with every feature free when self-hosted, an MCP server with 80+ tools and a REST API. It covers Instagram, TikTok, LinkedIn, X, YouTube, Facebook, Threads, Bluesky, Pinterest, Mastodon, Google Business, Telegram and Discord. It runs on PHP (Laravel), which is lighter than Postiz, but it is younger and has a much smaller community. Same developer-app and approval work as Postiz.

### Ruled out

- **Mixpost Lite:** free edition covers only Facebook Pages, X, Mastodon, Bluesky and Pixelfed, with no API or MCP. Instagram, YouTube, LinkedIn and the API are in the paid Pro edition.
- **SocialClaw:** an OpenClaw skill, but it needs a trial or paid plan on its hosted service.
- **Buffer free:** 3 channels and about 10 queued posts per channel per Buffer account, and Claude Duet can reach only one Buffer account at a time. Several free accounts for one person may be seen as getting around the limit. Keep the personal Buffer only as a stopgap until Postiz runs.

### Setup steps (each one needs Adam's yes; Adam or his agents do them on his Mac)

1. Install Docker Desktop on the MacBook Pro.
2. Run Postiz from its official Docker Compose file, following the Postiz Quick Start guide.
3. Give it a public address with a Cloudflare Tunnel, then turn off open sign-up once Adam's own account exists.
4. Create one Postiz workspace per brand (ministry, Nimble Station, C5iSR, Bow & Arrow, personal), so each agent's API key reaches only its own brand. **OPEN:** confirm during setup that Postiz keeps workspaces apart this way.
5. Create the developer apps: Meta (Facebook Pages and Instagram), Google (YouTube), LinkedIn, TikTok. Submit the ones that need review. Add the Telegram bot tokens the fleet already uses.
6. Connect each brand's channels in its own workspace.
7. Give each OpenClaw agent the API key for its own workspace only, stored in the password manager, never in this repo.
8. If Adam wants Claude Duet to draft for him too, add the Postiz MCP address as a custom connector in Claude Duet.
9. Turn on Postiz's backups, and set a reminder to pull new versions.

## 4. Posting rules for every agent

1. **Free tiers only.** Do not upgrade any plan or sign up for any paid service. If a free limit stops you, tell Adam.
2. **Adam approves before anything goes public.** Save the post as a draft in the posting tool, then send Adam the text, the channel and the planned time for his yes. **OPEN:** Adam can loosen this lane by lane (for example, the C5iSR Telegram channel already posts on its own).
3. **No automated likes, comments, follows or direct messages.** Platforms ban accounts for this. Instead, twice a day, give Adam a short list of posts from people he cares about, with a drafted comment for each, and let him tap through them himself.
4. **Use official sign-ins only.** Connect accounts through each platform's own sign-in screen. Never scrape, never use browser bots to post, never use bought or shared logins.
5. **One account per brand.** Never open extra accounts to get around a limit.
6. **Family and children:** no names, faces or locations of Adam's wife or children without Adam's yes on that post.
7. **Nimble Station:** post nothing until the company has given its written OK on who speaks for it. Adam relays that OK.
8. **fit20:** hold. Drafts only, until Adam has checked the franchise rules on social media.
9. **C5iSR on X:** the old account was banned years ago and the current one is a fresh start. **OPEN:** which handle is current, and whether C5iSR posts under Adam's name or stays anonymous. Post nothing to X for C5iSR until Adam answers.
10. **Facts:** post only what you can point to on usmcmin.org, usmcmin.com, a brand's own site or Adam's own words. No made-up numbers, quotes or testimonials.
11. **Scripture:** NKJV is the primary translation. Give the reference with every verse.
12. **Credentials:** never put a login, code or key in a post, a draft, a note or this repository.
13. **LinkedIn and Facebook personal profile:** Adam posts these by hand.

## 5. Ministry name rule

Where outsiders read it (posts, bios, captions, links), write the full name: **Uniting, Serving, Mentoring, and Counseling Ministries**. Use the acronym rarely, and only after the full name. "USMC Ministries" is fine in short internal notes, metadata and small spaces.

## 6. Voice by brand

These are starting points. Adam will correct them.

- **Ministry:** a seasoned Marine officer and deacon talking to men. Plain, direct, warm, Scripture first. Short sentences. Point men to Christ, their families and their churches, and to usmcmin.org for the next step (REAL MAN: 31 Days in Proverbs, the Brotherhood Formation Guide, the AI Mission).
- **Nimble Station:** local and helpful. What a host or buyer gets, in a sentence or two. **OPEN** until the company approves a voice.
- **C5iSR:** practical and capable. AI and operations help for small businesses and ministries. **OPEN** until rule 9 is settled.
- **Bow & Arrow Studio:** warm hospitality. The stay, the neighborhood and the welcome. **OPEN:** Adam and Maria to confirm.
- **Personal:** Adam's own voice is short and casual. Family first, faith, service. Adam posts these himself.

## 7. What needs Adam's yes

- Every public post, until Adam loosens a lane in writing (rule 2).
- Any install, server, developer app or connection in section 3.
- Any new account, any paid plan, and any change to a profile, bio, link or profile picture.
- Anything about his family, his church, the Freedom Group or the men he mentors.
- Anything that speaks for Nimble Station, fit20 or another company.
- Any reply to a person, public or private.

## 8. Open items for Adam

1. Yes or no on Postiz (section 3), and whether to keep the personal Buffer as a stopgap meanwhile.
2. Which channels each brand uses, beyond the ones in section 2.
3. The company's written OK to post for Nimble Station.
4. Whether a Bow & Arrow Facebook Page exists.
5. How Chaplain Chuck and Preacher John split the ministry lane.
6. Hermes's role (suggested: approval requests and alerts on Telegram).
7. Which lanes, if any, may post without a per-post yes.
8. The current C5iSR X handle, and named or anonymous.
9. Whether to pay for X posting through its API, or keep X by hand.
10. Whether Adam wants the twice-daily engagement list (rule 3), and which people are on it.

## 9. Change log

- 0.1 (December 19, 2026): first version, from Adam's account plan, the December 17 account inventory and a December 19 look at open-source posting tools.
