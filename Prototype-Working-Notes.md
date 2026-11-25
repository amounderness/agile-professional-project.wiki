# Prototype working notes

I’m putting these notes together so I have something to come back to while building my prototype. Feel free to use them too.

## What I’m aiming to build

For the **9 December review**, I’m aiming to have a small prototype that can answer at least one question using the saved Disability and Inclusive Support page and show where the answer came from.

A console or local webpage is fine. We can each explore tools and approaches we’re comfortable with.

The flow I’ll try is:

**Load the saved page -> split it into passages -> search for relevant text -> pass it to a model -> display an answer and source.**

I’ll start by getting the file loading and search working, then connect the model. If something blocks me, I’ll bring the working parts and explain where I got stuck in the next meeting (2 December).

## Source to start with

Use the [Disability and Inclusive Support snapshot saved on 11 November](https://github.com/amounderness/agile-professional-project/blob/main/DisabilityAndInclusiveSupportPage-2026-11-11-12-22-43.md).

The source link shown with an answer should be:

[Disability and Inclusive Support](https://www.lancashire.ac.uk/support/disability)

## Questions to try

I’ll start with the first question, then use the others to explore how well the prototype works.

| Question | Expected answer |
|---|---|
| Who helps put an Inclusive Support Plan together? | An allocated Inclusive Support Advisor or Officer works with the student and course team. |
| Can inclusive support be reviewed during my course? | Yes. Students can access Inclusive Support throughout their studies to review the support they need. |
| Can I get help finding my way around campus? | Student Wellbeing Ambassadors can help students find their way around and become familiar with key routes. |
| How many days will I wait for an Inclusive Support appointment? | The saved page doesn’t give a waiting time. The prototype should say it couldn’t find that information. |

I’ll also try changing the wording, for example: **“Who works with me on my support plan?”**

# Remember: Keep API keys out of public uploaded files!

## What to bring to the review

Each of us can show an example, explain how we approached it and talk through any problems.

Then we can discuss which parts would be useful for the shared product, what needs improving and which areas we’d each like to work on next.