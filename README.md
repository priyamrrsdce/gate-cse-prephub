# GATE CSE PrepHub

A web-based preparation platform designed for students preparing
for the GATE Computer Science and Information Technology examination.

The project brings together subject resources, practice questions,
mock test layouts, study planning, algorithm visualization and
performance tracking in a responsive website.

## Table of Contents

- [About the Project](#about-the-project)
- [Project Objectives](#project-objectives)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [GATE CSE Subjects](#gate-cse-subjects)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [Development Roadmap](#development-roadmap)
- [JavaScript Integration](#javascript-integration)
- [Git and GitHub Workflow](#git-and-github-workflow)
- [Deployment](#deployment)
- [Testing](#testing)
- [Future Improvements](#future-improvements)
- [Learning Outcomes](#learning-outcomes)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## About the Project

GATE CSE PrepHub is a beginner-friendly web development project
created to support structured GATE CSE preparation.

The platform is designed to help students organize their subjects,
practice questions, plan revision sessions and monitor their progress.

The project also serves as a practical way to learn:

- HTML
- CSS
- JavaScript
- Git
- GitHub
- Responsive web design
- Web application development

---

## Project Objectives

- Create a simple and organized GATE preparation dashboard.
- Provide easy navigation between subjects and study tools.
- Develop topic-wise practice quizzes.
- Build timed mock tests.
- Create a personalized study planner.
- Visualize important computer science algorithms.
- Track student performance and accuracy.
- Make the website responsive across different screen sizes.
- Practice version control using Git and GitHub.

---

## Features

### 1. Dashboard

The dashboard is the main entry point of the website.

It provides:

- Welcome section
- Navigation sidebar
- Quick access cards
- Subject library link
- Practice quiz link
- Mock test link
- Study planner link
- Preparation overview

### 2. Subject Library

The subject library organizes GATE CSE subjects into cards.

Each card provides a starting point for exploring
the corresponding subject.

Planned improvements:

- Subject-wise question filtering
- Topic lists
- Revision notes
- Subject completion tracking

### 3. Practice Quiz

The practice page provides a layout for attempting
multiple-choice questions.

Planned functionality:

- Select an answer
- Check correctness
- Display explanations
- Navigate between questions
- Calculate scores
- Save quiz attempts

### 4. Mock Tests

The mock test page provides a foundation for timed examinations.

Planned functionality:

- Test instructions
- Countdown timer
- Question navigation
- Submit test
- Automatic submission when time expires
- Result summary
- Answer review

### 5. Study Planner

The study planner helps students organize daily
and weekly preparation.

Planned functionality:

- Add study tasks
- Select a study date
- Mark tasks as completed
- Delete tasks
- Save tasks using local storage
- Review upcoming sessions

### 6. Algorithm Visualizer

The visualizer is designed to explain algorithms
through step-by-step visual representations.

Initial example:

- Bubble Sort

Planned algorithms:

- Selection Sort
- Insertion Sort
- Linear Search
- Binary Search
- Merge Sort

Planned controls:

- Start
- Pause
- Reset
- Next Step
- Animation Speed

### 7. Progress Tracker

The progress page provides a foundation for
performance analytics.

Planned metrics:

- Questions attempted
- Correct answers
- Incorrect answers
- Accuracy percentage
- Mock tests completed
- Subject-wise performance
- Study tasks completed

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Interactive features planned |
| Git | Version control |
| GitHub | Repository hosting |
| GitHub Pages | Static website deployment |
| VS Code | Code editor |

### HTML Concepts

- Semantic elements
- Headings and paragraphs
- Links and navigation
- Forms and inputs
- Lists and tables
- Classes and IDs
- Accessibility attributes

### CSS Concepts

- Selectors
- Box model
- Flexbox
- CSS Grid
- Positioning
- Media queries
- Responsive layouts
- Transitions
- CSS variables

### JavaScript Concepts

- Variables and data types
- Operators
- Conditional statements
- Loops
- Functions
- Arrays
- Objects
- DOM manipulation
- Event listeners
- Form handling
- Local storage
- Timers
- JSON
- Async programming

---

## GATE CSE Subjects

The platform is designed around the following subject areas.

| No. | Subject |
|---|---|
| 1 | Engineering Mathematics |
| 2 | Digital Logic |
| 3 | Computer Organization and Architecture |
| 4 | Programming and Data Structures |
| 5 | Algorithms |
| 6 | Theory of Computation |
| 7 | Compiler Design |
| 8 | Operating Systems |
| 9 | Database Management Systems |
| 10 | Computer Networks |
| 11 | General Aptitude |

Refer to the official GATE syllabus for the relevant
examination year when adding detailed topics.

---

## Project Structure

```text
GATEPRO/
│
├── index.html
├── subjects.html
├── practice.html
├── mock-tests.html
├── planner.html
├── visualizer.html
├── progress.html
│
├── style.css
│
├── .gitignore
├── LICENSE
├── README.md
│
└── script.js         (planned)
```

### File Descriptions

| File | Description |
|---|---|
| `index.html` | Main dashboard |
| `subjects.html` | Subject library |
| `practice.html` | Practice quiz layout |
| `mock-tests.html` | Mock examination layout |
| `planner.html` | Study planner |
| `visualizer.html` | Algorithm visualization |
| `progress.html` | Performance overview |
| `style.css` | Shared website styling |
| `script.js` | Future interactive functionality |
| `.gitignore` | Files excluded from Git tracking |
| `LICENSE` | Project license |
| `README.md` | Project documentation |

---

## Getting Started

### Prerequisites

You need:

- A modern web browser
- VS Code or another text editor
- Git, if you want to contribute or track changes

### Step 1 — Download the Project

Clone the GitHub repository.

```bash
git clone YOUR_REPOSITORY_URL
```

Replace `YOUR_REPOSITORY_URL` with the HTTPS URL
copied from the GitHub Code button.

### Step 2 — Open the Project Folder

```bash
cd gate-cse-prephub
```

Open the folder in VS Code.

### Step 3 — Run the Website

Open `index.html` in your browser.

You can also use the Live Server extension in VS Code.

### Using Live Server

1. Open VS Code.
2. Open the Extensions panel.
3. Search for Live Server.
4. Install the extension.
5. Open `index.html`.
6. Right-click inside the editor.
7. Select Open with Live Server.

The website should open in your browser.

---

## How to Use

### Dashboard

Open the dashboard to access the main sections.

### Subjects

Select Subjects from the navigation menu
to browse GATE CSE subject cards.

### Practice

Open Practice to view sample questions
and answer explanations.

### Mock Tests

Open Mock Tests to view the test layout.

### Study Planner

Open Study Planner to view the weekly study checklist.

### Visualizer

Open Visualizer to explore the initial
bubble sort example.

### Progress

Open Progress to view the performance tracking layout.

---

## Development Roadmap

### Phase 1 — HTML Structure

- [x] Create dashboard
- [x] Create navigation sidebar
- [x] Create subject library
- [x] Create practice page
- [x] Create mock test page
- [x] Create study planner page
- [x] Create visualizer page
- [x] Create progress page

### Phase 2 — CSS Design

- [x] Create shared stylesheet
- [x] Style sidebar navigation
- [x] Create reusable cards
- [x] Use Flexbox
- [x] Use CSS Grid
- [x] Add responsive layouts
- [x] Style buttons and links

### Phase 3 — JavaScript

- [ ] Learn JavaScript fundamentals
- [ ] Connect JavaScript to HTML
- [ ] Learn DOM manipulation
- [ ] Add event listeners
- [ ] Build interactive quiz
- [ ] Calculate quiz scores
- [ ] Add question navigation

### Phase 4 — Study Planner

- [ ] Create task input form
- [ ] Add tasks dynamically
- [ ] Complete tasks
- [ ] Delete tasks
- [ ] Save tasks with localStorage

### Phase 5 — Mock Tests

- [ ] Add countdown timer
- [ ] Add test controls
- [ ] Implement marking rules
- [ ] Display results
- [ ] Add answer review

### Phase 6 — Progress Tracking

- [ ] Save quiz attempts
- [ ] Calculate accuracy
- [ ] Display subject performance
- [ ] Update dashboard statistics

### Phase 7 — Algorithm Visualizer

- [ ] Animate bubble sort
- [ ] Add next-step control
- [ ] Add pause and reset
- [ ] Implement binary search

### Phase 8 — Deployment

- [ ] Test all pages
- [ ] Review responsive layouts
- [ ] Fix navigation issues
- [ ] Publish updated website
- [ ] Update documentation

---

## JavaScript Integration

JavaScript will make the website interactive.

The first version will use vanilla JavaScript.

### Planned JavaScript Features

1. Quiz answer checking
2. Score calculation
3. Dynamic question rendering
4. Study task management
5. Local storage
6. Mock test timer
7. Progress calculations
8. Algorithm animations

### Connecting JavaScript

Create a file named `script.js`.

Add the following inside the HTML head or
before the closing body tag.

```html
<script src="script.js" defer></script>
```

Example JavaScript:

```javascript
const studentName = "Aman";
const correctAnswers = 8;
const totalQuestions = 10;

const accuracy = (correctAnswers / totalQuestions) * 100;

console.log(studentName);
console.log(`Accuracy: ${accuracy}%`);
```

---

## Git and GitHub Workflow

### Check Git Status

```bash
git status
```

### Check Current Branch

```bash
git branch
```

### Stage Changes

```bash
git add index.html style.css
```

### Commit Changes

```bash
git commit -m "Improve dashboard design"
```

### Push Changes

```bash
git push
```

This command requires an upstream branch to be configured.

For a first push of a connected main branch:

```bash
git push -u origin main
```

### Create a Feature Branch

```bash
git switch -c feature/javascript
```

### Return to Main

```bash
git switch main
```

### Merge a Feature Branch

```bash
git merge feature/javascript
```

---

## Deployment

The frontend can be deployed using GitHub Pages.

### Deployment Steps

1. Push the project files to GitHub.
2. Open the repository.
3. Go to Settings.
4. Open Pages.
5. Select Deploy from a branch.
6. Select main.
7. Select /(root).
8. Click Save.
9. Open the published website link shown in Pages settings.

GitHub Pages supports static HTML, CSS and browser JavaScript.

A future server-side backend will require separate hosting.

---

## Testing

Before publishing an update, check the following.

### Navigation

- [ ] Dashboard opens correctly
- [ ] Subject links work
- [ ] Practice page opens
- [ ] Mock test page opens
- [ ] Planner page opens
- [ ] Visualizer page opens
- [ ] Progress page opens

### Design

- [ ] CSS loads on every page
- [ ] Text is readable
- [ ] Cards align correctly
- [ ] Sidebar works on desktop
- [ ] Layout adapts to mobile screens
- [ ] Buttons have visible focus states

### JavaScript

- [ ] Quiz answers are checked correctly
- [ ] Scores are calculated correctly
- [ ] Tasks are saved
- [ ] Timer stops correctly
- [ ] Progress updates after attempts

JavaScript checks apply as those features are implemented.

---

## Future Improvements

- User accounts
- Personalized study recommendations
- Advanced performance charts
- Topic-wise question filtering
- Bookmarkable questions
- Revision reminders
- Backend API
- Database integration
- AI-assisted study planning
- AI-generated explanations reviewed for accuracy

---

## Learning Outcomes

This project provides practical experience in:

- Building semantic HTML pages
- Styling responsive layouts
- Using Flexbox and Grid
- Connecting JavaScript to HTML
- Handling browser events
- Managing application state
- Saving data in local storage
- Tracking code changes with Git
- Managing branches
- Publishing a website
- Writing project documentation

---

## Contributing

Contributions and suggestions are welcome.

### Contribution Steps

1. Fork the repository.
2. Clone your fork.
3. Create a feature branch.
4. Implement your changes.
5. Test the changes.
6. Commit your work.
7. Push your branch.
8. Open a pull request.

Example branch:

```bash
git switch -c feature/new-quiz
```

Example commit:

```bash
git commit -m "Add new practice questions"
```

---

## License

This project uses the MIT License.

See the [LICENSE](LICENSE) file for the full terms.

---

## Author

**Priyam Kumar**

GATE CSE learner and aspiring web developer.

### Interests

- Computer Science
- Web Development
- JavaScript
- Data Structures and Algorithms
- GATE Preparation
- Open Source

---

## Project Status

**Under Development**

HTML and CSS layouts are the foundation of the project.

JavaScript functionality is being planned and developed
feature by feature.

---

## Acknowledgements

- MDN Web Docs
- Git Documentation
- GitHub Documentation
- JavaScript Learning Resources
- GATE CSE Learning Community

---

## Support

If you find this project useful, consider starring
the repository on GitHub.