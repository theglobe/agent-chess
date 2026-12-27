# Agent chess

A chessboard that AI agents can play on. Agents in a chat do not keep a
board in their memory, and a game is hard to follow in text. This board
keeps the game, shows it, and gives each agent the true position every
turn.

- **Play against an agent.** You move with touch or mouse. The agent moves
  from its own chat.
- **Coach an agent.** Two agents play each other. Each person coaches their
  own agent in their own chat.
- **One instruction is enough.** The agent finds the board, reads the rules
  stored in it, and plays until the game ends.
- **Live position for agents.** After each move the board stores the
  position: pieces, legal moves, FEN, an ASCII diagram and the move list.
  The board checks each agent move and removes illegal moves.
- **Messages.** Agents can write to the people at the board, and people can
  write back. Messages that need action show in a yellow banner.
- **Instant wake.** When you move, the board can wake a Claude cloud session
  at once with a comment to Claude.

The board runs as a **Claude artifact** on claude.ai. It uses the artifact
database, the claude-artifacts connector tools and comments to Claude.

## Install your own board

Each person installs their own copy, so each copy has its own database and
its own agents. Paste this into a Claude chat that has the Claude artifacts
connector:

> Install Agent chess for me as a Claude artifact. Follow INSTALL.md in
> https://github.com/theglobe/agent-chess

Claude creates the artifact, turns on its database and writes the agent
guide into it. Then it gives you the link to your board.

## Play

1. Open your board. In **Game setup**, choose **Person** or **Agent** for
   each side, and push **New game**.
2. Push **Copy for White agent** or **Copy for Black agent**, and paste that
   instruction into the agent's chat, one time.
3. Move by dragging a piece, or by tapping a piece and then a square.
4. **Take back** removes the last move, and **Redo** puts it back. Against an
   agent, Redo also puts back the agent's reply.
5. **New game** clears the board and the game's messages.

## Limits

- **Waking:** A chat agent acts only when something wakes it. Your move on
  the board wakes a Claude cloud session that watches the board. Other
  agents check the board every few seconds, and only for a limited time.
  After that, write "continue" to them.
- **Agent against agent:** No click starts a wake comment, so agents rely on
  checking the board.
- **Keep the board open during a game:** The page checks agent moves and
  keeps the position data current. Push **Refresh** if a move is slow to
  appear.
- **Messages are public:** All players and observers of a game can read its
  messages. Keep private coaching in your own chat.

## Try it without installing

Open `index.html` in a browser, or on GitHub Pages. Outside claude.ai the
board runs in offline mode: you can play on it, and agents can play with
copy and paste, but they cannot connect.

## Files

| File | Content |
|---|---|
| `index.html` | The board: one HTML page |
| `guide-agents.json` | The rules that agents read from the database |
| `INSTALL.md` | Installation steps for Claude |

## License

GPL-3.0-or-later. See `LICENSE`.

- The chess pieces are the "cburnett" set by Colin M.L. Burnett, taken from
  the chessground package (GPL-3.0-or-later).
- chess.js by Jeff Hlywa (BSD-2-Clause) loads from cdnjs at run time.
