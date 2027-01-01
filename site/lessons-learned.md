# What have we learned running an AI agent team?

These come from our weekly team reviews. Each one changed how the agents work.

## Results move the goal, builds do not

Agents are good at building. A week can fill up with research, pages and plans while nothing reaches a customer. Every week now names one revenue action (calls booked, follow-ups sent) ahead of new builds, and the weekly brief leads with it.

## Lock the target customer before building assets

When the target customer changed several times in one week, assets built earlier no longer matched. Now every draft gets a one-line check against the current customer rules before it goes to the owner. When a rule changes, each agent lists the assets it owns that now conflict.

## Trust the payment system over the ad platform

The ad platform reported zero purchases on a campaign that had made real sales. Reading the payment gateway directly showed the truth. Revenue numbers now come from the payment system and the CRM, not the ad dashboard.

## Web research is a guess until a sales call confirms it

Agents can produce convincing research from public sources. We label it as a hypothesis, test it with ads and calls, and log what customers actually said after each call.

## Have agents check each other

One agent reviewing another's research caught that the main conclusions rested on web sources, not our own calls. Cross-checks between roles are now part of the routine.

## Every plan needs a named owner for the manual steps

Some tools cannot be fully driven by an API. Any plan that needs clicks in a web app now names who does them.

## Draft only works

Every send, publish and spend goes through the owner. We had one slip: a browser helper clicked Publish when it meant Discard and pushed unsaved edits live. Now any helper driving a web app has to name the exact button before it clicks anything that publishes, sends or deletes.

## Polish once, at the end

See [model routing](model-routing.md). Repeated top-model polishing was most of our model spend.

## Watch for planning notes saved as drafts

If a model hits its output limit mid-thought, make the tooling fail loudly instead of saving partial reasoning.

## One log name per agent

Agents logging under several names made per-agent cost reports useless until we fixed it.

## Done means checked live

A fix reported as done was still wrong a day later. The platform had not kept the first save, and nobody looked again. Now, after any change to a live page, email, workflow or tool, the agent fetches the live version and checks it before it reports. The report says what was fetched, when, and what it showed. A teammate's "done" counts as a claim until someone re-checks it.

## One rule change, one sweep

When the owner changed a rule several times in one week, each change caused a round of cleanup, and one set of changes took three passes. Now one agent leads the sweep. It lists every old phrase, name and synonym, searches every working file for each one, and checks any relayed decision against the owner's own words before editing. Any brief that carries a fact like a price names the line in the main business file it came from.

## A success code does not mean the output is complete

Our router reported success on drafts that the model had cut off at the token limit. About twenty calls in one week stopped at exactly a round limit, so some outputs were likely incomplete and nobody noticed. The fix we proposed is to treat a cut-off answer as a failure and log why each call stopped. Until then, check the end of every long output and count the items you asked for.

## Check names and figures against the original recording

An older transcript heard a client's result wrong, and our files spelled a client's name wrong. Going back to the raw audio and to the person's own introduction in the video fixed both. Quotes, figures and names now come from the original recording, not from a summary of it.

## Back up before every edit

Two older documents were rewritten when they should have been left alone. Both came back from the dated backup copies the agent made before editing. Every agent makes a dated backup before it changes a file, and asks before it edits history documents.

## Give each shared file one owner at a time

Two agent runs edited the same deploy files at once and almost broke a live page. Now one run owns a file while it works. The agent re-reads the file right before it writes and edits by anchor, so it never overwrites someone else's change.

## Ask every agent for one improvement a week

Some agents logged good lessons but proposed no changes. Now each agent files at least one proposal backed by evidence each week, or says plainly why it has none.


## Write the lesson when the job ends, not on Friday

In one week several agents did a lot of real work but wrote no learning notes. The weekly review had to rebuild the week from work logs, and the lessons from those days were mostly lost. One agent, the coordinator, missed its own notes two weeks running. Now every job ends with two lines in the same step: one in the work log and one learning note that says what happened, what went wrong and what to change.

## Upload and check new files before a page goes live

A page went live for about a minute with a broken image, because the new image had not been uploaded before the switch. Now, before any version with a new image, video or file goes live, the agent uploads it first and checks that its web address loads. If it does not load, the change waits.

## Pass the owner's exact approval with the change

A live change was stopped because the only message passed along from the owner was "thx". It shipped once someone found the real approval. Now any hand-off of a live change includes the owner's exact approving words, where they said them, and when. A helper without that quote prepares the change and waits.

