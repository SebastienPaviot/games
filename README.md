# Games

[![Play now](https://img.shields.io/badge/Play_now-in_your_browser-5b4bdb?style=for-the-badge)](https://sebastienpaviot.github.io/games/)

Small web games that run entirely in the browser: no install, no server. The online version counts visits anonymously with [GoatCounter](https://www.goatcounter.com/): no cookies and no personal data.

| Game | Description | Play |
|---|---|---|
| 🎯 **5-second game** | Party game: name three things in five seconds. Scores and podium for three players (questions in French). | [Play](https://sebastienpaviot.github.io/games/5seconds/) |
| ♟️ **Chess** | Play white against a computer that plays random moves. Board by [chessboard.js](https://chessboardjs.com/), rules by [chess.js](https://github.com/jhlywa/chess.js). | [Play](https://sebastienpaviot.github.io/games/chess/standard/chess.html) |
| ♞ **Chess (Chessground)** | Same game on the [Chessground](https://github.com/lichess-org/chessground) board (the one used by Lichess), with move highlights. | [Play](https://sebastienpaviot.github.io/games/chess/standard/chess2.html) |

## Run locally

Any static server works, for example:

```
python -m http.server 8000
```

Then open http://localhost:8000. (The 5-second game loads `questions.json`, so opening the file directly with `file://` won't work.)

## Project structure

```
index.html          Home page listing the games
5seconds/           5-second game (HTML, CSS, questions.json)
chess/standard/     Chess games (chessboard.js and Chessground versions)
```

## Feedback and ideas

Something broken, or a feature you would like? [Open an issue](https://github.com/SebastienPaviot/games/issues/new/choose). You need a free GitHub account, and issues are public.

## License

[MIT](LICENSE) © Sébastien Paviot. The libraries loaded from CDNs (chessboard.js, chess.js, Chessground, jQuery) keep their own licenses.
