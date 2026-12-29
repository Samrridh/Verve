# Verve

A Python Discord bot that lets you play interactive tic-tac-toe directly in a Discord channel — alone, against a friend, or against a minimax-powered opponent.

[Add Verve to Discord](https://discord.com/oauth2/authorize?client_id=1394718809763614801) · [Run locally](#run-locally)

## Preview

<img width="802" height="485" alt="Verve project preview" src="https://github.com/user-attachments/assets/ae4c0f4d-1cb9-4559-b470-d156cab11fee" />

## Features

| Mode | How it works |
| --- | --- |
| Solo | Play both sides of a game using interactive buttons. |
| With a friend | Challenge a Discord member and alternate turns. |
| Against the bot | Play X against a minimax opponent playing O. |

- Interactive 3×3 game board with Discord buttons.
- Occupied squares are disabled; moves from other users are rejected.
- Automatic turn tracking, win detection (rows, columns and diagonals), and draw detection.
- Game-over state prevents further moves.

## Commands

| Command | Action |
| --- | --- |
| `!ttt` | Open the game-mode menu. |
| `!ttt @friend` | Start a match against the tagged Discord member. |

## Run locally

1. Install Python and create a bot in the [Discord Developer Portal](https://discord.com/developers/applications). Enable the Message Content privileged intent for the bot.
2. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/Samrridh/Verve.git
   cd Verve
   python -m venv .venv
   ```

   Activate the virtual environment (`source .venv/bin/activate` on macOS/Linux or `.venv\Scripts\Activate.ps1` in Windows PowerShell), then:

   ```bash
   pip install -r requirements.txt
   ```

3. Create a local `.env` file (never commit the bot token):

   ```dotenv
   DISCORD_BOT_TOKEN=your_bot_token_here
   ```

4. Run `python app.py`, invite your bot to a test server, then send `!ttt` in a channel the bot can read and write to.

## Project structure

| File | Purpose |
| --- | --- |
| `app.py` | Discord bot, command registration, and mode selection |
| `friend.py` | Two-player board and turn handling |
| `bot.py` | Single-player board and minimax algorithm |
| `requirements.txt` | Python dependencies |

## Limitations

The current implementation holds game state in memory. Games are not restored after a process restart; there is no persistent scoreboard. The hosted bot's availability is not verified here.

No license file is currently present in the repository.
