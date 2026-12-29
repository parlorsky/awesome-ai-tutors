# Awesome AI Tutors

A field guide to choosing a tutor for the moment you get stuck. Each entry pairs a documented feature with one thing you can try yourself.

**Who made this?** Adun maintains this guide and makes one of the tutors listed here. That gives us a commercial interest in the comparison. Entries are alphabetical within each section. There are no affiliate links. The Adun website link in our disclosure identifies GitHub as its source. The links in the tables document what vendors offer. We haven't run a head-to-head trial or measured learning outcomes.

## Start with the mistake

| What happened? | Where to start | What to look for |
| --- | --- | --- |
| I got the right number for the wrong reason. | [Guided study](#guided-study) | A question that exposes the mistake before the tutor gives away the solution. |
| I recognize every term in my notes but can't use them. | [Course and source practice](#course-and-source-practice) | A new example you can check against a specific passage. |
| My code passes the example and fails on other inputs. | [Programming](#programming) | A small input that reveals your faulty assumption. |
| I can rehearse a sentence but freeze when the other person replies. | [Speaking practice](#speaking-practice) | A second attempt with a different conversational turn. |

**Short on time?** [Run the two-message check](FIELD-TESTS.md#guided-study) in a fresh chat with each tutor. Both methods give the same number. Only one explanation holds up.

## Guided study

| Tool and official source | Documented teaching feature | Try this |
| --- | --- | --- |
| [Adun](https://adun.dev/about/) | Plans from a goal and starting level. The desktop app can insert smaller steps after repeated mistakes. | Miss the same step twice. Does the detour bring you back to the original task? |
| [ChatGPT Study mode](https://help.openai.com/en/articles/11780217-using-study-mode-in-chatgpt) | Can guide a learner with questions and quiz them one item at a time. | Ask for one hint. Count how many decisions the tutor leaves to you. |
| [Claude for Education](https://www.anthropic.com/news/introducing-claude-for-education) | Learning mode in Projects uses questions to probe evidence and reasoning. | Give a claim and a weak supporting quote. Does it ask how the two connect? |
| [Gemini Guided Learning](https://blog.google/products-and-platforms/products/education/guided-learning/) | Uses open-ended questions to explore a concept. | Change your explanation halfway through. Does the next question address the change? |
| [Khanmigo](https://www.khanmigo.ai/learners) | Guides learners toward their own solution to a problem. | Show only your first step and ask which assumption to check. |

**Adun's own description**

> Adun is a personal AI tutor for self-study: builds a path for your goal and level, checks your reasoning and gives transfer tasks. Web and desktop. Free trial lesson.

[Adun website](https://adun.dev/?utm_source=github&utm_medium=referral&utm_campaign=seed) · The browser trial allows **four free messages per account across all chats** after registration and sign-in. Paid lessons require both paid Adun access and your own AI provider. [Terms and trial limits](https://adun.dev/terms/). The public sample lessons use prewritten feedback, so use a live chat to evaluate the tutor.

## Course and source practice

These tools differ in what you can bring to the session. Quiz generators are included for learners who want practice from their own material. A generated test alone tells you little about conversational coaching.

| Tool and official source | Documented teaching feature | Try this |
| --- | --- | --- |
| [Coursera Coach](https://www.coursera.org/explore/coach/) | Explains course concepts and offers extra assessment practice. | Pick a difficult distinction from a lesson. Ask for an example in another industry. |
| [Learnly](https://github.com/Taz33m/learnly.sh#how-grading-works-on-a-drawing) | In Claude Code or Codex, the tutor can mark a graph you draw during a practice exam based on your notes. | Shade the correct tail of a bell curve but start one tick too early. Does the tutor catch the misplaced boundary and give credit for the direction? |
| [NotebookLM](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-student-features/) | Generates quizzes and flashcards. Explanations can point back to sources. | Miss a question deliberately. Open the citation and check whether it justifies the correction. |
| [Quizlet Practice Tests](https://help.quizlet.com/hc/en-us/articles/25946589648013-Studying-with-Practice-Tests) | Generates practice tests from notes or flashcard sets. | Count how many items require applying a rule to an unfamiliar example. |

## Programming

| Tool and official source | Documented teaching feature | Try this |
| --- | --- | --- |
| [Codecademy AI Learning Assistant](https://www.codecademy.com/resources/blog/new-learning-environment-platform-features) | Offers help inside the coding environment when you run into errors. | Ask for a failing test case before requesting an edit. |
| [CS50 Duck](https://cs50.harvard.edu/extension/2024/fall/notes/ai/) | CS50 describes its AI rubber duck debugger for working through programming problems. | Explain your loop aloud, then ask which variable to trace by hand. |

Use practice code you wrote yourself. Check your own course rules before bringing a graded assignment to any assistant.

## Speaking practice

| Tool and official source | Documented teaching feature | Try this |
| --- | --- | --- |
| [Duolingo Max](https://blog.duolingo.com/duolingo-max/) | Roleplay provides feedback and suggestions after a conversation. | Replay a scenario and apply just one suggestion. Can you keep the conversation going? |
| [ELSA Speak](https://blog.elsaspeak.com/en/practice-real-life-conversations/) | English role-play feedback covers pronunciation, vocabulary and grammar. | Change one phrase and listen for the specific sound you worked on. |
| [Speak Tutor](https://help.speak.com/en/articles/11396739-what-is-speak-tutor) | Can build a speaking lesson around a topic you choose. | Ask for a missed-train conversation where the next train is full. |

## How to compare fairly

Use the [four field tests and answer keys](FIELD-TESTS.md) and [blank observation sheet](observations.csv). Compare tools that accept the same task. Record the mode, access tier, language and date. A feature may require a plan, course, region or supported language. Check access before investing time.

For more examples, [Adun's eight-prompt exercise](https://adun.dev/ai-tutor-test/) includes answer keys for fractions, ticket prices, diary interpretation and probability. It's a first-party resource from this guide's maintainer.

## Compare tutors in your language

These twelve projects each test a different skill. Each includes a way to check the answer yourself.

| Language and project | A question you can test |
| --- | --- |
| [Bahasa Indonesia · Membaca peta](https://github.com/parlorsky/tutor-ia-peta-id) | Can a five-segment walk tie a three-segment walk for the shortest distance? Find two ways to get to school when a bridge is closed, then check the distance in Python. |
| [Deutsch · Lernen mit eigenen Unterlagen](https://github.com/parlorsky/ki-lernassistenten-quellen) | Which rule applies when a newer source changes only the morning bird count? Check the exact sentence in the source. |
| [Español · Matemáticas](https://github.com/parlorsky/tutores-ia-matematicas) | Two students simplify a fraction to the same value. Can the tutor spot the shortcut that fails on the next fraction? |
| [Français · Conversation en anglais](https://github.com/parlorsky/tuteurs-ia-langues) | Can you reschedule a bike pickup in English when the first time offered is too late? Try a four-message exchange. |
| [Italiano · Ritmo musicale](https://github.com/parlorsky/tutor-ia-ritmo) | Can two bars have identical claps and different note lengths? Generate both sound clips offline and compare them millisecond by millisecond. |
| [Polski · Logika](https://github.com/parlorsky/testy-tutorow-logika-pl) | Can a counterexample disprove a claim even when a simpler one exists? Test six arguments in Polish or English against their truth tables. |
| [Português · Aprender SQL](https://github.com/parlorsky/tutores-ia-sql) | Why do the receipts and the sales ledger agree when both totals are wrong? Reproduce the join in SQLite. |
| [Русский · Выбор ИИ-репетитора](https://github.com/parlorsky/ai-tutors-ru) | Do you need a study plan, help with one step, or timed practice? Match your requirements to documented features. |
| [العربية · رسوم الحركة](https://github.com/parlorsky/ai-tutors-physics-ar) | Does the cart stop when it reaches position zero? Compare three graphs and verify the slopes from the raw measurements. |
| [日本語 · 統計の独学](https://github.com/parlorsky/ai-tutor-jp-statistics) | How can a bus route be faster in both time slots and slower overall? Check the weights with two CSV examples. |
| [简体中文 · JavaScript 微任务](https://github.com/parlorsky/ai-tutor-js-zh) | Why does a callback move behind another one when you change just one variable name? Predict the output of six programs, then check it locally in Node.js. |
| [한국어 · 막대그래프 읽기](https://github.com/parlorsky/ai-tutor-charts-ko) | Can a bar get four times as tall when the pass rate rises from 75% to 90%? Compare the axes and check the original counts. |

## Selection and corrections

We include learner-facing tools with public first-party documentation for a concrete teaching or practice activity. We leave out generic tool directories, answer-only services and teacher administration tools. See [how to suggest a correction or addition](CONTRIBUTING.md).
