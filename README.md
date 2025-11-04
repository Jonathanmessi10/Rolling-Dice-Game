# Dice Game — Two Player, Best-of-3

A simple browser dice game for two players. Players alternate rolling a single die. When a player rolls a 6 they win that round. The match is best of three rounds (first to 2 round-wins wins the game).

## How to run
1. Open [index.html](index.html) in your browser.
2. Use the "Roll Dice" button to roll. The die image updates from the images in the [assets/](assets/) folder.

## Rules
- Players alternate turns.
- If the rolled value is 6, the current player wins the current round.
- The game is played for up to 3 rounds. The first player to win 2 rounds wins the match.
- After a round win, click "Play Next Round" to continue (unless a player already reached 2 wins).
- After the match ends, click "Play Again" to reset.

## Controls / UI
- Roll Dice — roll the die and progress turns.
- Play Next Round — advance to the next round after a round is decided.
- Play Again — resets the whole match and round tracking.
- Round number and per-round points are shown in the UI.

## Files
- [index.html](index.html) — game UI and markup.
- [style.css](style.css) — styles for the UI.
- [script.js](script.js) — game logic and UI interaction.
- [assets/](assets/) — dice images (dice-1.png … dice-6.png).
- [README.md](README.md) — this file.

## Key functions (see script.js)
- [`rollDice`](script.js) — handles rolling and checking for a 6.
- [`playNextRound`](script.js) — prepares the UI for the next round.
- [`playAgain`](script.js) — resets the match state.
- [`checkWinnerFun`](script.js) — decides the match winner after rounds.
- [`updatePointsFun`](script.js) — updates per-round score markers.
- [`resetPoints`](script.js) — clears the round markers.

## Screenshots
Six screenshots showing gameplay, rounds, and final win states are attached.

- Screenshot 1 — Start of game  
  ![Screenshot 1](IMAGES/1.png)
- Screenshot 2 — Player 1 rolls  
  ![Screenshot 2](IMAGES/2.png)
- Screenshot 3 — Player 2 rolls  
  ![Screenshot 3](IMAGES/3.png)
- Screenshot 4 — Round won (6 rolled)  
  ![Screenshot 4](IMAGES/4.png)
- Screenshot 5 — Match progression  
  ![Screenshot 5](IMAGES/5.png)
- Screenshot 6 — Match winner screen  
  ![Screenshot 6](IMAGES/6.png)


## Notes / Tips
- To change the dice images, replace files in [assets/](assets/).
- To tweak round count or win conditions, update logic in [`script.js`](script.js).

Enjoy!