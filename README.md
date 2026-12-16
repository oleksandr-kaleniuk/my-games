# My Games

A collection of small browser games that work on a phone. Each game is a single self-contained HTML file.

## Games

| Game | Folder | Description |
|------|--------|-------------|
| Word Trail | `games/word-trail/` | Swipe across neighbouring letters to make English words. When the round ends you see the words you missed, and you can tap any word for its definition. |
| Spin Maze | `games/spin-maze/` | Race a cat to the cheese through a maze that rotates and flips, which trains mental rotation and planning. Levels get bigger and faster. |

## Playing

- Open `index.html` for the game menu, or open a game's `index.html` directly.
- No build step and no installation needed.

## Adding a new game

1. Create a folder `games/<game-name>/` with an `index.html` in it.
2. Add a link to it in the root `index.html` and a row in the table above.

## Credits

Word Trail's word list comes from [SCOWL](http://wordlist.aspell.net/) via the `wordlist-english` npm package (see its copyright terms). Definitions are loaded at play time from [dictionaryapi.dev](https://dictionaryapi.dev/).
