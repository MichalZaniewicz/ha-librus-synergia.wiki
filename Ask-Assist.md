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

The agent gets nine read-only tools, and a tenth that you turn on:

- **Timetable** for any day, with the activities outside the timetable (since 0.12.62): Librus's own extra activities and the events of the calendars picked under *Other calendars with activities* in [Configure](Configuration) - *"What does she have after school on Monday?"*. Those calendars are read when you ask.
- **Grades** and averages, the report-card forecast (with how each teacher's proposed grade compares to it), text, descriptive and point grades.
- **What's coming up:** tests (each with the topics to revise since the previous test, the missed lessons marked), homework (with the names of attached files), school trips, days off, and how the timetable differs from the usual plan.
- **Lesson topics:** what was taught, and which lessons the student missed.
- **Counting lessons** (0.12.50+): *"How many maths lessons until the 4th of December?"* - the lessons of a subject between two dates, from the real timetable up to 3 weeks ahead (12 before 0.12.52) and the standard weekly plan after that, days off and cancelled lessons left out. Ask about a test and the agent looks up its date first.
- **Attendance**, with the justifications you sent and the school's decision, and what to catch up on after the latest absence (missed lessons with their topics, homework given meanwhile), and how many more lessons can be missed in each subject this semester before more than half are missed ("How many more maths lessons can she miss?").
- **Behaviour.**
- **School and class info**, incl. the lucky number, the school's documents, the books lent by the school library and how many lessons were cancelled or covered by a substitute this school year.
- **Recent messages and announcements**, and the messages you sent.
- **A whole message** (`librus_get_full_message`, since 0.12.48) - only with *Let Assist open whole messages* on under [Configure](Configuration). The messages list shows only the start of each text; this opens one message, for questions like *"What does she need for tomorrow's assembly?"*. **Opening a message marks it read in Librus**, exactly as opening it in the Librus app does, so the option is off by default. The tool only opens messages from the student's own lists, never one picked by guess.

Questions like *"What should Ola revise for Friday's maths test?"* or *"What did she miss while she was ill?"* work too. They answer from data the integration
already holds, so a question adds no Librus request (a timetable date
outside the current and next week fetches that one week, and a whole
message is fetched when the agent opens one). Nothing is sent to Librus;
the only change is a message opened with the tool above showing as read. With more than one child, name the child in the
question; otherwise the agent gets every child.

What you ask, and the tool results it needs, go to the AI provider behind
that agent. Use a local model (Ollama) if nothing should leave your network.
