# Quiz CLI

An interactive command-line quiz game for practicing JavaScript, Node.js, and general programming knowledge. It presents multiple-choice questions by category, gives immediate feedback and explanations, and reports a final score with a review of incorrect answers.

## Project overview

Quiz CLI is implemented with Node.js ES modules and uses Node's built-in `readline` interface for interactive input. Quiz questions are stored as JSON data. The application demonstrates asynchronous file access, Promises and `async`/`await`, classes, array operations, destructuring, and terminal ANSI colors.

## Setup

### Requirements

- Node.js 18.0.0 or later (`package.json` declares `engines.node` as `>=18.0.0`).

### Run

The package manifest declares no external dependencies or install script. From the project directory, run:

```bash
npm start
```

This invokes `node index.js`.

> **Repository layout note:** The entry point imports `./src/input.js`, `./src/quiz.js`, and `./src/colors.js`, and reads `data/questions.json`. In the main-branch listing, the corresponding source files and `questions.json` appear at the repository root, with no `src/` or `data/` directories listed. These paths need to be reconciled for the app to run with that exact layout.

## Usage examples

Start the program from the project directory:

```bash
npm start
```

The application presents an interactive sequence: select one of the quiz categories, choose all available questions or a set of three or five, answer by entering the numbered choice, and review feedback and explanations. At the end, it displays the score and any incorrect responses, then asks whether to play again.

The supplied data contains three categories: **JavaScript Basics**, **Node.js Fundamentals**, and **General Programming**, each with five multiple-choice questions. Questions are randomized during a quiz. Answer indices in the JSON data are zero-based and correspond to displayed option positions starting from 1.

## File structure

```text
.
├── index.js        # CLI entry point; loads data and runs the application loop
├── input.js        # readline-based prompts, selection, confirmation, and pause helpers
├── quiz.js         # quiz state, randomized question order, scoring, and result display
├── colors.js       # ANSI terminal color helpers
├── questions.json  # categories, questions, answer indices, and explanations
└── package.json    # package metadata, Node requirement, and npm scripts
```

The repository also contains underscore-prefixed counterparts (`_index.js`, `_input.js`, `_quiz.js`, `_colors.js`, `_questions.json`, `_package.json`), four files named `download` through `download (3)`, and `_.DS_Store`. The underscore-prefixed and download files could not be decoded as UTF-8 by the available reader, so their contents and purpose could not be verified.

## Commands

| Command | Description |
| --- | --- |
| `npm start` | Starts the CLI with `node index.js`. |
| `npm test` | Runs Node's built-in test runner with `node --test`. |

No test files were identified in the main-branch listing.
