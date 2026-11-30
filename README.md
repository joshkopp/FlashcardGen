# Flashcard Generator

Paste notes or upload a PDF or Word document and get a deck of flashcards to study, with flip cards, a missed-card review round and export.

**Live:** [joshkopp.github.io/FlashcardGen](https://joshkopp.github.io/FlashcardGen/)

## How it works

- PDFs are read with [PDF.js](https://mozilla.github.io/pdf.js/) and Word files with [mammoth.js](https://github.com/mwilliamson/mammoth.js), both in the browser.
- The text is turned into question-and-answer cards by an AI model behind a small serverless endpoint.
- Single static page, no build step.
