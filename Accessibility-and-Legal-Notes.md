Research checked on 25 November 2026. Use these notes to choose practical checks for our prototype and record questions for the tutor. Follow-up work is tracked in [issue #8](https://github.com/amounderness/agile-professional-project/issues/8).

Our coursework prototype is being tested by the team, students on the module and the tutor, using fictional questions. It gives university information and points to human support for difficult personal situations. Keep this scope visible when explaining or demonstrating it.

## Accessibility ideas to try

Use WCAG 2.2 Level AA as our design reference. Start with these checks and record what we tried, what happened and what still needs work. [W3C WCAG quick reference](https://www.w3.org/WAI/WCAG22/quickref/)

| Check | What to try | WCAG reference |
| --- | --- | --- |
| Keyboard | Ask a question and open its source using Tab, Shift+Tab and Enter. Check that we can leave every control. | 2.1.1, 2.1.2 |
| Focus | Follow the visible focus indicator. Check that messages or panels do not cover the selected control. | 2.4.7, 2.4.11 |
| Labels | Give the input a visible label and buttons clear names. Check them with a screen reader. | 1.3.1, 3.3.2, 4.1.2 |
| Feedback | Explain empty input and model errors. Check that loading and result messages can be announced by a screen reader. | 3.3.1, 4.1.3 |
| Colour and contrast | Check normal text at 4.5:1 contrast. Use words alongside colour for errors and status. | 1.4.1, 1.4.3 |
| Zoom and phone layout | Try 200% text size and a 320 CSS-pixel-wide view. Keep the question, result and sources usable. | 1.4.4, 1.4.10 |
| Touch controls | Give controls enough size and spacing. Check the 24 CSS-pixel minimum and its exceptions. | 2.5.8 |

For each check, record the device or browser, steps, result and any issue to fix. A console attempt can explore the answer flow; the final browser version needs interface checks too. These starting checks are not a complete WCAG conformance audit.

## What the UK guidance says

Covered public sector websites must meet accessibility requirements and publish an accessibility statement. Government guidance uses WCAG 2.2 AA. Ask the tutor how the university expects this coursework prototype to demonstrate accessibility, and involve the university before any wider deployment. [GOV.UK accessibility requirements](https://www.gov.uk/guidance/accessibility-requirements-for-public-sector-websites-and-apps)

The Equality Act duty on education providers includes anticipating barriers and making reasonable adjustments for disabled students. Consider different ways to access the same question, answer and source, and record barriers we discover. [EHRC higher education guidance, chapter 7](https://www.equalityhumanrights.com/sites/default/files/2021/equalityact2010-technicalguidance-feandhe-2015.pdf)

Personal information can identify someone directly or indirectly. Names, IP addresses and combinations of details can matter. Even with fictional questions, check what the app, hosting or model service records. [ICO personal information guide](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/personal-information-what-is-it/what-is-personal-information-a-guide/)

Information about an identifiable person's health receives extra protection under UK GDPR. Use fictional scenarios and service information in tests and model inputs. Keep real student stories and personal disclosures out of material sent to the model. [ICO special category data](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/special-category-data/what-is-special-category-data/)

UK GDPR principles include using necessary information for clear purposes, keeping it securely and retaining it only as long as needed. Our proposed approach is to save the results needed for evaluation, keep credentials outside Git and agree who can see test records. [ICO data protection principles](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-protection-principles/a-guide-to-the-data-protection-principles/)

The ICO's AI guidance covers transparency, accuracy, fairness, security and data minimisation. Check the chosen service's terms and retention settings, explain which model we used, and show the saved evidence behind an answer. The ICO marks this guidance as under review following the Data (Use and Access) Act. [ICO AI and data protection guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/guidance-on-ai-and-data-protection/)

Copyright exceptions for study and teaching have conditions, including fair dealing and acknowledgement. Record page sources and ask the tutor whether the course's snapshot arrangements cover the intended public repository use. [Intellectual Property Office copyright exceptions](https://www.gov.uk/guidance/exceptions-to-copyright)

## Questions to settle together

- Which accessibility checks should we show for the assessed prototype, and which screen reader can we try?
- What wording and destination should the human-support response use?
- What does our chosen model or hosting service retain, and where should we keep evaluation records?
- What reuse arrangements cover the saved pages and their public repository copies?
