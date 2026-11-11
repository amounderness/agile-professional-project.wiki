This is our proposed build plan. The first version should let someone ask one question in a browser, find the right passage in a saved page and see a short answer with the source. We can work on each part separately, then try the whole thing together. See the [product requirements](https://github.com/amounderness/agile-professional-project/wiki/Product-Requirements) for what we need to check.

## What happens when someone asks a question?

1. **Read the question.** A small Python web app takes the text from a labelled box. An empty question gets a short prompt to enter one. The main page works with a keyboard and on a phone-sized screen.
2. **Handle requests for human help.** If the question is about a difficult personal situation, show the support route and wording agreed with the tutor. The app handles this response directly and gives signposting without personal advice.
3. **Find a passage.** Search local text saved from approved public pages. Start with keyword matching. Each passage keeps its page title, exact URL and snapshot date. If the search finds nothing useful, say we couldn’t find an answer in the saved pages.
4. **Write an answer from the passage.** Give a free or local model the question and the passages it needs. Ask it for a short answer and which passage supports it, or an explicit “no answer”. A passage can match the topic and still lack the answer. If the model reports insufficient evidence or refers to a passage it wasn’t given, show the no-answer message.
5. **Show the answer and source.** The app looks up the URL from the saved passage record. The browser shows the answer and a link with the page title. If the model is unavailable, show a clear message and the agreed fallback. For example, show the matching passage as an excerpt with its link, or switch to a tested backup model.

We’ll check that answers actually match their sources with fictional test questions. Looking up a valid link is only one part of that check.

## What we’ll implement

| Part | First version | What it hands over | Requirements |
| --- | --- | --- | --- |
| **Web page** | One page with a question box, submit button and space for the result. Start with an agreed sample response so we can build the screen early. | Sends the question and shows the returned text and source. | R3 |
| **Saved pages** | Load a small local file. Split each saved page into short passages at headings or paragraph breaks. Use one clearly fictional sample page until the tutor confirms URLs and storage. | Passages with an ID, text, title, URL and date saved. | R1 |
| **Search and comparison** | Rank passages by keyword match. A no-match result is allowed. Use the best passage alone as the keyword baseline and reuse the same search to find evidence for the assistant. | The best passage for the baseline and relevant passages for the answer step. | R1, R4, D3 |
| **Answer and support** | Start with example output, then connect the chosen model through one setting. Route the agreed support cases to a fixed response. Keep keys in the environment if a provider needs them. | One result with a status, short message and source link when there is one. | R2, R4–R7 |

**Starting setup.** Use a simple Python web app, one HTML template and local files. Flask is one option if the team is comfortable with it. Agree a Python version and a command everyone can run. Keep the fictional sample and setup instructions in Git. Agree where the dated approved snapshots go before collecting them, given the repository’s visibility. Save one copy per approved page early, with a few seconds between requests. The app uses those saved files when someone asks a question.

**A possible file layout.** `app.py` connects the parts and serves `templates/index.html`. `sources.py` loads and splits the saved pages, `search.py` finds passages, and `answers.py` handles the model and response. Start with one sample file and two checks. Put the run command in the README so any teammate can try it.

## Build it in this order

1. **Agree one shared example.** Use a fictional page that says “The welcome desk is in the ground-floor foyer.” Ask “Where’s the welcome desk?” and expect that answer with the sample page link. Then ask “What time does the welcome desk open?” and expect a no-answer message. Write these down so everyone builds against the same example.
2. **Build the four pieces in parallel.** The screen and answer parts can use example data while the loader and search are being built. Give each piece a small first step and an observable check.
3. **Join the pieces at the 18 November check-in.** Connect local file → search → answer → browser. A teammate should be able to start it from a fresh checkout using the instructions. Try both example questions through the actual browser path.
4. **Show the whole flow on 25 November.** Use an approved page if it’s available. Label fixture data or example output clearly when it’s still in use. Agree what’s missing before the next demo.
5. **Get ready by 2 December.** Connect the model and approved pages where ready, check the agreed human support route, and try the main flow on a phone and with a keyboard. Rehearse for the provisional **9 December** formative. Use the feedback to choose what to improve next.

## How we’ll test and show it

| Try this | What we should see |
| --- | --- |
| A question answered by an approved page, then the same question worded differently | A correct short answer with a link to the specific page. |
| A related question that the passage doesn’t answer | A clear no-answer response, even though search found a passage about the right topic. |
| A fictional question needing human support | The agreed signpost without personal advice. |
| Stop the model or simulate a timeout | A clear message and the agreed fallback. |
| Submit by keyboard and try on a narrow screen | Labelled input, visible focus, readable result and a source link you can open. |

For the final comparison, use the same fixed set of fictional questions and page snapshots for both systems. Include the client’s questions and expected answers plus some the team writes. Agree what counts as correct before scoring. Record the expected answer, both results and what went wrong for each miss. Report **correct out of total** for each system. Track citation quality and support routing separately. Keep a working backup video and try the final demo on the university network.

## What to settle in the lab

- **With the tutor:** confirm the first approved pages, how far to follow links, a first question and expected answer, the wording for human support, and the formative date.
- **With the team:** agree the shared example and one way to run it, choose a small first task each, book the first integration session, and pick one private place for source approval notes, feedback and availability. Record the main decisions and any AI tools used as you go.

[Product requirements](https://github.com/amounderness/agile-professional-project/wiki/Product-Requirements) · [Candidate source list](https://github.com/amounderness/agile-professional-project/wiki/Start-Here#pages-to-start-with) · [Sprint 1 tasks](https://github.com/amounderness/agile-professional-project/wiki/Start-Here#sprint-1--get-one-question-working)
