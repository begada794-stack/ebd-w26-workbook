# EBD Workbook — Winter 2026

**Electronic Business Development (BINF 503)**  
German International University

This workbook provides a gradual refresher in JavaScript and web development. It is designed to support the beginning of the course and prepare you for working with Express, MongoDB, and React.

**Starting the workbook?** Begin with [START-HERE.md](START-HERE.md). It is a short, ten-line introduction.

The course material for these topics is available in [instructions.pdf](instructions.pdf).

## About the workbook

The workbook contains fourteen short modules. Most modules take around 30–45 minutes to complete. The `00-setup` module is shorter, while the final two modules take a little more time because they bring together skills from earlier lessons.

Plan for approximately 1–3 hours of work each week, or about 9–12 hours overall during the month.

The modules generally follow the same folder structure. For example:

```text
04-arrays/
├── README.md            overview of the topic and tasks
├── example.js           lesson examples and explanations
├── exercise.js          file where you complete the work
└── exercise.test.js     tests for checking your solution
```

The main teaching material is in `example.js`. Run the file and follow its comments, which explain the concepts step by step. The README gives you an introduction to the module, but it is not a replacement for the lesson.

Some modules include extra files, such as `catalog.js` or `fake-db.js`, that you may also need to read. The `00-setup` and `07-npm` modules are different: their lessons are kept in the README because they focus on commands and using a website rather than writing code.

All learning materials are included in this repository. You do not need to watch videos or sign in to another service.

## Running the tests

Install the dependencies once after cloning the repository, then use the commands below to check your work:

```bash
npm install      # install the required packages
npm test 04      # test a specific module
npm test         # run the complete test suite
npm run open 09  # open a Part 2 page in your browser
```

Running `npm test` before completing the later modules will produce failures for modules you have not worked on yet. This is normal. Complete and test the modules one at a time.

To see the available modules, run:

```bash
npm run modules
```

## Workbook modules

### Part 1 — JavaScript (Assignment 2)

| # | Folder | Topics |
|---|---|---|
| 00 | `00-setup` | Installing npm packages, running tests, and exploring the repository |
| 01 | `01-basics` | `const` and `let`, data types, template strings, comparisons, and `if`/`else` |
| 02 | `02-functions` | Function declarations, arrow functions, parameters, return values, and functions as values |
| 03 | `03-objects` | Dot and bracket notation, nested objects, destructuring, and spread syntax |
| 04 | `04-arrays` | Loops and array methods such as `map`, `filter`, `find`, and `reduce` |
| 05 | `05-strings-json` | String methods, `JSON.parse`, `JSON.stringify`, and truthy/falsy values |
| 06 | `06-modules` | Sharing code between files with `import` and `export` |
| 07 | `07-npm` | `package.json`, package versions, installing dependencies, and npm scripts |
| 08 | `08-async` | Callbacks, promises, `async`/`await`, and error handling with `try`/`catch` |
| — | `checkpoint-a` | Creating a small data module using a specification generated for your GitHub username |

### Part 2 — The web (Assignment 3)

| # | Folder | Topics |
|---|---|---|
| 09 | `09-html` | HTML elements and attributes, page structure, semantic elements, and connecting CSS and JavaScript |
| 10 | `10-css` | CSS selectors and classes, the box model, and Flexbox |
| 11 | `11-dom-read` | Selecting page elements with `querySelector`, reading `textContent`, and using `classList` |
| 12 | `12-dom-write` | Creating, adding, and removing elements, and handling events |
| 13 | `13-forms` | Reading form values, using `preventDefault`, and displaying a list |
| — | `checkpoint-b` | Building a webpage with its styling and behaviour from a specification generated for your GitHub username |

From Module 09 onward, you will work with browser pages as well as tests. Use these commands to open the relevant pages:

```bash
npm run open 11            # open the example page for Module 11
npm run open 11 exercise   # open your exercise page
npm run open b             # open the Checkpoint B page
```

## Assessment and submission

There are two assignments, and both are completed in the same GitHub repository:

- **Assignment 2:** Modules 00–08 and Checkpoint A.
- **Assignment 3:** Modules 09–13 and Checkpoint B.

The module exercises are assessed through completion, which is indicated by passing tests.

The checkpoints make up a larger part of the grade. Each checkpoint creates a task using your own GitHub username, so another student's solution will not match your generated task.

Your Git history must show commits made on **at least six separate calendar days**. The requirement is based on the number of different days with commits, not the total number of commits. The aim is to encourage regular work across the month instead of completing everything in one session.

Submit the URL of your repository through the form once, at the beginning:

<https://forms.gle/xWbT6eoxfiFLC2eY9>

After submitting the repository link, there is no additional submission form. Make sure your latest work is pushed to GitHub before each deadline, because the version on GitHub is the one that will be graded.

## Requirements

You need the following tools:

- Node.js version 20 or later
- Git
- Visual Studio Code

These are the same tools used for Assignment 1. To check your installed Node.js version, run:

```bash
node -v
```

## Getting assistance

If you run into a problem, ask for help during the lab or contact a teaching assistant by email. When asking for help, bring the error message so the issue can be identified more easily.