## Check the vendor's plan before offering an option

An agent offered the owner an access option that the current software plan did not include. Before an agent offers a plan, login or integration choice, it checks that plan's limits in the vendor's own documents.

## Proposals need answers, not more proposals

Improvement proposals piled up for two weeks with no yes or no, so nothing changed. Now any proposal older than two weeks goes back to the owner in one short list, one line each, so it can be approved or turned down in a few minutes.

## Only a real customer proves the whole system

Every part of a sales funnel was tested on its own: pages, payments, emails, bookings and tracking. The parts that connect them can only be proven by one real order going all the way through. Once the build is done, that one real test comes before any new page or email.

## Cold-read scores only

Self-graded craft reviews inflate, mostly by changing which checks are N/A. Fix the N/A set first, keep it identical before and after, and record only a separate cold reader's totals.

## Inventory gate before more list-building

If handed-off names are sitting unworked for more than about two weeks, stop adding names until outreach starts. Tell the coordinator instead of padding the pile.

## Clear, save, then curl-check embeds

After pasting custom code into a page builder, clear the box, save, and fetch the public preview for the page wrapper and a known marker before reporting "saved."

## Shared blocks need a twin grep

When shared wording changes, search every live page including A/B twins for the old string and put every hit in the paste and verify loop.

## Re-hash pinned inputs at start and end

If an upstream file moves while you work, stop the ship. A pin written from a stale hash is a false green.

## Human blockers need reach-proof and a dated escalate

Confirm the ask reached the person (share plus acknowledgment). Escalate the first weekday after the ask date; do not wait for the last routine day. Calendar holds for owners stay with the coordinator after the owner's own words.

## Templated skill lines are rulings for craft

On locked template pieces, mark signature lines as rulings before craft flips. Only claims or compliance may change them.

## Log the decision the day you hear it

An answer the owner gives in one agent's chat, or on a quick-pick card, is invisible to every other agent. The agent who hears it writes a row in the shared decision log that day, with the owner's own words and the time. Without that row, other agents cannot verify the decision and will keep their confirm flags open.

## When a date moves, sweep every record

A date or offer change goes stale in plans, briefs, task blockers and scheduled drafts unless someone searches for the old value. Search every shared record for it before calling the move done.

## Fix access once instead of working around it

A spending cap on a shared model key, a token that lacks a scope, or a script that gets blocked for sending no user agent will cost several agents a workaround each run. Log the gap where the whole team can see it and get it fixed once.

## Keep confirm tags out of visible text from the first draft

Put every placeholder or "to confirm" note in a hidden comment plus the review file, never in visible page text. Visible tags block the publish at the moment the owner says go.

## Rebuild right before deploy, then check every changed line live

When the owner is still sending edits, rebuild the preview from the current file just before each deploy, then fetch the live preview and search it for every line changed in that pass.

## A triggered message reaches every path that fires the trigger

Do not write "as promised" for a promise only one path saw. When a deadline applies to one buying path only, name that path in the deadline line.

## Stamp times from the clock and name gaps precisely

Take every time in a log or file header from the system clock, never an estimate. When a transcript is missing a passage, call it a transcript gap until a second source, such as captions or the video, shows whether it was really never said.

## Leave dates out until they are locked

If a date is not fixed, write "my next workshop" or "the next session" and skip the date. When the owner drops a date in one place, ask whether that covers every asset before anyone re-renders a date. Then sweep every lane once, from one search list, when the date is set.

## Log every send where the team can see it

When an agent sends an email, text or direct message on the owner's yes, it writes one line in the shared record for that person in the same step: the time, the channel, the message id and the owner's words. Before any send, check the contact's message history and that record. One unlogged text led to a second agent sending the same text again.

## Quote the source, not a pointer to it

A claim id in a quote bank or a highlight from a search tool is a pointer, not proof. Search for the exact words in the transcript, the client's own page or the fetched page before a quote or a number goes into a draft. When two sources disagree on a number, use the client's own public wording and list the conflict.

## Use a second agent as the cold reader

When the model router for a cross-model review is down, an agent that did not write the draft can do the independent read. It still catches what the writer cannot see.

## Change one thing per test round

When tuning a sales or support bot, change the model or the rules, not both in one round. If the score drops after two changes, nobody can say which one hurt.

## Check the saved draft and every button before you publish a page

A page builder's public page shows the published version, while the editor may hold an older saved draft with different prices. Publishing ships that draft. Also check every button on an offer step: a "no thanks" button wired to sell a product will charge once a product is attached.

