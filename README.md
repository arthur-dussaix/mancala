# Mancala

**Play it here: https://arthur-dussaix.github.io/mancala/**

Mancala with Kalah rules, in the browser. Play against four AI opponents or with a friend on the same device.

## Features

- **Kalah rules:** six pits per player, a store at each end, extra turn when your last seed lands in your store, capture by landing in an empty pit on your side.
- **Four bots:**
  - Seedling plays random moves.
  - Magpie is greedy and takes extra turns and the biggest capture it can see.
  - Tactician runs a 4-move minimax search.
  - Grandmaster runs an iterative-deepening alpha-beta search, up to 14 moves deep.
- **Two players on one device**, with the top row's numbers turned to face the second player.
- **Slow sowing animation**, so you can follow every marble.
- Remembers which bots you have beaten.

## How the AI works

The search is a negamax with alpha-beta pruning. When a move earns an extra turn, the same player moves again, so the score is not negated for that move. Moves that earn an extra turn or capture are searched first to prune more. Grandmaster deepens the search one move at a time until its time budget (about one second) runs out.

## Run it

It's a single `index.html` file with no dependencies. Open it in a browser.

## License

MIT. See `LICENSE`.
