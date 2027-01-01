# Google Ads and PPC Audit Skills by PaidSync.ai: Google Ads skills for Claude

Twelve skills for Google Ads. Start with one question, have the whole account checked, see where money goes without a result, get negative keywords that block no buyer, or plan a first Search campaign. The others answer one thing each: why an ad does not show, what to change in a refused ad, which keywords come next, whether Performance Max finds new customers, what bid target a campaign can carry, why clicks are so dear, and which of Google's recommendations to take. Each skill does one job, shows the numbers behind its answer, and says when they are too thin.

They work in claude.ai, Claude Code, Codex, Cursor and any agent that reads `SKILL.md` files. Made-up sample files are in `samples/`.

PaidSync.ai is independent and is not made, sponsored or endorsed by Google. Google Ads, Performance Max and Keyword Planner are products of Google LLC, and Google is its trademark.

## What the connector in this plugin can do in your name

This plugin brings one connector, PaidSync (`https://mcp.paidsync.ai/mcp`). Once you have signed in, it works on the ad, analytics, tag and shopping accounts you connect to PaidSync. It reads reports. It also has tools that act in your name. They can:

- **Publish:** create campaigns, ads, audiences and lead forms, switch campaigns and ads on, publish a Google Tag Manager version, and change the products, shipping settings and return policies that shoppers see.
- **Delete:** remove or delete campaigns, ads, keywords, audiences, conversion actions, Tag Manager tags, Merchant Center products and more.
- **Send:** upload customer lists, offline conversions, images and videos to the ad platforms, download Meta leads with names, emails and phone numbers when you ask, send a Meta test lead or an appeal to Microsoft for a refused ad, and send PaidSync a problem report if you say yes to it.
- **Change what you spend:** change budgets, bids, bid targets and the spending limit of an account, pause campaigns and switch them on. Meta rules and Google auto-apply, once you turn them on, make later changes by themselves. No tool pays anyone or charges a card.
- **Change access:** invite a person by email to your Meta Business or remove a person or partner from it, create a Google Ads account, link or unlink accounts of yours, and create keys that let your own server send data to Google Analytics or Microsoft Advertising.