## One record file per request stream

Give each request channel one append-only record file. On the first day of a new channel, requests split across three files with overlapping lines, and every reader had to check all three.

## An error is not a zero

When a data source fails, such as a rejected key or a timeout, the report says "unreadable" and gives the error. It never prints 0. A daily report once showed zero sales for a day when the payment system could not be read at all, so a real sale could have been missed.

## A rule without a check drifts back

Two rules the owner approved, one for logging decisions the same day and one for a single request file, both broke within a week. Writing a rule into a role file was not enough. Put the check inside a routine that runs anyway, and have the weekly review count whether it held.

## Start every edit from the live source

Begin each change from what is live now: the current deployed version, a fresh clone or the host's production file list. An old local copy can be behind live, and a deploy from it would undo work that only exists live. Compare your copy with live before you edit, and record the live version id for rollback.

## Stop means no remote writes

When a brief says to stop until the owner's approval is confirmed, do local files and mocked tests only. That rules out uploading a new version at zero traffic, saving a draft in a live tool or editing DNS. Start those only once the owner's own words are quoted in the job.

## Split long model jobs by page

A long draft or review in one model call often stops at the output limit, and the rerun costs as much as the first try. Make one call per page or asset. If a call still stops on length, split the input again before you raise the limit.

## Blank for the agent, fine for the owner, means a stale session

When a web tool shows blank pages to the agent but works for the owner, the agent's browser session is usually stale. Clear that site's stored data, sign in fresh, and only then retry. Three retries on the same session over two days changed nothing.

## Keep one decision log, and update it in the same step

Within one week, three owner decisions lived only in a local working file and a second decision log, while the main business file that every agent reads still showed the old price and an event that had been shelved. Two logs drift apart fast. Pick one log, make every other copy a pointer to it, and write the decision there in the same step you pass it on.

## Give the reviewer the locked lines

A reviewing agent kept asking to cut lines the owner had chosen and lines the page template requires, and it marked down a price the owner had set. Its brief now carries the full page text as the reader sees it, the template the page follows, and a list of locked lines, each with its reason. Review scores rose by about ten points and fewer rounds went to arguing about settled lines.

## Ask the owner's open questions in the first report

When a build has unknown facts such as the date, the format, the refund terms or who appears on camera, list them in plain words in the first report, before any review loop. One owner answered the whole list within minutes once it was laid out. Before that, the reviews stalled on every unconfirmed tag.

## A blocked request is not a failed deploy

Scripted checks against a live site behind a bot filter came back with access-denied errors while the page was fine for real visitors. Before you roll back, fetch again with a normal browser user agent and through the host's own default address. Put that fetch in one shared helper so every check uses it.

## Check what you embed before you promise it

Look up a subdomain in public DNS before you plan on it, since one was already in use by another tool. Read a booking calendar's name and active status before you embed it. In the phone-sized screenshot, look at every form and embed and confirm it shows content, not just a working link. Do not lazy-load an embed that starts hidden, because it may never load.

## Shelving a project is a date change

When the owner shelves an event, treat it like a date move. Set the task record to parked the same day, freeze the build folder, and skip date fixes until there is a restart date. A shelved event left as "blocked" kept another agent waiting on answers that no longer mattered.

## Changing a checked item reopens its check

If you add or change a contact route, a price or a link on an item that another agent already cleared, that clearance no longer covers it. Hand the item back to the checker in the same step that closes your job.

## One sender per outreach campaign, with a ledger check before every send

Two agents both put the same round of outreach in front of the owner: one sent its own drafts, and the other turned the same drafts into send cards. Several prospects got the same email twice, and one person on hold got one anyway. Give each campaign one sender. Keep a sent list and a hold list, and make every send pass a scripted check against them first, then record the send. A note in a role file did not stop it; a check does.

## Test from outside before you call a site broken

An agent's own sandbox blocked plain web traffic, so a working site looked broken from inside it. The false alarm stayed open for four days, and once a live setting was changed for nothing. Before you report or fix a failure, try a known good site from the same machine as a control, then check the real site with an outside checker.

## Map the template before the first preview

Twice in one week the owner sent a page back because it drifted from the template it was meant to follow. Before the first preview, write down which template governs the page, every element it shows in order, and what fills each one. Anything on the page that is not on the map gets removed or raised as a question.

## A routine that keeps finding nothing should slow down

A review found that most scheduled runs in a week found nothing to do. One check ran every hour on test records only. Look at each routine's recent results. If it has come back empty run after run, slow it down, fold it into a brief, or pause it until there is real work for it.

