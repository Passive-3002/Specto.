[README.md](https://github.com/user-attachments/files/36301442/README.md)
# Specto.
Hi! Im Passive an i have created a voiced AI with constant updates.
# Specto.AI

A small chat assistant that lives in a single HTML file, with an animated face, a voice, accounts and saved chats.
This runs its face on claude. srry...

## Features

- **Animated face:** blinks, looks around, follows your cursor, and opens its mouth with word-by-word lip sync while it talks
- **Voice:** replies are read aloud using the browser's built-in speech (no downloads, no API keys for voice)
- **Accounts and saved chats:** switch accounts and reopen old chats from Settings
- **Usernames:** change your username once every 48 hours
- **Drawing:** ask it to draw something and it shows an SVG picture (the code is never read aloud)
- **Commands:** `relick` starts a new chat (old ones stay saved), `username NewName` renames you, `exit` says goodbye

## Running it

Open `index.html` in a browser. There is nothing to install or build.



## Notes

- Accounts and chats are stored in the browser's `localStorage`. They stay on that device and are lost if the browser data is cleared.
- The 48-hour username limit is enforced in the browser only, so it is not a real lock.

## License

MIT, see `LICENSE`.
