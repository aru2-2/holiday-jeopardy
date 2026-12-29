# Holiday Jeopardy

A browser-based Jeopardy-style trivia game with a holiday theme. It includes Christmas traditions, holiday movies and music, characters, food, New Year's trivia, and a Final Jeopardy round.

## Play

Open `holiday-jeopardy.html` in a modern web browser.

No installation or build step is required. Internet access is only needed to load the optional Google Fonts; the game itself is fully contained in the HTML file.

## How to use

1. Use the team name fields at the top to name each team.
2. Select a question value on the board to open a clue.
3. Reveal the answer, then mark each team as correct or wrong.
4. Use **Done** to mark the selected clue as answered. Choose **Put back on board** if the clue should remain available.
5. Adjust scores manually with the `+50` and `-50` buttons.
6. Select **Final Jeopardy** for the final-round wager and answer.
7. Select **New game** twice to clear the scores and answered clues.

The game starts with four teams. Teams can be added or removed during play, from two to six teams.

## Features

- Five holiday trivia categories with 100-500 point clues
- Final Jeopardy round with team wagers
- Multiple teams with editable names and live scoring
- Answered clues that remain visible but are marked unavailable
- Automatic saving in browser local storage
- Responsive layout for desktop and mobile
- Keyboard focus indicators and reduced-motion support

## Customizing questions

Edit the `CATEGORIES` and `FINAL` constants in `holiday-jeopardy.html` to replace or add trivia. Each clue has a `q` property for the question and an `a` property for the answer.