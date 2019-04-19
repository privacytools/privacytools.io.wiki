Frequently asked questions about [Privacytools.io chat](https://matrix.to/#/#general:privacytools.io)

## How do I log in on another client?

Homeserver: `https://chat.privacytools.io`

Identity Server: `https://vector.im`

If you fill in your complete username (`@username:privacytools.io`) when signing in it should fill in the above info automatically. 

**Bonus question: Why do I need to use vector.im?** You don't necessarily need to. Feel free to use another one but note that Identity Servers are not federated. Once more development is done to that regard we will host our own.

## Why is it so slow?

A little bit of lag is expected due to how the Matrix protocol currently functions, especially when first joining large rooms. If it’s *really* slow, you’re probably a member of the `matrix.org` homeserver. You can check by looking what comes after the `:` but if you’re not sure, you probably are a member of theirs since it’s the default in most clients. The `matrix.org` server is terrible. You should strongly consider joining another public server like `chat.privacytools.io` or one on [this list compiled by hello-matrix.net](https://www.hello-matrix.net/public_servers.php).

## Is #general:privacytools.io chat encrypted?

Messages sent to the `#general` chat are encrypted from with client-to-server encryption, i.e. HTTPS. This means that your messages can't be viewed by an attacker on your network, or your ISP, etc. **However**, because this is a public chat room anybody can view your messages if they are a member, and newcomers will be able to see all message history. Do not say anything in rooms that don't use End-to-End (E2E) encryption that you wouldn't want tied to you personally.

* [Public log on view.matrix.org](https://view.matrix.org/room/!tYmNuaXMRnHEZWdDqp:privacytools.io/)

## Why is it not E2E encrypted?

As it's a public and anyone can join, End-to-End encryption (E2EE) wouldn't provide additional value. It might also make participating more difficult as not all Matrix clients support E2EE and it gets more difficult as the room grows.

## Why do XMPP users keep joining and leaving all the time?

[It's an issue with the XMPP bridge](https://github.com/matrix-org/matrix-bifrost/issues/63)

## Isn't Matrix behind Cloudflare?

Matrix.org is, Privacytools.io isn't. If you use our homeserver and [our Riot install](https://riot.privacytools.io/), you should be good.

## What happens when I remove a message in Riot?

Your homeserver will send a removal request for that message and some clients will render it as a black line, but by editing the source it's possibly for homeserver to not respect it and do nothing. If the room is bridged to protocols that don't support message removals (IRC, XMPP), their users see nothing happening. Don’t say anything you wouldn’t want to remain in the chat forever. 