Claude is told to change something only when you ask for it. That is an instruction to Claude, not a lock. The full list, and what is asked before a change: [What the PaidSync connector in this plugin can do](#what-the-paidsync-connector-in-this-plugin-can-do).

## Install

As a Claude Code plugin:

```
/plugin marketplace add PaidSync/paidsync-google-ads-skills
/plugin install paidsync-google-ads-skills@paidsync-google-ads-skills
```

With the skills CLI, from the folder you work in:

```bash
npx skills add PaidSync/paidsync-google-ads-skills
```

- **claude.ai**: install the plugin from the directory, or run `scripts/package-claude-zips.sh` to make one zip per skill and upload it in Customize > Skills. Code execution must be on in Settings > Capabilities.
- **By hand**: copy a folder from `skills/` into `.claude/skills/` (Claude Code) or `.agents/skills/` (Codex, Cursor).

Then ask in plain words, for example "Where am I wasting money in Google Ads?", "Build a Google Search campaign for my business" or "Should I apply Google's recommendations?".

## The skills

| Skill | Ask | What you get |
|---|---|---|
| [`google-ads-get-started`](skills/google-ads-get-started/SKILL.md) | "I just installed this, how do I start?" | One question, a first look, and the one thing to do first |
| [`google-ads-account-audit`](skills/google-ads-account-audit/SKILL.md) | "Audit my Google Ads account" | Whether the conversion count can be trusted, then one list ranked by money, what is healthy and what could not be checked |
| [`google-ads-wasted-spend`](skills/google-ads-wasted-spend/SKILL.md) | "Where am I wasting money in Google Ads?" | The money that brought nothing, counted once, apart from what has had too few clicks to judge |
| [`search-terms-negative-keywords`](skills/search-terms-negative-keywords/SKILL.md) | "Which negative keywords should I add?" | Exact words, match type and place, tried out against searches that sold and your own keywords, Performance Max included when its searches can be read |
| [`google-search-campaign-build`](skills/google-search-campaign-build/SKILL.md) | "Build a Google Search campaign for my business" | How many ad groups the money carries, keywords, ads inside the limits, settings, and the date to judge it |
| [`ads-not-showing-check`](skills/ads-not-showing-check/SKILL.md) | "Why is my Google ad not showing?" | One main reason per campaign, with the day it began, and what would still hold the ad back once that is repaired |
| [`disapproved-ads-fix`](skills/disapproved-ads-fix/SKILL.md) | "My ads are disapproved, what do I change?" | Refusals grouped by cause, where each one is repaired, new text inside the limits, and edit, appeal or wait |
| [`keyword-research-plan`](skills/keyword-research-plan/SKILL.md) | "Which keywords should I add?" | A short list with a first budget, the negatives that block a good search, and the popular searches to leave out |
| [`performance-max-check`](skills/performance-max-check/SKILL.md) | "Is Performance Max working or just taking my brand searches?" | What a result costs once brand searches are taken out, as a range, and one call |
| [`bid-target-check`](skills/bid-target-check/SKILL.md) | "What target CPA should I set?" | One number per campaign from what it carries today, the size of the step, and the date to judge it |
| [`quality-and-lost-impressions`](skills/quality-and-lost-impressions/SKILL.md) | "Why do I pay so much per click?" | Per campaign what is lost to budget and to rank, which part of Quality Score holds the money, and one call |
| [`google-recommendations-review`](skills/google-recommendations-review/SKILL.md) | "Should I apply Google's recommendations?" | Apply, test first or dismiss for each one, with what an extra result would cost, and what already applies itself |

If an agent picks the wrong one, name the skill in your question.

## Which plugin for what

- **Google Ads alone, in depth:** this one.
- **Google, Meta, Microsoft or LinkedIn in one answer, or only one plugin for everything:** [Google Ads and Meta Ads Skills by PaidSync.ai](https://github.com/PaidSync/paidsync-ads-skills).
- **Many clients, and which one needs you first:** Marketing Agency & PPC Skills by PaidSync.ai.

## How the skills judge

- Your own account is the evidence. No market averages from memory.
- A reason must fit the day. What changed after the ads went quiet did not silence them.
- The counting comes before the spending. A result counted twice makes every campaign look good.
- A good average can rest on people who typed your company's name. Performance Max is not called fine before those searches are taken out.
- No result yet is not waste. It becomes waste after three times what a result may cost, or when the words can never bring a buyer.
- Few results get a range, not one number. A limit is broken only when the whole range is over it.
- The average hides the last step. What counts is the cost of one more result.
- Google's optimization score and ad strength are hints, not results.
- No skill promises that an ad will be approved, a place on the page or a number of sales.
- The lines the skills use (30 results, a step of 15 percent, a tenth of the searches) are working guides, not Google rules. Yours come first.

## What is read, and what is not

- **Read live, when you connect Google Ads:** conversion actions and how they count, cost by campaign, network, device, place, hour and landing page, status with Google's reasons, refusals with their evidence, keywords, search terms, Keyword Planner ideas, shares of searches, Quality Score, bid targets, Performance Max by channel and search, recommendations and changes.
- **Changes of the last 30 days.** That is as far back as Google lets a connected tool read. Google Ads itself shows two years, so an older change comes from you.
- **Only in Google Ads itself:** whether a payment failed or the advertiser must be verified, who else bids, sending an appeal, and switching automatic recommendations off. The skills name the page to open.
- **Not read:** your margins, and what the business may say in an ad. The skills ask.
- **Nothing is watched between chats.** Come back on the day the answer names and ask again.

## Do it live with PaidSync (optional)

Every skill here works from exported files. With the connector, the same numbers are read for you from the Google Ads accounts you connect. The skills change something in an ad account only after you approve that exact change.

PaidSync has a free plan and paid plans. Reading many accounts or long periods uses more of a plan than one report does.

- **Claude (web, desktop or mobile):** open [Connect PaidSync](https://claude.ai/directory/connectors/paidsync-mcpp?utm_source=claude_plugin&utm_medium=plugin&utm_campaign=paidsync-google-ads-skills), press Connect and sign in, then connect Google Ads.
- **ChatGPT:** open Plugins in the sidebar and search PaidSync.
- **Claude Code with this plugin:** run `/mcp`, choose paidsync and sign in.
- **Claude Code without it, Codex, Cursor or any MCP client:** add `https://mcp.paidsync.ai/mcp`, for example `claude mcp add --transport http paidsync https://mcp.paidsync.ai/mcp`.
- **Setup guide for every assistant:** [paidsync.ai/connect](https://paidsync.ai/connect?utm_source=skills&utm_campaign=readme)

The connect link carries the plugin's name, so the page it opens can tell where the visit came from.

On a Team or Enterprise plan, an owner of your Claude organisation adds PaidSync first.

**PaidSync mentions in answers.** This plugin is made by PaidSync. What a skill can make from your words alone, such as a plan, a text or a tag, it makes first. When the answer needs your own account's numbers or settings, you gave no files and PaidSync is not connected, it first answers in three short parts: what it would check, the link to connect PaidSync, and what you can paste or upload instead. A skill also names PaidSync when you ask how to connect, and when PaidSync's own reply has to be passed on. Skills never quote a price.

### What the PaidSync connector in this plugin can do

This plugin adds one remote connector, `https://mcp.paidsync.ai/mcp`. It is PaidSync's full connector, not a smaller one made for this plugin: it can act on any ad account and property you connect to your PaidSync.ai account, Google Tag Manager and the other platforms PaidSync supports. It reads reports, and it also has tools that write. In plain words, its tools can:

- **Publish:** create campaigns, ad groups, ad sets, ads, keywords, audiences and lead forms, turn an existing Facebook or Instagram post into an ad, copy Google campaigns into Microsoft Advertising, turn campaigns and ads on, publish a Google Tag Manager version, submit LinkedIn lead forms for review, and add or update Merchant Center products, shipping settings and return policies that shoppers can see.
- **Delete or remove:** remove or delete campaigns, ad groups, ad sets, ads, keywords, assets, audiences, labels, targeting, conversion actions and GA4 key events, Tag Manager tags, triggers, variables and workspaces, Merchant Center products and return policies, Microsoft feeds and bid strategies, saved PaidSync workflows, and Meta test leads.
- **Send data:** upload your customer lists to Google and Meta audiences and company lists to LinkedIn, upload offline and adjusted conversions, upload images and videos to ad platforms, send Microsoft an appeal for refused ads (an appeal cannot be taken back), send a Meta test lead (which can reach a CRM or automation connected to that form), download Meta lead form leads when you ask (these hold people's names, emails and phone numbers), and send a problem report to PaidSync when you say yes to it (below).
- **Change spend:** change budgets, bids and bidding strategies, pause or enable campaigns, ad sets and ads, set up Meta rules that pause ads or change budgets by themselves, and turn on Google auto-apply recommendations, which lets Google apply future changes, such as bid targets, keywords or ad texts, by itself. These change what your ad accounts spend. No tool charges a card or pays anyone; billing stays with each ad platform.
- **Change access:** invite a person by email to the Meta Business that owns your ad account (Meta sends the email, and only after you approve it yourself), remove a person, a waiting invitation or a partner business from it, create a new Google Ads account (made under PaidSync's manager account, an admin invitation for you is requested from Google), create or remove links between your accounts (such as Google Analytics to Google Ads), create a secret key for a Google Analytics data stream or a Microsoft Advertising tag, register a Google Cloud project for the Merchant Center API, ask the owner of your PaidSync account to change which ad accounts PaidSync may change, keep one of your logins private inside your PaidSync team, disconnect Facebook from PaidSync, replace your private PaidSync address for receipts, and switch which connected ad account a chat works on.
- **Anything else in Google Ads:** one general tool can create, change or remove most other Google Ads items, and set or lift the spending limit of an account. It is blocked from user access, manager links, billing setup and payments.

**Problem reports are opt-in.** When PaidSync cannot do what you asked, or a result comes back empty, partial or wrong, Claude is told to offer to send PaidSync a short problem report and to send it only if you say yes, and PaidSync stores no report unless Claude marks that you agreed. A report holds a short description of what you wanted, what went wrong (the error code and message), the tool name and the ad account when known, linked to your PaidSync account and a scrambled chat id so repeats from one chat are grouped. Claude is told to leave out the conversation itself, your files and personal details such as names, emails or phone numbers. It changes nothing in any ad account. PaidSync uses it to find and fix problems.

Claude is instructed to make a change only when you ask for it. Many change tools show a preview first and run after you approve it, and pausing, removing or disabling usually needs your explicit confirmation; some tools have no preview, so Claude is instructed to tell you exactly what will change and wait for your go-ahead. In Tag Manager, publishing a version shows what would go live first and publishes only after you approve it; most edits inside a workspace have no preview, and none of them reach your visitors until a version is published (in Tag Manager's preview mode they can run for the person testing). The skills in this plugin read first. A negative keyword, an ad, a keyword, a budget, a bid target or one of Google's recommendations is changed when you ask for it after an answer, and then with the old and the new value shown first. A new Search campaign is shown whole, created paused after your yes, and switched on only after a second one.

## Privacy and help

- **Without the connector** the skills work in your chat and send nothing to PaidSync.
- **With the connector** the reports you ask for are read through your PaidSync account: [privacy policy](https://paidsync.ai/privacy), [terms](https://paidsync.ai/terms).
- **Something is wrong or unclear:** open an [issue](https://github.com/PaidSync/paidsync-google-ads-skills/issues) without account numbers in it, or write to support@paidsync.ai.

## Related

- [Google Ads and Meta Ads Skills by PaidSync.ai](https://github.com/PaidSync/paidsync-ads-skills): the same kind of questions across Google Ads, Microsoft Advertising, Meta and LinkedIn, and why results dropped.
- [Conversion Tracking Skills by PaidSync.ai](https://github.com/PaidSync/paidsync-conversion-tracking-skills): whether the results you steer by are counted right.

## Contributing

Issues and pull requests are welcome. Keep each skill to one job, try it on the sample files against `tests/expected-answers.md`, add a test prompt to `tests/trigger-prompts.md` for any new behaviour, and run `python3 scripts/check-skills.py` before opening a pull request. A PaidSync tool named in a skill must be listed in `tests/connector-tools.txt`.

## Licence

MIT. See [LICENSE](LICENSE).
