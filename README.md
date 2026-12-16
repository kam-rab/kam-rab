## Hi, I'm Kam 

I'm an Economics major at Northwestern University ('27) with minors in Artificial Intelligence, Mathematics, and Legal Studies. I code for research, and I've also been working on personal projects, for fun, since high school! Below you can find some of my projects. I particularly love working on AI... both analyzing its impact on the world, and creating it myself!

[kamrabizadeh@gmail.com](mailto:kamrabizadeh@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kameron-rabizadeh/)
<!-- Add the OPI website here or on the OPI card once it's live. -->

---

## Research

### [Occupational Power Index (OPI)](https://github.com/occupational-power)

A composite index of structural power across **831 U.S. occupations**, used to map who is protected, and who is exposed, as AI reshapes work.

#### Short Details

- **Method:** the geometric mean of an autonomy index (esoteric knowledge, accountability, task discretion) and a political-power index (licensing, lobbying, union coverage, employment size).
- **Robustness:** in 99.99% of 173,050 alternative weighting scenarios, the rankings kept a Spearman ρ of 0.90 or higher with the baseline results.
- **Applications:** Cross-analysis with AI exposure measures identifies occupations with the greatest/least power to respond to jurisdictional and wage threats posed by AI. Regressions against demographic groups identify the most exposed employees by race, age, gender, education. 

![Code release: coming soon](https://img.shields.io/badge/code%20release-coming%20soon-orange)

---

## Personal projects

### [Minichess](https://github.com/kam-rab/minichess)

Play a 5x5 minichess game against my AI agent! It's fully handwritten (only using Numpy!), structured similar to Leela / AlphaZero.

<img src="minichess_icon.png" width="400">

#### Super Brief Details
- **Agents:** a MLP shared trunk split into value, policy, and moves-left heads predicts the corresponding value, best moves, and number of moves left for any given game state.
- **MCTS:** network outputs are used in Monte Carlo Tree Search to evaluate the best move in any position.
- **Background:** I always loved chess, and have wanted to make an AlphaZero style chess player for a long time. When my Machine Learning class had an open-ended final project, I took it!

### [Scrabble AI](https://github.com/kam-rab/Scrabble-AI)

Win your next Scrabble game with an engine that finds the best moves for any position! It calculates every legal move on the board and scores them with a neural network trained by self-play.

<img src="scrabble_icon.png" width="400">

#### Super Brief Details

- **Move generation:** the dictionary is compiled into a GADDAG, which lets the solver list every legal play for a rack, blanks included, in one pass.
- **Move ranking:** a hybrid CNN + MLP network in PyTorch predicts each move's score margin for the rest of the game, then a one-step expectiminimax lookahead over possible opponent racks refines the top picks.
- **Background:** I like playing scrabble, and I built this after the New York Times released Crossplay so I could beat my friends. It worked 😅

### [Snake Bot](https://github.com/kam-rab/snake-bot)

A bot that beats the Google snake game for you! By reading the screen and sending its own keypresses.

<img src="snake_icon.png" width="400">

#### Super Brief Details

- **Strategy:** it uses A* to find shortcuts to the apple from a Hamiltonian path that visits every tile on the board.
- **Vision:** real-time screenshots find the board, the apple, and the snake's length, then plays in real time.
- **Background:** started in 2021 as a reinforcement learning project. I switched to path planning after the RL model proved slow to train and worse at actually winning.
  

