# Trees (79 nodes)

Generated from the knowledge store v2 seed (socialus-web #1559) on 2026-12-04. Read-only: do not edit here. The store replaces this folder when it is live (#1558).

## opportunity-tree

- **outcome** `outcome.more-towns-open-with-active-members`: More towns open with active members, approved
- **opportunity** `opportunity.i-want-socialus-in-my-town`: I want SocialUs in my town (parent `outcome.more-towns-open-with-active-members`), approved
- **solution** `solution.waitlist`: The waitlist (parent `opportunity.i-want-socialus-in-my-town`), built
- **opportunity** `opportunity.help-my-town-open-first`: Help my town open first (parent `outcome.more-towns-open-with-active-members`), idea
- **solution** `solution.search-open-everywhere`: Search open in every town (parent `opportunity.help-my-town-open-first`), idea
- **solution** `solution.friendly-town-race`: Friendly town race (parent `opportunity.help-my-town-open-first`), idea
- **solution** `solution.growth-leaderboard`: Who helped us grow (parent `opportunity.help-my-town-open-first`), idea
- **assumption-test** `assumption-test.don-walks-waitlist`: The PM walks the waitlist on his phone by December 4 (parent `solution.waitlist`), planned
- **outcome** `outcome.more-members-support-a-local-page`: More members support a locally owned Page each month, approved
- **opportunity** `opportunity.know-who-im-supporting`: I want to know who I'm supporting (parent `outcome.more-members-support-a-local-page`), approved
- **solution** `solution.know-your-page-owner`: The owner's card (parent `opportunity.know-who-im-supporting`), idea
- **assumption-test** `assumption-test.card-choice`: People pick a Page because of its owner's card (parent `solution.know-your-page-owner`), planned
- **solution** `solution.blue-dot`: The blue dot (parent `opportunity.know-who-im-supporting`), idea
- **assumption-test** `assumption-test.blue-dot-choice`: People pick a Page because of its blue dot (parent `solution.blue-dot`), planned
- **assumption-test** `assumption-test.survey-says-it-matters`: The survey says knowing the owner matters (parent `opportunity.know-who-im-supporting`), planned
- **solution** `solution.member-ai-assistant`: An AI assistant that can do anything a member can (parent `opportunity.technology-that-works-for-me`), idea
- **outcome** `outcome.local-money-comes-back`: Money spent locally comes back to where it was made, later
- **opportunity** `opportunity.my-spending-makes-my-place-better`: I want my spending to make my place better (parent `outcome.local-money-comes-back`), idea
- **solution** `solution.steer-purchases-to-local`: Steer local purchases toward local businesses (parent `opportunity.my-spending-makes-my-place-better`), idea
- **solution** `solution.community-dividend`: A community dividend (parent `opportunity.my-spending-makes-my-place-better`), idea
- **solution** `solution.business-chosen-give-back`: Businesses choose where their give-back goes (parent `opportunity.my-spending-makes-my-place-better`), idea
- **solution** `solution.direct-messaging`: Direct messaging, idea
- **solution** `solution.ownership-tips`: Ownership tips and warnings (parent `opportunity.know-who-im-supporting`), idea
- **solution** `solution.identity-badges`: Identity badges (parent `opportunity.know-who-im-supporting`), idea
- **solution** `solution.registration-check`: Check local with a business registration (parent `opportunity.know-who-im-supporting`), idea
- **solution** `solution.place-dashboard`: A place's page and dashboard (parent `opportunity.my-spending-makes-my-place-better`), idea
- **solution** `solution.fresh-or-stale`: Fresh or stale (parent `opportunity.know-who-im-supporting`), idea

## delivery

- **strategic-theme** `strategic-theme.opening-a-town`: Opening a town, ruled
- **epic** `epic.sacramento-opens`: Sacramento opens (parent `strategic-theme.opening-a-town`), ruled
- **feature** `feature.waitlist-join`: Join the waitlist (parent `epic.sacramento-opens`), built
- **strategic-theme** `strategic-theme.members-choose-local-pages`: Members choose locally owned Pages, approved
- **epic** `epic.know-your-page-owner`: Know your Page owner (parent `strategic-theme.members-choose-local-pages`), idea
- **feature** `feature.page-owner-card`: The Page owner's card (parent `epic.know-your-page-owner`), approved
- **feature** `feature.page-owner-clips`: The Page owner's own clips (parent `epic.know-your-page-owner`), approved

## delivery+story-map

- **story** `story.waitlist-four-screens`: Join in four or five screens (parent `feature.waitlist-join`), built
- **story** `story.waitlist-invite-by-email`: Invited by email when the market opens (parent `feature.waitlist-join`), planned
- **story** `story.owner-card-basics`: Add who I am (parent `feature.page-owner-card`), approved
- **story** `story.owner-card-answers`: Say why I do this (parent `feature.page-owner-card`), approved
- **story** `story.owner-pastes-clips`: Paste my clips (parent `feature.page-owner-clips`), approved
- **story** `story.vendor-email-asks-who-you-are`: The vendor email asks who you are (parent `feature.page-owner-card`), approved
- **story** `story.record-picks`: Record which Page was picked (parent `feature.page-owner-card`), approved

## story-map

- **story-map** `story-map.sacramento-opens`: Sacramento opens, live
- **activity** `activity.hear-about-it`: Hear about it (parent `story-map.sacramento-opens`), live
- **step** `step.get-an-email-from-socialus`: Get an email from SocialUs: what we're about, where to find us, why use us (parent `activity.hear-about-it`), live
- **step** `step.see-a-find-us-here-sticker`: See a "Find us here" sticker at a local business (parent `activity.hear-about-it`), live
- **activity** `activity.ask-the-front-door`: Ask the front door (parent `story-map.sacramento-opens`), live
- **step** `step.type-a-question-on-the-homepage`: Type a question into the homepage in plain words (parent `activity.ask-the-front-door`), live
- **activity** `activity.learn-what-its-for`: Learn what it's for (parent `story-map.sacramento-opens`), live
- **step** `step.tap-a-sample-prompt`: Tap a sample prompt that shows what SocialUs is for and how to use it (parent `activity.learn-what-its-for`), live
- **activity** `activity.find-out-if-my-town-is-open`: Find out if my town is open (parent `story-map.sacramento-opens`), live
- **step** `step.ask-is-my-town-open`: Ask "is my town open?" and get a straight answer (parent `activity.find-out-if-my-town-is-open`), live
- **activity** `activity.join`: Join (parent `story-map.sacramento-opens`), live
- **step** `step.sign-up-with-a-mobile-number`: Sign up with a mobile number (parent `activity.join`), live
- **release-slice** `release-slice.sacramento-beta`: Sacramento beta, January 6 (parent `story-map.sacramento-opens`), planned
- **release-slice** `release-slice.sacramento-january`: Sacramento, through January (parent `story-map.sacramento-opens`), planned
- **story-map** `story-map.back-someone-local`: Back someone local, approved
- **activity** `activity.wonder-whos-local`: Wonder who's local (parent `story-map.back-someone-local`), approved
- **step** `step.ask-who-i-can-support`: Ask who I can support, at home or where I'm visiting (parent `activity.wonder-whos-local`), approved
- **activity** `activity.meet-the-person`: Meet the person (parent `story-map.back-someone-local`), approved
- **step** `step.see-who-is-behind-a-page`: See who's behind a Page, in their own words (parent `activity.meet-the-person`), approved
- **step** `step.find-we-share-values`: See we share values (the blue dot) (parent `activity.meet-the-person`), approved
- **activity** `activity.choose-and-support`: Choose and support (parent `story-map.back-someone-local`), approved
- **step** `step.pick-a-page`: Pick a Page over similar ones (parent `activity.choose-and-support`), approved
- **step** `step.buy-join-or-attend`: Buy, join or attend (parent `activity.choose-and-support`), approved
- **activity** `activity.see-it-come-back`: See it come back (parent `story-map.back-someone-local`), approved
- **step** `step.see-where-give-back-goes`: See which community the give-back goes to (parent `activity.see-it-come-back`), approved
- **step** `step.see-a-place-improve`: See the place improve (parent `activity.see-it-come-back`), approved
- **release-slice** `release-slice.back-someone-local-first`: First slice, January 6 (parent `story-map.back-someone-local`), planned
- **story-map** `story-map.tell-my-story-as-a-page-owner`: Tell my story as a Page owner, approved
- **activity** `activity.get-started`: Get started (parent `story-map.tell-my-story-as-a-page-owner`), approved
- **step** `step.get-asked-who-i-am`: Get asked who I am (parent `activity.get-started`), approved
- **activity** `activity.tell-my-story`: Tell my story (parent `story-map.tell-my-story-as-a-page-owner`), approved
- **step** `step.write-my-card`: Write my card (parent `activity.tell-my-story`), approved
- **step** `step.bring-your-own-clips`: Bring my own Instagram, TikTok or YouTube clips onto my Page (parent `activity.tell-my-story`), approved
- **step** `step.keep-telling-the-story`: Keep telling the story (parent `activity.tell-my-story`), approved
- **release-slice** `release-slice.owner-card-and-clips`: The owner's card and clips (parent `story-map.tell-my-story-as-a-page-owner`), planned

## None

- **outcome** `outcome.more-people-join-for-what-we-stand-for`: More people join because of what SocialUs stands for, approved
- **opportunity** `opportunity.technology-that-works-for-me`: I want technology that works for me, not one that replaces me (parent `outcome.more-people-join-for-what-we-stand-for`), approved
- **solution** `solution.what-if-campaign`: The "What if..." campaign (parent `opportunity.technology-that-works-for-me`), idea

