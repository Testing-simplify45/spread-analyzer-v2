# Contributing to Option Spread Analyzer V2

Thanks for wanting to help. This is a small project, and every bit of help counts: bug reports, ideas, docs fixes and code.

## What this project is

A dashboard that shows live and historical option spreads (NFO-BFO). The backend is FastAPI (Python). The frontend is React, Vite and Tailwind. Market data comes from the Fyers API.

## Ways to help

Report a bug or a confusing screen by opening an issue.

Suggest a feature or an improvement.

Fix a typo or improve the README.

Pick an issue labelled "good first issue" and send a pull request.

## Before you start

First, look at the open issues to see if someone is already working on it.

For a big change, open an issue first and describe your idea. This saves you time if the change does not fit the project.

For a small fix, you can go straight to a pull request.

## Set up on your computer

Step 1: Fork this repo and clone your fork.

Step 2 (backend): go into the backend folder, copy .env.example to .env, add your own Fyers credentials, run pip install -r requirements.txt, then run uvicorn main:app --reload

Step 3 (frontend): go into the frontend folder, run npm install, then npm run dev

Step 4: Open http://localhost:5173 in your browser.

You need your own free Fyers API app to see live data. Never share or commit your keys or your .env file.

## Sending a pull request

Step 1: Create a new branch from main, for example fix-chart-axis.

Step 2: Make one focused change. Small pull requests get reviewed faster.

Step 3: Test it by running the app and checking the screen you changed.

Step 4: Write a clear title and say what you changed and why. Add a screenshot if the screen looks different.

Step 5: Open the pull request and wait for a review. I will try to reply within a few days.

## Code style

Keep names clear and simple.

Keep Python code readable and add short comments where the logic is not obvious.

Follow the style of the files around your change.

## Be kind

Be polite and patient with everyone. Questions are welcome, and no question is too basic.

## License

By contributing, you agree that your work will be released under the MIT License of this project.
