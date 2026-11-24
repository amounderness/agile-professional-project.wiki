This page explains the proposed product structure and the stages of development. The numbered outcomes are recorded in [Product Requirements](https://github.com/amounderness/agile-professional-project/wiki/Product-Requirements). Current tasks, owners and progress belong in Team Planning.

## Where we are

As of **24 November 2026**, the shared repository contains the README and four Markdown snapshots of the support pages. The repository, wiki and Project are shared with the team.

The next priorities are to finalise the initial stories and checks, prepare usable source text and connect a small question-to-answer flow.

## What the product does

A student enters a question. The program searches saved university information, passes relevant text to a language model and displays an answer with the source.

If the saved information cannot answer the question, the assistant explains that. Questions involving distress or difficult personal situations receive the agreed human-support signposting.

## Prepare the source material

Use the four saved support-page snapshots as the starting set.

1. Read the local Markdown files.
2. Prepare the useful service information, keeping the original snapshots available.
3. Split the text into passages using headings or paragraph breaks.
4. Keep the page title, original URL and capture date with each passage.
5. Check dated event information before using it in an answer.

Related public pages can be added when we agree they are useful to the scope. The running assistant answers from the saved material.

## Handle a question

1. **Read the input.** Accept the question and handle an empty input with a prompt.
2. **Check for human-support cases.** Use the agreed response for the situations covered by our support checks.
3. **Retrieve evidence.** Find relevant passages and allow an empty result when there is no useful match.
4. **Generate an answer.** Give the question and retrieved passages to the chosen model. Ask it to answer from that evidence or acknowledge that the information is missing.
5. **Attach the source.** Use the URL stored with the passage to display the source link.
6. **Handle model failure.** Show a clear message and the agreed fallback if the model is unavailable.

A passage can match the topic without containing the answer. We need to test that the assistant recognises this and avoids filling the gap with a guess.

## Main parts of the program

| Part | What it does | Requirements |
| --- | --- | --- |
| Input and interface | Accepts a question and displays the answer, source or support message. | R3 |
| Source loading and splitting | Reads the saved files and creates passages with source metadata. | R1 |
| Search | Finds passages relevant to the question. | R1, R4 |
| Answer generation | Sends the question and evidence to the model and handles the response. | R2, R4, R6, R7 |
| Human-support response | Displays the agreed signposting for relevant situations. | R5 |
| Evaluation | Runs common questions through the assistant and keyword-only search and records the results. | D3 |

The same search can provide evidence for the assistant and return its best passage directly for the keyword baseline.

## Initial implementation choices

The main product code will use Python `.py` files. A first attempt can use console input or a local web page. The assessed version needs an accessible desktop and mobile browser interface.

Passages can initially be stored in a Python list, a local file or SQLite. The chosen model can run locally or be reached through an API. Keep the model replaceable through one setting and any credentials outside the repository.

A possible file layout is:

```text
app.py                 Connects the parts and handles input
sources.py             Loads and splits saved pages
search.py              Retrieves relevant passages
answers.py             Handles the model and response
templates/index.html   Displays the browser interface
data/                  Holds the agreed source files
```

Choose the tools after trying a small example. Record the Python version, dependencies and run command so another teammate can start the program.

## Development stages

| Stage | Intended outcome |
| --- | --- |
| Establish the foundations | Agree the first user stories, scenarios, source set and checks. |
| Build the first working flow | Load saved text, retrieve a passage and return an answer with its source. |
| Review the prototype work | Identify what works, choose the shared direction and agree the next improvements. |
| Improve and evaluate | Expand agreed coverage, improve accessibility and compare results with keyword search. |
| Prepare the assessed version | Check setup, fix important failures, record a backup demonstration and prepare the submission. |

The [sprint overview](https://github.com/amounderness/agile-professional-project/wiki/Start-Here#sprint-overview) gives the delivery dates. Issues hold the detailed work for each stage.

## Checks to build around

| Situation | Expected behaviour |
| --- | --- |
| The pages contain the answer | Give an accurate answer with the specific source. |
| The question is phrased differently | Retrieve relevant evidence and preserve the correct meaning. |
| A related passage lacks the requested detail | Explain that the information cannot answer the question. |
| The question needs human support | Show the agreed signpost without personal advice. |
| The input is empty | Prompt the person to enter a question. |
| The model is unavailable | Give a clear message and the agreed fallback. |
| Someone uses a keyboard or phone | Keep the question, result and source link usable. |

Record the expected answer, actual result, source and any problem found. Use fictional questions and keep testing within the module and with the tutor.

## Evaluation and delivery

For the final evaluation, use the same fixed questions and saved pages for the assistant and keyword-only search. Include the tutor’s questions and expected answers, plus questions written by the team.

Agree how to judge correctness before scoring. Record correct out of total for each system and include the comparison in the presentation. Track source errors and support-response failures as well.

Our internal checkpoint is **9 December**. We aim to have something to demonstrate, a chosen development direction, clear next contributions and current documentation.

Before the assessed presentation, try the product on the university network and record a working backup video. Team submission is **17 March 2027 at 4 pm / 16:00**, followed by the assessed lab demonstration in the week beginning **22 March**.

## Keeping the plan current

Record decisions and feedback in the project logs. Turn agreed actions into issues with owners, sprint assignments and completion checks. Update this page when the product structure or development approach changes.

[Product Requirements](https://github.com/amounderness/agile-professional-project/wiki/Product-Requirements) · [Start Here](https://github.com/amounderness/agile-professional-project/wiki/Start-Here)
