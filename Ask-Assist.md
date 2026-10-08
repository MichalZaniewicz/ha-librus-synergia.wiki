<p align="center">
  <img src="https://raw.githubusercontent.com/MichalZaniewicz/ha-librus-synergia/main/docs/assist-banner.svg" alt="">
</p>

Turn Librus on as a tool set for your Assist conversation agent (Gemini,
OpenAI, Claude, Ollama...) and ask about school in plain words (in any language your agent speaks), by voice or
in the Assist chat:

- "What does Ola have tomorrow, and when does school start?"
- "What grades did she get this week?"
- "When is the next maths test?"
- "How many absences still need an excuse?"

**Setup:** Settings → Devices & services → your AI integration (e.g. Google
Generative AI) → the conversation agent's **Configure** → under *Control
Home Assistant* tick **Librus Synergia** (you can keep *Assist* ticked too).
Then pick that agent in Settings → Voice assistants.

The agent gets seven read-only tools: timetable for any day, grades and
averages, what's coming up (tests, homework, days off, timetable changes),
attendance, behaviour, school and class info (incl. the lucky number), and
recent messages and announcements. They answer from data the integration
already holds, so a question adds no Librus request (a timetable date
outside the current and next week fetches that one week). Nothing is
changed or sent to Librus. With more than one child, name the child in the
question; otherwise the agent gets every child.

What you ask, and the tool results it needs, go to the AI provider behind
that agent. Use a local model (Ollama) if nothing should leave your network.
