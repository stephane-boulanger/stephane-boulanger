# I build AI agents for CX teams, and measure them before anyone relies on them

<p>
<picture>
  <source media="(max-width: 640px), (min-width: 768px) and (max-width: 1011px)" srcset="assets/line-mobile.svg">
  <img src="assets/line.svg" width="100%" alt="My line: CX since 2014, code since 2022, AI since 2023. The three lines join and lead to three projects.">
</picture>
</p>

| What I do | Where you can see it |
|---|---|
| **AI agents** | One tests a bank's survey, corrects its bugs and tests it again: 4 planted, 4 corrected. Another answers a hotel manager, and code checks its evidence. |
| **Evals** | I set the pass mark before the score: 39 of 39 urgent reviews found, against 21 with keyword rules. |
| **Choosing the model** | Claude found all 60 urgent messages. With 100 labelled examples, a free classifier found 56. |
| **From idea to live demo** | Three demos you can play with, in TypeScript, React and Python, built with AI coding agents. |
| **CX** | Surveys at AXA Banque and SNCF Connect, SQL and Power BI dashboards at Verisure, a move to Qualtrics and an automated insights newsletter at Accor Digital (2024–2025). |

All three projects use fictional data.

## 1. Is this survey ready to go out?

[![Survey Test Agent: an agent finds a bug in a bank's survey, corrects it and runs the same test again](https://raw.githubusercontent.com/stephane-boulanger/survey-test-agent/main/public/social.png)](https://stephane-boulanger.github.io/survey-test-agent/)

**[Survey Test Agent](https://github.com/stephane-boulanger/survey-test-agent)** takes a fictional bank's survey in LimeSurvey,
like a customer would. For each bug, it writes a test that fails and proposes a correction. Code applies it, then runs the same
test again. The idea comes from the customer surveys I automated at AXA Banque.

**4 bugs planted, 4 found, 4 corrected, no false alarm, for four cents with Claude Haiku 5.5.**
[Watch the whole story](https://stephane-boulanger.github.io/survey-test-agent/)

`TypeScript` `Claude API` `Playwright` `Evals`

## 2. 300 messages are waiting. Which one do you read first?

[![Read this one first: a night train where the lit windows are people who need help](https://raw.githubusercontent.com/stephane-boulanger/read-this-one-first/main/docs/share.png)](https://stephane-boulanger.github.io/read-this-one-first/)

**[Read This One First](https://github.com/stephane-boulanger/read-this-one-first)** asks the same Claude model two questions
about the same messages. The first question comes from
[a personal project I started in 2023](https://github.com/stephane-boulanger/read-this-one-first/blob/bad37174135d8150655786555f195bd402cbd46e/src/pages/api/analyzeSentiment.js),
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

## How I work

- **Who does what.** AI agents wrote the code of these three projects. I set the scope, the rules and the budget.
  [How one of them was built](https://github.com/stephane-boulanger/guest-feedback-insights/blob/main/docs/how-it-was-built.md)
- **Checks.** Code checks what code can check. Doubtful cases go to a person.

## Also here

- **2027 · [Demo Check](https://github.com/stephane-boulanger/demo-check)**: a skill for coding agents. It tries a web page
  like a first visitor, in Chrome and Safari engines, on a phone and a laptop, and says what to fix before you share it.
- **2022 · [Grocery Delivery App](https://github.com/stephane-boulanger/grocery-delivery-app)**: a shop whose cart follows the
  stock, in React and strict TypeScript. Started the year of my coding bootcamp.
  [Demo](https://stephane-boulanger.github.io/grocery-delivery-app/)
- **2022 · [Todo React App](https://github.com/stephane-boulanger/todo-react-app)**: type
  `Call the bank tomorrow !high #admin` and the task gets its date, its priority and its tag, with no AI and no server.
  [Demo](https://stephane-boulanger.github.io/todo-react-app/)
- **2025 · [The Itemized Bill](https://github.com/stephane-boulanger/medical-insurance-analysis)**: describe a person, and a
  receipt shows what each detail adds to their medical bill. Python, scikit-learn, and a model that runs in the browser. Started
  in a two-day team hackathon. [Demo](https://stephane-boulanger.github.io/medical-insurance-analysis/)

**Training:** full-stack development, Le Reacteur, 2022. Gen AI & Machine Learning, PST&B / Developers Institute, 2025.

[LinkedIn](https://www.linkedin.com/in/st%C3%A9phane-boulanger-a050b499)
