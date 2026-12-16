# Chess AI Coach

A mobile-first, dark-themed chess practice and completed-game review app.

## Features
- Interactive legal-move chessboard with move history, undo, board flip, and reset.
- Practice mode with on-demand Stockfish position analysis.
- Completed-game PGN import for reviewing a finished game's final position.
- Responsive layout designed for phones and desktop.

## Run locally
Open `index.html` from a local web server (recommended) or deploy the repository with GitHub Pages.

## GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Choose **Deploy from a branch**.
3. Select the default branch and the `/ (root)` folder, then save.
4. Open the published Pages URL after deployment completes.

## Notes
- The app loads chess.js and Stockfish from public CDNs, so an internet connection is required.
- Engine analysis is intentionally exposed only as an on-demand practice/review feature, not as live-game assistance.
- This is an initial MVP. PGN review currently loads the completed game's final position; move-by-move blunder review and richer explanations are planned next.
