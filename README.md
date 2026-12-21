# Relay

I built this chat app with my team in Web Systems at Michigan. Our first version rendered pages on the server. When we moved to React, I got to work on both sides of the API, from how Flask checks who owns a chat to how the browser loads older messages.

![Conversation layout with a thread about MapReduce and a model selector](relay.png)

*I added the longer reply to this preview to show how Relay displays Markdown. The current local build uses Echo, which repeats the last message.*

<p>
  <a href="images/welcome.webp"><img src="images/welcome.webp" alt="Relay home screen" width="49%" /></a>
  <a href="images/signup.png"><img src="images/signup.png" alt="Sign-up form with example details" width="49%" /></a>
</p>

## How it works

![React talks to a Flask REST API. Flask checks ownership, reads and writes SQLite, and calls the local Echo endpoint.](images/architecture.png)

There are two different limits in Relay. When you open a conversation, the browser asks for the latest **10 messages**. When you send a message, Flask includes up to **20 recent messages** in the request for a reply. Scrolling back through an old thread doesn't change which messages get sent.

## Two things I wanted to get right

**Who can open a chat?** Hiding someone else's conversation in the sidebar only solves half the problem. Flask checks the session against the conversation owner on both reads and writes. In a local test, a second account got a 403 even with the exact conversation URL.

**What happens if a new message arrives while you're reading older ones?** I used the oldest message ID on screen as a bookmark. When you click *Load more*, SQLite returns messages before that ID. React puts them in reading order and adds them above the ones you already have.

![Local API checks. The owner received 200 and a second account received 403 for reads and writes. A 24-message thread loaded in pages of 10, 10 and 4 without duplicates.](images/checks.png)

## What I'd add next

I'd like to ask questions about a PDF and see how much of the context window it takes up before I send it. Here's the interface I have in mind for PDF uploads, token tracking, and switching between local Ollama models and OpenAI. These features are still in the design stage.

<img src="images/composer-concept.png" alt="Proposed composer with a PDF attachment, token budget, and model menu" width="640" />

---

I keep the source and tests private under the [EECS 485 course policy](https://eecs485.org/syllabus.html). I'm happy to walk through the implementation in a private demo.
