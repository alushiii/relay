# Relay

Relay is a chat app I built with my team for Web Systems at the University of Michigan. We started with server-rendered pages and then rebuilt the interface in React with a Flask REST API and SQLite.

![Relay conversation view with a sidebar, a thread about MapReduce, and a model picker](relay.png)

I restyled the app after the course and added the reply above to show how a longer message would look. The local version uses an echo service to test the chat flow.

## What I learned

One thing I didn't think much about until I built this was what happens when you reopen a long chat. You want to see the latest messages first, but you still want to read them from top to bottom.

I fetched the 10 newest messages, reversed them for display, and used the oldest message ID on screen to load the next batch. That way, a new message doesn't shift the page boundaries while you're looking through older ones.

Another thing I had to account for was who could open a conversation. Hiding someone else's chats from the sidebar only solves that in the UI. The Flask API also checks the session against the owner of the conversation before returning messages.

## Source code

I keep the code private under the [EECS 485 course policy](https://eecs485.org/syllabus.html). I'm happy to walk through the implementation in a private demo.
