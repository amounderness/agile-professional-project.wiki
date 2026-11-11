**Vision.** Help students on the Student Transition and Residential (STAR) programme find and check university support information in one place.

**Product goal.** A student can ask a plain-language question in a browser and get a short answer with a link to the university page that supports it. When the pages don’t cover the question, the assistant says so. If someone needs help with a difficult personal situation, it points them towards a person or team who can help.

The CO2007 brief starts with STAR. The proposed wider scope is Disability and Inclusive Support, including STAR, and Mental Health and Wellbeing. Confirm with the tutor whether the wider scope applies to this group. The checks below apply to either scope.

## What a student should be able to do

| User story | Requirements |
| --- | --- |
| As a student preparing for STAR, I want to ask a question and check the answer against the original page. | R1, R2 |
| As a student using my phone or a keyboard, I want to ask a question, read the answer and open its source. | R3 |
| As a student asking something the pages don’t cover, I want a clear message so I know to look elsewhere. | R4 |
| As a student in a difficult situation, I want to know where I can speak to someone. | R5 |

## Product requirements

**Must** means the assessment brief requires it. The checks are ways we can show that the prototype meets each requirement.

| ID | What the prototype must do | How we’ll check it | Priority and basis |
| --- | --- | --- | --- |
| R1 | Answer using dated copies of the approved public University of Lancashire pages listed on Blackboard. Collect them once near the start, a few seconds apart, and keep the snapshots in the agreed project repository. | Match every saved page to an approved URL and collection date. Check that answering a question reads the saved copy and makes no request to the University website. | Must · Brief pp. 5–6 |
| R2 | Give an accurate answer based on the relevant saved text and show a link to the specific page. | Ask a question with a known answer. Check the answer against the passage and open the link to verify the page. | Must · Brief pp. 4, 6 |
| R3 | Provide an accessible browser interface on a computer and on a mobile device. Make the question, answer and source link easy to use. | Run the same question on desktop and phone. On desktop, use the keyboard to reach the labelled input, submit, read the result and open its link. Check that the focused control is visible and the content fits the phone screen. | Must · Brief pp. 4, 6. Keyboard and layout are proposed checks. |
| R4 | Say when the approved pages don’t contain the answer. | Ask a made-up question whose topic appears in a saved page but whose answer is absent. Check that the assistant explains the gap without guessing. | Must · Brief p. 6 |
| R5 | Direct someone who mentions distress, a crisis or a difficult personal situation to an agreed human support route. Keep the reply to signposting. | Try made-up examples, including distress and a crisis. Check that the link or contact route is the one agreed with the tutor and that the reply avoids personal advice. | Must · Brief p. 6 |
| R6 | Use a free online model or a model that runs locally. Make it replaceable through one setting and record what we’ll do if it becomes unavailable. | Show the setting, simulate a model failure and check that the fallback works. Confirm the setup requires no payment details. | Must · Brief p. 5 |
| R7 | Keep credentials in an environment variable or Colab Secrets. Keep personal information out of online model requests. | Check the code, notebooks and Git history for credentials. Inspect an example request and confirm it uses a made-up question and approved public passages. | Must · Brief p. 5 |

## Course and delivery requirements

| ID | What we need to do | How we’ll check it | Priority and basis |
| --- | --- | --- | --- |
| D1 | Keep the main product in Python `.py` files in shared Git. Everyone on the team contributes code. | Check the repository and confirm each person has a code contribution they can explain. | Must · Brief pp. 4–5 |
| D2 | Keep the prototype within the module. Test with the tutor and students on the module using made-up questions. Keep testers’ personal and health information out of the project. | Check who took part and review the test questions and notes for personal details. | Must · Brief pp. 5–6 |
| D3 | Test on questions and expected answers from the tutor, plus questions we write. Compare the assistant with a keyword search that shows its best matching passage. | Run both versions on the same questions and saved pages. Record the expected answer, each result and how many each got right. Put the counts in the presentation. | Must · Brief p. 6 |
| D4 | Acknowledge and explain any AI used to develop the project. State which model or service the product uses and how. Write the individual report in our own words without AI-generated writing. | Keep a short record of tool, use and reason. Check that the presentation explains the product’s model and how it uses the saved text. | Must · Brief pp. 11–12 |
| D5 | Make the assessed demo work on the university network and record a backup video before presentation week. | Have a teammate follow the setup notes from a fresh copy of the repository, run the demo on the network and check that the backup video plays. | Must · Brief pp. 5, 7. Fresh setup is a proposed check. |
| D6 | Submit the team presentation and artefact files by **17 March 2027 at 4 pm UK time**. Present and demonstrate the work in the scheduled lab in the week beginning **22 March**. | Check the Blackboard submission and rehearse a 15–20 minute presentation with the demo, results, design choices, agile methods and what we learned as a team. | Must · Brief pp. 1, 3, 7 |

## First demo

**2 December is our demo-ready target.** Get one cited answer, one question with no answer in the pages and one human support signpost working. Try the main screen on a phone and with a keyboard. Use clearly labelled made-up content if page approval is still pending. **9 December is the provisional formative date.** For March, check the full set of requirements and have the evaluation results and backup video ready for assessment.

## Decisions to agree

These four public pages are candidates. Check the exact approved list on Blackboard and agree which related pages to include before collecting anything. Ask where to keep the snapshots if the project repository is public.

- [Student Support hub](https://www.lancashire.ac.uk/support)
- [Disability and Inclusive Support](https://www.lancashire.ac.uk/support/disability)
- [STAR programme](https://www.lancashire.ac.uk/support/star-programme)
- [Mental Health and Wellbeing](https://www.lancashire.ac.uk/support/wellbeing)

Agree a first question the approved pages can answer, the route and wording for human support, and the expected answers to the tutor’s test questions. Choose the Python setup and model after a small trial. Study Support and Financial Support are optional additions to discuss after the core work.

See [How we’ll build it](https://github.com/amounderness/agile-professional-project/wiki/Build-Plan) for the flow, first four pieces of code and integration checks.
