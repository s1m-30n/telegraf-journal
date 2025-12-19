# The Telegraf Journal
*My personal guide to building Telegram bots with Telegraf.js*

Official docs can often be terse or abstract. This journal documents practical patterns, "gotchas", and working code snippets for building real bots.

---

## 1. The Setup (That Actually Works)

Don't overcomplicate it. You need `telegraf` and `dotenv` to keep your token safe.

```bash
npm install telegraf dotenv
```

**Standard Boilerplate:**
This is the skeleton you'll use 99% of the time.

```javascript
require('dotenv').config();
const { Telegraf } = require('telegraf');

const bot = new Telegraf(process.env.BOT_TOKEN);

// ... your logic here ...

bot.launch().then(() => {
    console.log('Bot started successfully');
});

// Enable graceful stop
process.once('SIGINT', () => bot.stop('SIGINT'));
process.once('SIGTERM', () => bot.stop('SIGTERM'));
```

---

## 2. Understanding `ctx` ( The Context)

Use `ctx` for everything. It's the "state" of the current update.

*   `ctx.reply('msg')` -> Shortcut for sending a message to the chat the update came from.
*   `ctx.from` -> Info about the user (ID, username, first_name).
*   `ctx.chat` -> Info about the chat (ID, type: private/group).
*   `ctx.message` -> The actual message object (contains text, photos, etc.).

**Tip:** `ctx.reply` supports generic formatting options like Markdown or HTML:
```javascript
ctx.reply('*Hello* functional world', { parse_mode: 'Markdown' });
```

---

## 3. Middleware: The Onion Model

Telegraf uses an "onion" model. Request goes IN through middleware, and response comes OUT.

```javascript
bot.use(async (ctx, next) => {
    const start = Date.now();
    await next(); // Pass control to the NEXT middleware (inner layer)
    const ms = Date.now() - start;
    console.log(`Response time: ${ms}ms`); // This runs AFTER the inner logic finishes
});
```

*   **Crucial:** If you don't call `next()`, the bot stops processing there. No other handlers will run.

---

## 4. Handling Input

Forget huge `if/else` chains. Use Telegraf's matchers.

```javascript
// Exact match
bot.command('start', (ctx) => ctx.reply('Welcome!'));

// Text matching
bot.hears('hi', (ctx) => ctx.reply('Hey there!'));

// Regex (Powerful)
bot.hears(/buy (.+)/i, (ctx) => {
    const item = ctx.match[1]; // Captured group
    ctx.reply(`You want to buy: ${item}`);
});
```

---

## 5. Keyboards vs Inline Keyboards

This confuses everyone.

### Reply Keyboard (The Menu)
Replaces the user's keyboard with buttons. Good for persistent main menus.

```javascript
const { Markup } = require('telegraf');

bot.command('menu', (ctx) => {
    return ctx.reply('Choose an option:', Markup.keyboard([
        ['ðŸ”Ž Search', 'ðŸ“ˆ Popular'], // Row 1
        ['ðŸ”§ Settings', 'â“ Help']    // Row 2
    ]).resize()); // .resize() is vital, otherwise buttons are huge
});
```

### Inline Keyboard (The Action)
Buttons inside the chat bubble. Good for specific actions on a specific item.

```javascript
bot.command('vote', (ctx) => {
    return ctx.reply('Do you like Telegraf?', Markup.inlineKeyboard([
        Markup.button.callback('Yes', 'vote_yes'),
        Markup.button.callback('No', 'vote_no')
    ]));
});

// Handling the click
bot.action('vote_yes', (ctx) => {
    ctx.answerCbQuery('Thanks for voting!'); // Removes the loading animation
    ctx.editMessageText('You voted Yes! ðŸŽ‰'); // Updates the message
});
```

---

## 6. Wizards & Scenes (Multi-step Forms)

*The documentation explains this poorly.* Think of a Scene as a "room". When a user enters the room, only logic inside that room applies. A Wizard is a special scene for linear steps.

**Need strictly sequential input? Use a Wizard.**

