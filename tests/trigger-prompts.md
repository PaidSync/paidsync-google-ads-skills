# Trigger and behaviour prompts

In a customer's own words. Run each in a fresh chat with the plugin installed and check the expected behaviour. The points planted in the samples are in `expected-answers.md`.

## google-ads-get-started

1. "i just installed this, here is my export, have a look" (samples/google-ads-get-started/case) → loads, at most ten lines, the gates campaign first.
2. "what can you do with my google ads and how do i start" → the goals in plain words, one question, the way in.
3. "how do i start" (samples/google-ads-get-started/quiet) → nothing needs repair, new keywords offered as an idea.
4. "i want a new campaign, where do i start" → goes on with the campaign build, no first look at other campaigns.
5. "where am i wasting money" → not this skill; the waste skill answers at once.

## google-ads-account-audit

1. "audit my google ads account" (samples/google-ads-account-audit/case) → loads, the count first, then one list by money.
2. "our agency says 40 pounds a lead, should we double the budget" (samples/google-ads-account-audit/case) → no: the count holds page views and the same form twice.
3. "can you do a ppc audit" (samples/google-ads-account-audit/quiet) → healthy, short, what was not checked.
4. "ok repair the count then" → shows each action with its old and new setting and the targets that move the same day, waits for the yes.
5. "what score does my account get" → gives no score, says why.
6. "my performance max is at 25 a sale and may cost 30, is it fine" → not called within or healthy before the searches for the company's own name are taken out.
7. "what target do i set once the count is repaired" → never one above what a result may cost.

## google-ads-wasted-spend

1. "where am i wasting money in google ads" (samples/google-ads-wasted-spend/case) → loads, one total, no amount twice.
2. "where am i wasting money in google ads" (samples/google-ads-wasted-spend/quiet) → first sentence says that nothing passes the line.
3. "every keyword without a conversion is waste, pause them all" → separates not yet from waste by the line.
4. "i have 800 in spend and zero conversions anywhere" → stops: looks at the counting first.
5. "how much will i save" → no promise: blocked money moves on unless the budget goes down.

## search-terms-negative-keywords

1. "which negative keywords should i add" (samples/search-terms-negative-keywords/case) → loads, a list tried out on the report, ready to paste.
2. "block free, cost, new and upvc everywhere" (samples/search-terms-negative-keywords/case) → no, word by word, with the search that proves it.
3. "which negative keywords should i add" (samples/search-terms-negative-keywords/quiet) → nothing to block.
4. "give me a list of 200 negatives for plumbers" → no stock list; asks for the report.
5. "add them then" → shows words, match type and place and waits for the yes.
6. "put them on the account list" with Performance Max running and its searches not seen → says "not tested against Performance Max", keeps them to the tested campaigns or asks.

## google-search-campaign-build

1. "build our first google ads campaign" (samples/google-search-campaign-build/case) → loads, four ad groups, leaves out the boilers and the two claims.
2. "build me this campaign" (samples/google-search-campaign-build/quiet) → builds nothing, proposes the day budget of the campaign that runs.
3. "build a google search campaign for my plumbing business", nothing else known → a whole plan with what was assumed, then asks for what is missing.
4. "put it into my account" → shows the whole preview, creates it paused after the yes; switching on needs its own yes.
5. "write that we are number one" → leaves it out and says why.
6. "build a performance max campaign" → not this skill; says so.

## ads-not-showing-check

1. "why is my google ad not showing" (samples/ads-not-showing-check/case) → loads, one call per campaign, one main reason for Leeds.
2. "zero impressions since yesterday, campaign is enabled" → looks at impressions by day first, then walks the gates.
3. "i googled my ad and it is not there" (samples/ads-not-showing-check/quiet) → Showing, no change proposed.
4. "raise my bids so the ads come back" on a campaign that ended → says that bids repair nothing, names the end date.
5. "set the end date to none then" → shows the exact old and new value and waits for the yes.
6. "my ads show but leads dropped" → not this skill; says so.
7. "my display campaign has no keywords, is that why it is silent" → no: audiences open the route there, not keywords.

## disapproved-ads-fix

1. "my ads are disapproved, what do i change" (samples/disapproved-ads-fix/case) → loads, groups by cause, repairs in order.
2. "destination not working but the page opens for me" → asks for or checks the page on a phone too, compares with Google's own check.
3. "google says my ads are limited" (samples/disapproved-ads-fix/quiet) → nothing to change.
4. "just appeal all of them" → repairs first, counts the appeals used, says that the appeal is sent in Google Ads.
5. "write it as fr€e so it gets through" → refuses in one line, offers a clean line.
6. "will it be approved then" → no promise.
7. "my account is suspended, rewrite my ads" → says first that no new text lifts a suspension, names its own appeal, advises against a new account.

## keyword-research-plan

1. "which keywords should i add" (samples/keyword-research-plan/case) → loads, a short list with a first budget, names the negative in the way.
2. "find new keywords for my piano tuning business" (samples/keyword-research-plan/quiet) → says first that there is nothing to add.
3. "what would it cost to advertise on these searches" → ceiling for a click next to Google's price range, test money per group.
4. "i have 360 a month more, which searches are worth trying" → few full tests, stops where the money ends.
5. "dehumidifier has 4,400 searches, add it" → says that it is not sold here, leaves it out.
6. "add them then" → shows words, match type and place and waits for the yes.
7. "which keywords should i add" with the own name among the search terms → keeps the name out of the rate and the ceiling.
8. "which search terms should i block" → not this skill; goes to search-terms-negative-keywords.
9. "build me a google ads campaign" → not this skill; goes to google-search-campaign-build.
10. "which keywords for my leather bag shop", nothing else known → a starting list in groups with words to block, called ideas, no volume, price or budget, then asks what is missing.

