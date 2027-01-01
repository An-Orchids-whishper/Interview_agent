# Interview agent

A mock interview that runs in the browser: the agent asks a question, you answer
out loud, it follows up on what you said, and at the end it writes down how each
answer went.

Built in August 2025, before I had been through a job interview process from the
inside. It is the first thing I built where a socket, a session and a model call
all had to hold together at once, and the first time I saw how quickly an LLM app
falls over when the model answers slower than the person talking.

## How it works

- `client/` — Next.js app. Records the answer in the browser, streams it to the
  server over a socket, shows the transcript and the follow-up question.
- `server/` — Express + Socket.io. One session per socket, held in memory.
- `server/graph/` — the interview as a LangGraph graph: greet, ask, evaluate the
  answer, decide whether to follow up or move on, close out.

The graph is the part worth reading. Each node has one job and returns the state
it changed, so the flow can be changed without touching the transport.

## Run it

```bash
npm run install:all          # root, client and server
cp server/.env.example server/.env     # add GEMINI_API_KEY (or OPENAI_API_KEY)
cp client/.env.example client/.env.local
npm run dev                  # server on :5000, client on :3000
```

## Known gaps

- Sessions live in memory, so a restart drops every interview in progress.
- One model provider at a time, chosen by whichever key is set.
- No score is stored anywhere; the summary is the only output.
- Written before I knew about tests, so there are none. The parts I would test
  first are the graph's branching and the answer-scoring prompt.