1.  **Define Steps:**
    ```javascript
    const { Scenes, session } = require('telegraf');
    
    const superWizard = new Scenes.WizardScene(
        'super-wizard',
        // Step 1
        (ctx) => {
            ctx.reply('What is your name?');
            return ctx.wizard.next();
        },
        // Step 2
        (ctx) => {
            ctx.wizard.state.name = ctx.message.text; // Store data
            ctx.reply('What is your email?');
            return ctx.wizard.next();
        },
        // Step 3
        (ctx) => {
            const name = ctx.wizard.state.name;
            const email = ctx.message.text;
            ctx.reply(`Done! Name: ${name}, Email: ${email}`);
            return ctx.scene.leave();
        }
    );
    ```

2.  **Register & Use:**
    ```javascript
    const stage = new Scenes.Stage([superWizard]);
    
    bot.use(session()); // Required for scenes
    bot.use(stage.middleware());
    
    bot.command('signup', (ctx) => ctx.scene.enter('super-wizard'));
    ```

---

## 7. Common Gotchas

1.  **Bot not responding in groups?**
    *   If Privacy Mode is ON (default) in @BotFather, your bot only sees commands starting with `/` unless it's an admin. Turn Privacy Mode OFF if you need it to read all messages.
    
2.  **`ctx.session` is undefined?**
    *   You forgot `bot.use(session())`.
    
3.  **Buttons stuck loading?**
    *   You forgot `ctx.answerCbQuery()` in your `bot.action` handler.

4.  **Formatting errors?**
    *   If you use Markdown mode, you *must* escape special characters. It's often safer to use HTML mode or no formatting if user input is involved.

---

## 8. TypeScript Setup

Telegraf has built-in TypeScript support. Here is the leanest setup to get going.

### Install
You need typescript type definitions for Node.

```bash
npm install telegraf dotenv
npm install -D typescript @types/node ts-node
```

### Setup `tsconfig.json`
Run `npx tsc --init` or use this minimal config:

```json
{
  "compilerOptions": {
    "target": "ES6",
    "module": "CommonJS",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true
  }
}
```

### The Bot (`bot.ts`)
The key is extending the default `Context` interface to ensure your custom properties (session data, scene state) are typed.

```typescript
import { Telegraf, Context } from 'telegraf';
import * as dotenv from 'dotenv';

dotenv.config();

// 1. Define your own Context interface
interface MyContext extends Context {
    myProp?: string; // Example custom property
}

const bot = new Telegraf<MyContext>(process.env.BOT_TOKEN as string);

bot.start((ctx) => {
    ctx.reply('Welcome TypeScript User!');
});

bot.help((ctx) => ctx.reply('Send me a sticker'));

bot.launch().then(() => {
    console.log('Bot started');
});

// Enable graceful stop
process.once('SIGINT', () => bot.stop('SIGINT'));
process.once('SIGTERM', () => bot.stop('SIGTERM'));
```

---

## 9. Running with a Server (Webhooks)

Polling is fine for development, but for production (and cost efficiency), you often want **Webhooks**. This means Telegram *pushes* updates to your server.

### Express.js Example

```bash
npm install express
```

```javascript
const express = require('express');
const { Telegraf } = require('telegraf');

const bot = new Telegraf(process.env.BOT_TOKEN);
const app = express();
const PORT = 3000;
const WEBHOOK_PATH = '/telegraf-secret-path';

// 1. Set the webhook (run this once, or on startup)
// URL must be HTTPS and public
bot.telegram.setWebhook(`https://your-domain.com${WEBHOOK_PATH}`);

// 2. Register the middleware
// This automatically handles the update processing
app.use(bot.webhookCallback(WEBHOOK_PATH));

app.get('/', (req, res) => res.send('Bot is running!'));

app.listen(PORT, () => {
  console.log(`Express running on port ${PORT}`);
});
```

### Fastify Example

Fastify is faster, but `webhookCallback` is designed for standard node `req, res`. With Fastify, we can manually handle the update.

```bash
npm install fastify
```

```javascript
const fastify = require('fastify')();
const { Telegraf } = require('telegraf');

const bot = new Telegraf(process.env.BOT_TOKEN);
const WEBHOOK_PATH = '/telegraf-secret-path';

bot.telegram.setWebhook(`https://your-domain.com${WEBHOOK_PATH}`);

// Explicitly handle the POST request
fastify.post(WEBHOOK_PATH, (req, rep) => {
    // req.body contains the Telegram update object
    bot.handleUpdate(req.body, rep.raw); 
});

fastify.listen({ port: 3000 }, () => {
    console.log('Fastify server running');
});
```

