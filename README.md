# MTA & Discord Bridge

A bidirectional communication bridge between a **Multi Theft Auto (MTA)** server and a **Discord** server. Enables real-time cross-platform chat synchronization, database-backed account linking, and automated ACL permission management.

## Key Features

- **Bidirectional Chat:** Synchronizes messages in real time from Discord to in-game via MTA HTTP exports, and from in-game to Discord via webhooks.
- **Account Linking:** Links in-game accounts to Discord profiles using a 4-digit verification code system (`/register` in-game, `!register` on Discord).
- **Automated Permissions:** Automatically assigns MTA ACL groups based on database permission records.
- **Session Synchronization:** Keeps player nicknames and session states updated in MySQL on login, logout, and quit events.

## Tech Stack

- **Game Server:** Lua (MTA:SA 1.5.9+ HTTP Exports & ACL)
- **Bot & Bridge:** Node.js, `discord.js`, `express`, `mysql2`, `moment`
- **Database:** MySQL

## Prerequisites

- **Node.js** (v16+ recommended)
- **MySQL Server**
- **MTA Server** (v1.5.9 or higher)
- **Discord Bot Token** (from the Discord Developer Portal)

## Installation

### 1. Database Setup
1. Open your MySQL database manager.
2. Import `mta_server.sql` to create the required tables (`accounts`, `account_codes`, and `account_permissions`).

### 2. MTA Server Configuration
1. Move `meta.xml`, `mysql.lua`, `server.lua`, and `register.lua` into your MTA resources folder (e.g., `resources/[tools]/discord-bridge`).
2. **Database Connection:** Update `dbIp`, `dbPort`, `dcUser`, `dbPass`, and `dbName` in `mysql.lua`.
3. **Discord Webhook:** Paste your Discord channel webhook URL into `webhookURL` in `server.lua`.
4. **ACL Permissions:** Grant the resource `General.HTTP` access in `acl.xml` so the `sendToGame` function can be called externally.

### 3. Discord Bot Setup
1. Install dependencies in the bot directory:
   ,,,bash
   npm install discord.js mysql2 moment express
   ,,,
2. **Configuration:** Update `config.js` with your environment details:
   - `IP` and `PORT`: Your MTA server's IP and HTTP port.
   - `DBCONF`: Your MySQL connection credentials.
   - `TOKEN`: Your Discord Bot Token.
3. **Channel & Auth:** In `index.js`:
   - Set `channelID` to the target Discord channel ID.
   - Set `botlogin` (`username:password`) to the MTA ACL account credentials used for HTTP requests.

## Usage

1. Start the bot with `start.bat` or run:
   ```bash
   node index.js
   ```
2. **Link Accounts:**
   - **In-game:** Type `/register` to generate a 4-digit code.
   - **Discord:** Type `!register <code>` in the synced channel to complete linking.
3. **Chat:** Linked users can chat seamlessly between Discord and the MTA server.

## License

This project is licensed under the **MIT License**.
