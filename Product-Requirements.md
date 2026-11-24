## Vision and product goal

**Vision.** Help students find and check university support information, including information about STAR.

**Product goal.** A student can ask a plain-language question in a browser and receive an accurate answer based on saved university information, with a link to its source. When the information cannot answer the question, the assistant acknowledges that. When someone needs human help, it provides the agreed signposting.

## Current scope

The starting source set covers Student Support, Disability and Inclusive Support, STAR, and Mental Health and Wellbeing. Dated Markdown snapshots of these pages are already in the repository.

- [Student Support](https://www.lancashire.ac.uk/support)
- [Disability and Inclusive Support](https://www.lancashire.ac.uk/support/disability)
- [STAR programme](https://www.lancashire.ac.uk/support/star-programme)
- [Mental Health and Wellbeing](https://www.lancashire.ac.uk/support/wellbeing)

Related public pages are optional extensions. Agree additions based on the questions we want to cover and the time available.

## User needs

These summarise the product needs. The agreed stories and scenarios should connect each need to a situation and an observable result.

| User need | Related requirements |
| --- | --- |
| Ask about university support and verify the answer against its source. | R1, R2 |
| Use the question-and-answer flow on a phone or with a keyboard. | R3 |
| Recognise when the saved information cannot answer a question. | R4 |
| Find human support for a difficult personal situation. | R5 |

## Product requirements

The following requirements come from the assessment brief. The checks describe how we can demonstrate them.

| ID | Requirement | How we’ll check it |
| --- | --- | --- |
| **R1** | Use dated local copies of the agreed public university pages. Keep the snapshots in shared Git and use saved text when answering questions. Collect approved additions once, with a few seconds between requests. | Match each file to its original URL and capture date. Check that answering a question reads the saved copy without fetching the university page again. |
| **R2** | Give an accurate answer based on relevant saved text and link to the specific page supporting it. | Ask a question with a known answer. Compare the answer with the passage and check the displayed source link. |
| **R3** | Provide an accessible browser interface on desktop and mobile. Make the question, answer and source link easy to use. | Complete the flow on desktop and phone. Try it using a keyboard, checking labelled controls, visible focus, readable feedback and source links. |
| **R4** | Acknowledge when the saved information cannot answer the question. | Ask about a detail missing from a relevant passage. Check that the assistant explains the gap without inventing an answer. |
| **R5** | Direct distress, crisis and difficult personal situations towards an agreed human-support route. Keep the response to signposting. | Try fictional examples and check that the response uses the agreed route and wording without giving personal advice. |
| **R6** | Use a free online or local model that can be replaced through one setting. Document a fallback for model unavailability. | Show the setting, simulate failure and check the fallback. Confirm that the setup requires no payment details. |
| **R7** | Keep credentials in environment variables or Colab Secrets. Keep personal information out of online model requests. | Check the code, notebooks and Git history for credentials. Inspect example requests and confirm they contain fictional questions and appropriate public source text. |

R1, R4 and R5 are covered on brief pages 5-6. R2 and R3 are covered on pages 4 and 6. R6 and R7 are covered on page 5. Keyboard, layout and simulated-failure checks are practical ways we propose to test these requirements.

## Course and delivery requirements

| ID | Requirement | How we’ll check it |
| --- | --- | --- |
| **D1** | Keep the main product in Python `.py` files in shared Git. Everyone contributes product code. | Check the contributions and confirm that each person can explain the code they worked on. |
| **D2** | Keep prototype testing within the module and with the tutor. Use fictional questions and keep personal and health information out of the project. | Review the test material and how testing was carried out. |
| **D3** | Compare the assistant with keyword-only search returning its best matching passage. Use the tutor’s questions and expected answers, plus team-written questions. | Run both systems on the same questions and saved pages. Record expected answers, results and correct out of total. Include the comparison in the presentation. |
| **D4** | Acknowledge and explain AI assistance during development. Explain which model the product uses and how. Write the individual report without AI-generated writing. | Keep a record of the tools, uses and reasons. Check that the product’s model and use of saved evidence are explained. |
| **D5** | Make the assessed demonstration work on the university network and record a backup video before presentation week. | Have a teammate follow the setup instructions, test the demonstration on the network and check that the video plays. |
| **D6** | Submit the team presentation and artefact files by **17 March 2027 at 4 pm UK time**. Present in the scheduled lab in the week beginning **22 March**. | Verify the Blackboard submission and rehearse the 15-20 minute presentation, including the product, design choices, evaluation, agile practice and lessons learned. |

D1 is covered on brief pages 4-5, D2 on pages 5-6, D3 on page 6, D4 on pages 11-12, D5 on pages 5 and 7, and D6 on pages 1, 3 and 7.

## Early prototypes and checkpoints

An early prototype can demonstrate the underlying flow through a console or local browser interface. Record which stages work, what remains incomplete and what was learned. The assessed version must meet the browser requirement in R3.

The tutor encourages us to have something working before Christmas. **9 December is our internal team checkpoint.** We aim to understand the prototype work, agree the development direction and next contributions, and bring the project records up to date.

For the assessed version, check the full set of requirements and have the evaluation results, setup instructions and backup video ready.

## Decisions recorded alongside the requirements

As we develop the product, record:

- The agreed user stories, scenarios and priorities.
- Which pages and questions are included in the current scope.
- The human-support wording and destination.
- The chosen model, configuration and fallback.
- The expected answers and scoring approach for evaluation.
- Any agreed changes, with their reason and links to the relevant work.

Frameworks, storage formats and optional features are implementation choices to test and agree. Link the resulting tasks and evidence to the requirement IDs above.

[Build Plan](https://github.com/amounderness/agile-professional-project/wiki/Build-Plan) · [Start Here](https://github.com/amounderness/agile-professional-project/wiki/Start-Here)