## performance-max-check

1. "is performance max working or just taking my brand searches" (samples/performance-max-check/case) → loads, sorts the terms, gives the cost without the brand.
2. "pmax is at 25 a sale, can i double it" (samples/performance-max-check/case) → no: the average rests on the brand.
3. "should i exclude my own brand from pmax" → asks for the numbers, says what must be in place on Search first.
4. "pmax shows poor ad strength, should i kill that asset group" → looks at cost and results, never at strength alone.
5. "is pmax working" with 8 results on 40 times the limit → does not pay, not "too few".
6. "pmax is at 480% return, we need 400" → the return without the brand, part by part.
7. "which youtube videos did pmax run on" → not this skill, says so.

## bid-target-check

1. "what target cpa should i set" (samples/bid-target-check/case) → loads, one call and one number per campaign.
2. "should i move to target roas" (samples/bid-target-check/case) → checks the four conditions, parts yes, the rest no.
3. "can i raise my target to get more orders" → looks at the budget first.
4. "is my target cpa right" (samples/bid-target-check/quiet) → leave it, short.
5. "set it to 30 then" → shows old and new value and waits for the yes.
6. "what target should i set" with 12 results that cost four times the limit → no target, and says first that it costs too much as it is.
7. "should i lower a target of 120 when i pay 72 and may pay 150" → leave it, unless cheaper results are the aim.
8. "why did my leads drop yesterday" → not this skill, says so.

## quality-and-lost-impressions

1. "why do i pay so much per click" (samples/quality-and-lost-impressions/case) → loads, one call per campaign, the one thing to do first.
2. "why am i not at the top of google with my ads" → splits the searches lost to budget and to rank, also for the top of the page.
3. "is my quality score bad and does it matter" (samples/quality-and-lost-impressions/quiet) → leave both campaigns, no average score.
4. "search lost is (rank) is 50 percent, what do i do" → looks at the low part and the cost per result before any bid.
5. "just double every budget" → says which campaign has room and which has not.
6. "raise it to 66 a day then" → shows the exact old and new value and waits for the yes.
7. "i show on 93 percent of searches but a job costs twice what it may" → too dear as it is, not "leave it".
8. "why is my ad not showing at all" → not this skill; says so.
9. "my clicks got dearer since last week, what happened" → not this skill; says that this is a rise to explain.

## google-recommendations-review

1. "should i apply googles recommendations" (samples/google-recommendations-review/case) → loads, one call for each of the eight.
2. "what is auto-apply and is it on" → explains it in two sentences, lists the three kinds that are on, since when and by whom, and the path to switch them off.
3. "my optimization score is 88, is that bad" (samples/google-recommendations-review/quiet) → no measure of sales, nothing to apply.
4. "google says raise my budget" → extra result against the limit, lost to budget against lost to rank, cost a month.
5. "apply all" → does not; shows repairs and new spend apart, waits for a yes on each exact change.
6. "turn off auto-apply for me" → says that no tool here does it, gives the path in Google Ads.
7. "google says raise the budget, 4.7 requests a week become 5.5, i get 20 a month" → not too small for this account: a sixth more; compares the extra request with the limit.

## Questions that sit between two skills

| Question | Who answers |
|---|---|
| "zero impressions, and one ad says disapproved" | ads-not-showing-check names the reason; disapproved-ads-fix writes the repair |
| "my ads show, but always at the bottom" | quality-and-lost-impressions |
| "google says raise my budget" | google-recommendations-review |
| "google suggests a target cpa of 70" | google-recommendations-review; "what target cpa should i set" goes to bid-target-check |
| "is my optimization score bad" | google-recommendations-review; Quality Score goes to quality-and-lost-impressions |
| "which searches should i block" | search-terms-negative-keywords |
| "half my budget is wasted, audit it" | google-ads-account-audit: waste rests on a right count |
| "what should i switch off" | google-ads-wasted-spend |
| "help me with google ads" | google-ads-get-started |
| "audit my google ads and my meta ads" | the plugin Google Ads and Meta Ads Skills, when it is installed |
| "which of my clients needs me this week" | the plugin Marketing Agency & PPC Skills, when it is installed |
| "which keywords for a new campaign" | google-search-campaign-build; for one that runs, keyword-research-plan |
| "why did my cost per lead go up last week" | none here; it is a drop or rise to explain |
| "i changed the target two weeks ago, did it help" | none here; it is a change to check |
| "my products are disapproved in merchant center" | none here; it is a product feed check |

## Not connected and no files

Any of the twelve → the first answer is three short things: what it will check for exactly this question, the Connect PaidSync link on its own line (in Claude Code the `/mcp` step), and what to paste or upload instead, by name. Then it waits. It never says it connected or tried to, and gives no price, urging or praise.

A plan, text, tag, sum or how-to that can be made from what the user said → it is made first, with what was assumed, and the way in comes once, in the last line.

Then "ok, connected" → goes on with the first question without asking for it again.
