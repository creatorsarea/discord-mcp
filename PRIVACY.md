# Privacy Policy

Last updated: December 24, 2026

Discord MCP is open source software that connects a Discord bot to an AI assistant through the Model Context Protocol (MCP). Anyone can run it with their own Discord bot. This page explains what the software does with the data of the members of the servers where such a bot is installed.

## Who is responsible for the data

Each bot is run by its own **operator**: the person or organization that created the bot and runs this software. The operator chooses the servers, the AI assistant and how long data is kept, and is responsible for the data their bot handles.

The authors of this software do not run these bots. They do not receive any data from them and cannot read, correct or delete it.

## What the software can access

The software reads messages and server details when the operator, or the AI assistant acting for them, makes a request. Depending on the request and on the bot's permissions, this can include:

- **Messages**: text, embeds, attachment details, author, date and replies, in the channels the bot can see, and private messages exchanged with the bot.
- **Members**: Discord user ID, username, display name, server nickname, roles and join date.
- **Server information**: channels, roles, permissions, invites, webhooks, emojis, bans, scheduled events and voice channels.

While it is running, the software also keeps some data sent by Discord in memory, such as channels, roles and a few members. If the operator leaves the optional Server Members intent on, this includes the full member list of each server, so that members can be found by name. This data disappears when the software stops.

## How the data is used

The software uses the data only to carry out the requests it receives, for example to read a channel, find a message, update a role or moderate a server. It contains no advertising, analytics or profiling.

## Where the data goes

- **The software does not store Discord data.** It has no database and does not save messages or member data to files. Its default logs do not include them.
- **The AI assistant.** The result of each request is returned to the MCP client chosen by the operator, which usually sends it to an AI provider. The client and the provider may keep a copy, such as a conversation history, under their own settings and privacy policies.

The software does not send Discord data to anyone else.

## AI training

The software does not train AI models. Whether an AI provider may use the data it receives for training depends on that provider and on the operator's settings.

## How long the data is kept

The software keeps nothing after it stops. Copies held by the AI assistant are kept for as long as the operator's settings and the provider's policy allow.

## Your rights

To find out what data about you is kept, or to ask for it to be deleted, contact the **operator of the bot**. Their contact details should be in the bot's description on Discord. If they are not, ask the administrators of the server where you saw the bot.

Please do not open an issue in this repository for such a request: the authors of the software have no access to the data.

## For operators

If you run this software, you must follow the [Discord Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy) and the privacy laws that apply to you. In particular, give your users a way to contact you, for example in your bot's description, and handle their deletion requests.

## Changes

Any change to this policy is published on this page, with a new date at the top.