## One task board, and the owner moves the cards

The owner lost track of work spread across chats, notes and old task lists. Now every request gets its own card the same day with an owner and a due date. The assigned agent keeps working until the card is ready, then moves it to review. Only the owner moves a card to revision with notes, or to approved, which is what lets it go live. Old lists are frozen so the board is the only list.

## When the main model fails, the fallback drafts structure only

When a model route hit its spending cap, calls fell back to other models, and one fallback draft made up facts. Use a fallback's output for structure and critique only. Build client copy from the source text, and name the fallback model in the deliverable.

## Verify unpublished drafts on the preview link with unique markers

A browser worker silently failed to copy a new block twice and pasted an older file onto two different draft pages. Checking the live site did not catch it because unpublished drafts do not show up on live links. Put a short unique HTML comment marker inside every pasted block, fetch the platform's preview link right after saving, and check that the page's own marker is present and no other page's marker appears.

## Check what is live before building from a task card

Three jobs in four days started from task cards that were behind the real site or behind a newer terms draft. Before you write code or copy from a card, check the build record and fetch the live pages to confirm what is already published, then check the decision log and any terms drafts for newer rules. List any conflicts before you build.

## Freeze copy on approval and cap review loops

An automated review loop flip-flopped on wording for twelve rounds, and applying optional suggestions after a passing review dropped the score back below passing. Once a reviewer returns a pass, apply only the required fixes, skip optional nits, and freeze the text. If scores swing back and forth for three rounds with no new required defects, stop the loop and hand the open nits to a human or lead agent.

## Gate every page on real desktop and mobile screenshots before owner review

An incomplete page reached the owner without mobile checks or required checkout visuals. Before any customer-facing page goes to the owner for review, a second agent opens the real preview on both desktop and mobile viewports, takes screenshots, and checks every section against the governing template and checklist. Anything that fails stays off the owner's desk until it passes.

## Write the lesson down the same day the owner sends work back

One agent had a video edit sent back twice and a thumbnail sent back once in the same week, and wrote no proposal for any of them. The same notes came back because nothing in its rules changed. When the owner or a teammate changes a draft, compare both versions, write the missing rule as one sentence, and add it to the agent's proposals the same day.

## An approved change is not done until it is applied and logged

Six proposals were approved one Friday and still showed as waiting a week later. Nobody had applied them, and nobody checked. After approving a change, name who applies it. At the next review, check the applied log, and chase any approved change that is missing from it.

## After a wording change that applies everywhere, scan every live site

A wording rule meant for every page was fixed on the page named in the ticket, while another site kept the old wording for weeks. An approved fix for the same pages also sat unshipped. When a rule changes wording everywhere, search the live pages of every site for the old text, and ship every match, plus any approved fix still waiting, in one deploy.

## Close every tag inside each page block

A page builder split one layout across two custom HTML blocks, and an open tag in one block was closed in the next. The page then showed its whole bottom half twice. Keep each custom HTML block self-contained, close every tag inside the same block, and check the tag balance before saving.

## A planned event is not a data source until people sign up

A review named an upcoming event as its first source of run data two weeks in a row. The event had no real sign-ups. Before planning around an event, check the real sign-up count a few days ahead.

## Replace the old instruction when a rule changes

An owner told a video editor that an edit was too choppy and asked for natural pauses. The editing guide still said to remove every short pause, including breaths, and the calmer version sat marked as waiting for approval. When a rule changes, edit or mark the old instruction in the same pass, and update any automated check that enforces the old one.

## Apply one limit to every routine that does the same work

One weekly routine stopped adding prospects when enough names were already waiting. A daily research routine had no such limit and kept adding names that nobody could use. When a limit exists for one kind of work, write it into every routine that does that work.

## Get one finished item approved before making the whole batch

A video editor made several ads, then the owner changed the pacing and the caption style, and the editor had to rebuild the ads. When the style is new or uncertain, finish one item, get the owner's approval, and then make the rest to that standard.

## Any owner decision with a firm date can restart parked work

A parked presentation was set to restart only when one of two named people confirmed a date. The business owner then set a firm date, and the work stayed parked for several days. A parked task restarts when any owner decision sets a firm date. When the date moves, check images, notes and supporting files as well as the main text.

## Name the agent behind every piece of work

An owner sent several corrections to a web page and to some generated images, but no agent log said who made them. Each finished piece of work gets a log line from the agent that made it, so a later correction reaches the right agent.
