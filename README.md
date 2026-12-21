# Relay

I built this chat app with my team in Web Systems at Michigan. Our first version rendered pages on the server. When we moved to React, I got to work on both sides of the API, from how Flask checks who owns a chat to how the browser loads older messages.

<p>
  <a href="images/welcome.webp"><img src="images/welcome.webp" alt="Relay home screen" width="49%" /></a>
  <a href="images/signup.png"><img src="images/signup.png" alt="Sign-up form with example details" width="49%" /></a>
</p>

<details>
<summary>Conversation view (mockup)</summary>

![Relay conversation layout with a Markdown response and model picker](relay.png)

</details>

## How it works

![React talks to a Flask REST API. Flask checks ownership, reads and writes SQLite, and calls the local Echo endpoint.](images/architecture.png)

When I open a chat, React loads the latest **10 messages**. When I send a message, Flask includes up to **20 recent messages** in the request for a reply. That way I can scroll back through an old conversation without changing the context sent with my next message.

## Two things I wanted to get right

**Who can open a chat?** Hiding someone else's conversation in the sidebar only solves half the problem. Flask checks the session against the conversation owner on both reads and writes. In a local test, a second account got a 403 on both requests, even with the exact URL.

**What happens if a new message arrives while you're reading older ones?** I used the oldest message ID on screen as a bookmark. When you click *Load more*, SQLite returns messages before that ID. React puts them in reading order and adds them above the ones you already have.

![Local API checks. The owner received 200 and a second account received 403 for reads and writes. A 24-message thread loaded in pages of 10, 10 and 4 without duplicates.](images/checks.png)

---

I keep the source and tests private under the [EECS 485 course policy](https://eecs485.org/syllabus.html). I'm happy to walk through the implementation in a private demo.
