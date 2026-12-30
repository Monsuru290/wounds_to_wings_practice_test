Wounds to Wings English Test — Free Practice Questions

A simple, interactive web-based practice exam app designed to help learners prepare for the Wounds to Wings English Test with free practice questions, customizable test lengths, a countdown timer, instant scoring, and question review.

Features

Customizable Practice Tests: Choose the number of questions (slider up to 167 questions) and set a custom time limit (or 0 for unlimited time).

Quick Presets: Jump straight in with pre-configured modes:

Quick: 10 questions / 5 minutes

Standard: 50 questions / 60 minutes

Full: 100 questions / 120 minutes

Interactive Quiz Interface:

Live countdown timer and progress tracker

Previous/Next navigation buttons

Flag questions to review before submitting

Question navigator grid with status indicators (Unanswered, Answered, Flagged)

Instant Results & Review: View your score, percentage, pass/fail badge, breakdown of correct/incorrect/unanswered questions, time taken, and a full question-by-question review.

Test History: Track past attempts and clear history at any time.

Project Structure

├── index.html      # Main app interface (Home, Quiz, Results, History views)
├── style.css       # Styling and layout
├── apps.js         # Quiz logic, timer, scoring, and history management
└── package.json    # Node.js project configuration (optional for local server)


Getting Started

Option 1: Open Directly in Browser

Simply download or clone the repository and open index.html in any modern web browser.

git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME


Option 2: Run with Node.js / Live Server

If you are using the included package.json setup:

npm install
npm start


Customization

Updating the Question Count: If you add or remove questions in apps.js, update the max attribute on the #question-count slider in index.html to match your total number of questions.

Presets: You can adjust the preset buttons (data-count and data-time) inside the #view-home section of index.html.

License

This project is open source and available under the ISC License.
