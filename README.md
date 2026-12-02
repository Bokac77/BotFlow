        
![BotFlow Logo](Logo.jpeg)

# BotFlow 

BotFlow is a discord bot maker language with easy, simple and beginners-friendly syntax.

## Remark: Change from "env" file to ".env"

## Setup 
Works with Discord js only
Require Node JS, DiscordJS \n

`npm install discord.js`

# BotFlow (`.bfl`)

A lightweight, human-readable Domain-Specific Language (DSL) that transpiles into **discord.js (v14+)** — designed to let you build Discord bots quickly with clean, minimal syntax.

---

## Features

- **Simple Command Routing:** Built-in access control with `all`, `admin_only`, and `role`-based permissions.
- **Rich Message Replies:** Supports plain text, custom Embeds (`title`, `description`, hex `color`), and interactive buttons (`button`) with ephemeral responses.
- **Helpful Error Reporting:** Line-number syntax error messages (`[Line X]`) for fast debugging.
- **Zero-Boilerplate Output:** Automatically generates clean, runnable Node.js code using `discord.js` v14+.

---

## Project Structure

```text
botflow/
├── src/
│   └── transpile.js      # Transpiler that converts .bfl files into discord.js
├── examples/
│   └── bot.bfl           # Example BotFlow source file
├── output/
│   └── bot.js            # Auto-generated discord.js bot code
├── .env                  # Environment variables (DISCORD_TOKEN)
├── .gitignore            # Git ignore rules
└── package.json          # Project metadata and build/run scripts
```

### This is a open-source project anyone can fork it :)
