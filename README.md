# I build AI agents for CX teams, and measure them before anyone relies on them

<picture>
  <source media="(max-width: 600px)" srcset="assets/line-mobile.svg">
  <img src="assets/line.svg" width="100%" alt="My line: CX since 2014, code since 2022, AI since 2023. The three lines join and lead to four projects.">
</picture>

Surveys at AXA Banque and SNCF Connect, customer comments at Verisure, an automated insights newsletter at Accor Digital
(2024–2025). I learned to code on the way, and now I build AI agents for the questions a CX team really asks.

| What I do | Where you can see it |
|---|---|
| **AI agents that use tools** | One drives a real browser and found 25 planted bugs out of 25. Another answers a hotel manager and shows its evidence. |
| **Evals** | The pass mark comes before the score: 39 of 39 urgent reviews found, against 21 with keyword rules. |
| **The right model for the job** | Claude found all 60 urgent messages. With 100 labelled examples, a free classifier found 56. |
| **From idea to live demo** | Four demos you can play with, in TypeScript, React and Python, built with AI coding agents. |
| **CX** | Four real questions: test the survey, read the urgent message, find the cause, call back the right person. |

The first three projects use fictional data, the last one real public data.

## 1. Is this survey ready to go out?

[![Find the bug before the agent does: a game with 23 surveys](https://raw.githubusercontent.com/stephane-boulanger/survey-test-agent/main/public/social.png)](https://stephane-boulanger.github.io/survey-test-agent/)

**[Survey Test Agent](https://github.com/stephane-boulanger/survey-test-agent)** takes a survey in a real browser and writes a
failing test for each bug it finds. Code runs every test again before anyone reads the report.

**25 bugs planted, 25 found, no false alarm with Claude Sonnet 5.6.**
[Find the bug before the agent does](https://stephane-boulanger.github.io/survey-test-agent/)

`TypeScript` `Claude API` `Playwright` `Evals`

## 2. 300 messages are waiting. Which one do you read first?

[![Read this one first: a night train where the lit windows are people who need help](https://raw.githubusercontent.com/stephane-boulanger/read-this-one-first/main/docs/share.png)](https://stephane-boulanger.github.io/read-this-one-first/)

**[Read This One First](https://github.com/stephane-boulanger/read-this-one-first)** asks the same Claude model two questions
about the same messages. The first question comes from
[a personal project I started in March 2023](https://github.com/stephane-boulanger/read-this-one-first/tree/bad37174135d8150655786555f195bd402cbd46e),
while I was at SNCF Connect.

**In the first 60 messages, “How do they feel?” finds 33 of the 60 people who need help. “Who needs help now?” finds all 60.**
[Press a button and watch the train](https://stephane-boulanger.github.io/read-this-one-first/)

`Python` `Claude API` `scikit-learn` `Evals`

## 3. Why are guests complaining?

[![Guest Feedback Insights: an AI agent answers, code checks its evidence](https://raw.githubusercontent.com/stephane-boulanger/guest-feedback-insights/main/console/public/media/social-preview.png)](https://stephane-boulanger.github.io/guest-feedback-insights/)

**[Guest Feedback Insights](https://github.com/stephane-boulanger/guest-feedback-insights)** sorts hotel reviews by theme and
urgency. An agent then answers a manager's question with read-only tools, and code checks its figures, quotes and sources
before the answer is shown. It rebuilds the idea behind the Accor newsletter from scratch.

**39 of 39 urgent reviews found, against 21 with keyword rules. 12 of 12 agent questions pass every check.**
[Watch the agent work, then try to fool its check](https://stephane-boulanger.github.io/guest-feedback-insights/)

`TypeScript` `Claude API` `MCP` `React` `Evals`

## 4. The case is closed. Is the problem fixed?

[![Closed is not fixed: 100 squares, 94 closed on time, and a question mark for the residents' answer](https://raw.githubusercontent.com/stephane-boulanger/closed-is-not-fixed/main/docs/share.png)](https://stephane-boulanger.github.io/closed-is-not-fixed/)

**[Closed Is Not Fixed](https://github.com/stephane-boulanger/closed-is-not-fixed)** compares what a city closed with what
25,104 residents answered. Then it tests who can predict an unhappy resident: a simple rule, machine learning, or AI that
answers in the resident's place. It also makes a call list from your own file.

**76% of the requests were closed on time, but residents say 31% were not fixed. The AI was right for 154 of 240 people, a simple
rule for 193.** [Guess first, then see](https://stephane-boulanger.github.io/closed-is-not-fixed/)

`Python` `scikit-learn` `Claude` `Real public data`

## How I work

- **Evals first.** The rules of a test are written before it is scored, and each README gives the limits.
- **Agents build, I decide.** AI agents wrote the code of these four projects. I set the scope, the rules and the budget.
  [How one of them was built](https://github.com/stephane-boulanger/guest-feedback-insights/blob/main/docs/how-it-was-built.md)
- **Code checks what code can check.** Doubtful cases go to a person.

## Also here

- **2022 · [Grocery Delivery App](https://github.com/stephane-boulanger/grocery-delivery-app)**: a shop whose cart follows the
  stock, in React and strict TypeScript. Started the year of my coding bootcamp.
  [Demo](https://stephane-boulanger.github.io/grocery-delivery-app/)
- **2022 · [Todo React App](https://github.com/stephane-boulanger/todo-react-app)**: type
  `Call the bank tomorrow !high #admin` and the task gets its date, its priority and its tag, with no AI and no server.
  [Demo](https://stephane-boulanger.github.io/todo-react-app/)
- **2025 · [Medical Insurance Analysis](https://github.com/stephane-boulanger/medical-insurance-analysis)**: what drives the
  bill? A Python pipeline, two models against a simple baseline, and a
  [dashboard](https://medical-insurance-charges-explorer.streamlit.app) (if it is asleep, one click wakes it). Started in a
  two-day team hackathon.

**Training:** full-stack development, Le Reacteur, 2022. Gen AI & Machine Learning, PST&B / Developers Institute, 2025.

[LinkedIn](https://www.linkedin.com/in/st%C3%A9phane-boulanger-a050b499)
