Ready-to-copy dashboards built from the [companion cards](https://github.com/MichalZaniewicz/ha-librus-synergia-cards), from a minimal one for the phone to a full one for a wall tablet. Take one as it is or as a starting point.

> [!TIP]
> Don't want to copy anything? The cards come with a **ready-made dashboard** that builds itself: **Settings → Dashboards → Add dashboard → Szkoła (Librus)**. It has a family view and a view per child ([more](https://github.com/MichalZaniewicz/ha-librus-synergia-cards#ready-made-dashboard)).

## How to use one

1. Install the [companion cards](https://github.com/MichalZaniewicz/ha-librus-synergia-cards) (HACS) - the integration alone has no cards.
2. **Settings → Dashboards → Add dashboard → New dashboard from scratch**, give it a name and open it.
3. Top right **⋮ → Edit dashboard**, then **⋮ → Raw configuration editor**.
4. Replace everything there with the YAML of the layout you picked and **Save**.

With **one child** the cards find the student on their own, so the YAML has no `device_id`. With **several children** each card needs one: the [Several children](#several-children) layout shows how - `device_id` takes the child's first name as in Home Assistant (`Ola`), case and Polish letters don't matter. The headings are in English; change them to anything you like.

Every card has its own options (title, how many rows, colours, ...) in its editor: click a card in edit mode. Cards you don't need can simply be deleted.

All four follow the same order, most important first: what's on **today**, what needs **doing** (tests, absences to excuse, messages), the **week** at a glance (the weekly AI summary), **what's new**, and only then what changes slowly or is there to look things up - grades, attendance, the timetable, the school. Every card is full width: next to another one it would cut its text.

## Minimal: a phone

One column for a quick look on the phone, most important first: how the school day is going and today's lessons, the next test and unread messages, the gist of the weekly AI summary, then everything new in the gradebook and the lucky number.

![Minimal: a phone](https://raw.githubusercontent.com/MichalZaniewicz/ha-librus-synergia-cards/main/docs/screenshots/examples/minimal.png)

Cards: School day, Today's lessons, Next exam, Messages tile, Weekly AI summary (short), What's new, Lucky number.

<details><summary><b>YAML to copy</b></summary>

```yaml
title: School
views:
- title: Today
  path: today
  icon: mdi:school-outline
  type: sections
  max_columns: 1
  sections:
  - type: grid
    cards:
    - type: custom:librus-school-day-card
      grid_options:
        columns: 12
    - type: custom:librus-today-lessons-card
      grid_options:
        columns: 12
    - type: custom:librus-exam-countdown-card
      max_items: 2
      grid_options:
        columns: 12
    - type: custom:librus-messages-tile-card
      grid_options:
        columns: 12
    - type: custom:librus-ai-summary-card
      summary_only: true
      grid_options:
        columns: 12
    - type: custom:librus-recent-activity-card
      max_items: 8
      grid_options:
        columns: 12
    - type: custom:librus-lucky-number-card
      grid_options:
        columns: 12
```

</details>

## Parent: every day

Three columns for the daily check. The top row is what matters now: **Today** (school day, today's lessons, tomorrow), **To do** (tests, absences to excuse, messages) and **This week** (the weekly AI summary). Below: what's new, the grades with the report-card forecast, and the week's timetable.

![Parent: every day](https://raw.githubusercontent.com/MichalZaniewicz/ha-librus-synergia-cards/main/docs/screenshots/examples/parent.png)

Cards: School day, Today's lessons, Tomorrow, Next exam, Justifications, Messages, Weekly AI summary, What's new, Grade average, Report card forecast, Grade log, Week timetable, Announcements tile, Lucky number.

<details><summary><b>YAML to copy</b></summary>

```yaml
title: School
views:
- title: School
  path: school
  icon: mdi:school-outline
  type: sections
  max_columns: 3
  sections:
  - type: grid
    cards:
    - type: heading
      heading: Today
      icon: mdi:calendar-today
    - type: custom:librus-school-day-card
      grid_options:
        columns: 12
    - type: custom:librus-today-lessons-card
      grid_options:
        columns: 12
    - type: custom:librus-tomorrow-card
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: To do
      icon: mdi:bell-alert-outline
    - type: custom:librus-exam-countdown-card
      max_items: 3
      grid_options:
        columns: 12
    - type: custom:librus-justifications-card
      grid_options:
        columns: 12
    - type: custom:librus-messages-card
      max_items: 5
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: This week
      icon: mdi:robot-outline
    - type: custom:librus-ai-summary-card
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: What's new
      icon: mdi:bell-outline
    - type: custom:librus-recent-activity-card
      max_items: 10
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: Grades
      icon: mdi:star-outline
    - type: custom:librus-grades-card
      grid_options:
        columns: 12
    - type: custom:librus-report-card-card
      grid_options:
        columns: 12
    - type: custom:librus-grade-log-card
      max_items: 8
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: School
      icon: mdi:school-outline
    - type: custom:librus-week-timetable-card
      grid_options:
        columns: 12
    - type: custom:librus-announcements-tile-card
      grid_options:
        columns: 12
    - type: custom:librus-lucky-number-card
      grid_options:
        columns: 12
```

</details>

## Full: a wall tablet

Everything at once in eight sections, for a tablet on the wall or a desktop: today, to do, this week and what's new across the top, then grades, attendance, the timetable and the school. A good starting point to take things away from.

![Full: a wall tablet](https://raw.githubusercontent.com/MichalZaniewicz/ha-librus-synergia-cards/main/docs/screenshots/examples/full.png)

Cards: School day, Today's schedule, Tomorrow, Next lesson, Next exam, Test revision, Homework checklist, Justifications, Messages, Weekly AI summary, Week in review, What's new, Grade average, Report card forecast, Grade profile, Grade log, Attendance, Attendance by subject, Attendance heatmap, Week timetable (timeline), Timetable changes, Month calendar, Agenda, Announcements, Free days tile, Lucky number.

<details><summary><b>YAML to copy</b></summary>

```yaml
title: School
views:
- title: School
  path: school
  icon: mdi:school-outline
  type: sections
  max_columns: 4
  sections:
  - type: grid
    cards:
    - type: heading
      heading: Today
      icon: mdi:calendar-today
    - type: custom:librus-school-day-card
      grid_options:
        columns: 12
    - type: custom:librus-bell-schedule-card
      grid_options:
        columns: 12
    - type: custom:librus-tomorrow-card
      grid_options:
        columns: 12
    - type: custom:librus-next-lesson-tile-card
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: To do
      icon: mdi:bell-alert-outline
    - type: custom:librus-exam-countdown-card
      max_items: 3
      grid_options:
        columns: 12
    - type: custom:librus-exam-prep-card
      grid_options:
        columns: 12
    - type: custom:librus-homework-checklist-card
      grid_options:
        columns: 12
    - type: custom:librus-justifications-card
      grid_options:
        columns: 12
    - type: custom:librus-messages-card
      max_items: 5
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: This week
      icon: mdi:robot-outline
    - type: custom:librus-ai-summary-card
      grid_options:
        columns: 12
    - type: custom:librus-week-summary-card
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: What's new
      icon: mdi:bell-outline
    - type: custom:librus-recent-activity-card
      max_items: 10
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: Grades
      icon: mdi:star-outline
    - type: custom:librus-grades-card
      grid_options:
        columns: 12
    - type: custom:librus-report-card-card
      grid_options:
        columns: 12
    - type: custom:librus-grades-radar-card
      grid_options:
        columns: 12
    - type: custom:librus-grade-log-card
      max_items: 10
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: Attendance
      icon: mdi:account-check-outline
    - type: custom:librus-attendance-card
      grid_options:
        columns: 12
    - type: custom:librus-subject-attendance-card
      grid_options:
        columns: 12
    - type: custom:librus-attendance-heatmap-card
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: Timetable
      icon: mdi:timetable
    - type: custom:librus-week-timetable-card
      layout: timeline
      grid_options:
        columns: 12
    - type: custom:librus-substitutions-card
      grid_options:
        columns: 12
    - type: custom:librus-month-calendar-card
      grid_options:
        columns: 12
    - type: custom:librus-agenda-card
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: School
      icon: mdi:school-outline
    - type: custom:librus-announcements-card
      grid_options:
        columns: 12
    - type: custom:librus-free-days-tile-card
      grid_options:
        columns: 12
    - type: custom:librus-lucky-number-card
      grid_options:
        columns: 12
```

</details>

## Several children

A family view with every child at once - what needs attention, the first lessons tomorrow and who is at school when - and a view per child in the same order as above. The screenshot shows the family view.

![Several children](https://raw.githubusercontent.com/MichalZaniewicz/ha-librus-synergia-cards/main/docs/screenshots/examples/family.png)

Cards: Family, First lesson, School hours, and per child: School day, Today's lessons, Tomorrow, Next exam, Justifications, Messages tile, Weekly AI summary (short), What's new, Grade average, Lucky number.

<details><summary><b>YAML to copy</b></summary>

```yaml
title: School
views:
- title: Family
  path: family
  icon: mdi:account-group-outline
  type: sections
  max_columns: 2
  sections:
  - type: grid
    cards:
    - type: heading
      heading: All children
      icon: mdi:account-group-outline
    - type: custom:librus-family-card
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: Mornings and pick-ups
      icon: mdi:alarm
    - type: custom:librus-first-lesson-card
      grid_options:
        columns: 12
    - type: custom:librus-siblings-card
      grid_options:
        columns: 12
- title: Ola
  path: ola
  icon: mdi:school-outline
  type: sections
  max_columns: 2
  sections:
  - type: grid
    cards:
    - type: heading
      heading: Today
      icon: mdi:calendar-today
    - type: custom:librus-school-day-card
      device_id: Ola
      grid_options:
        columns: 12
    - type: custom:librus-today-lessons-card
      device_id: Ola
      grid_options:
        columns: 12
    - type: custom:librus-tomorrow-card
      device_id: Ola
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: To do
      icon: mdi:bell-alert-outline
    - type: custom:librus-exam-countdown-card
      device_id: Ola
      max_items: 2
      grid_options:
        columns: 12
    - type: custom:librus-justifications-card
      device_id: Ola
      grid_options:
        columns: 12
    - type: custom:librus-messages-tile-card
      device_id: Ola
      grid_options:
        columns: 12
    - type: custom:librus-ai-summary-card
      device_id: Ola
      summary_only: true
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: What's new
      icon: mdi:bell-outline
    - type: custom:librus-recent-activity-card
      device_id: Ola
      max_items: 8
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: Grades
      icon: mdi:star-outline
    - type: custom:librus-grades-card
      device_id: Ola
      grid_options:
        columns: 12
    - type: custom:librus-lucky-number-card
      device_id: Ola
      grid_options:
        columns: 12
- title: Kuba
  path: kuba
  icon: mdi:school-outline
  type: sections
  max_columns: 2
  sections:
  - type: grid
    cards:
    - type: heading
      heading: Today
      icon: mdi:calendar-today
    - type: custom:librus-school-day-card
      device_id: Kuba
      grid_options:
        columns: 12
    - type: custom:librus-today-lessons-card
      device_id: Kuba
      grid_options:
        columns: 12
    - type: custom:librus-tomorrow-card
      device_id: Kuba
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: To do
      icon: mdi:bell-alert-outline
    - type: custom:librus-exam-countdown-card
      device_id: Kuba
      max_items: 2
      grid_options:
        columns: 12
    - type: custom:librus-justifications-card
      device_id: Kuba
      grid_options:
        columns: 12
    - type: custom:librus-messages-tile-card
      device_id: Kuba
      grid_options:
        columns: 12
    - type: custom:librus-ai-summary-card
      device_id: Kuba
      summary_only: true
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: What's new
      icon: mdi:bell-outline
    - type: custom:librus-recent-activity-card
      device_id: Kuba
      max_items: 8
      grid_options:
        columns: 12
  - type: grid
    cards:
    - type: heading
      heading: Grades
      icon: mdi:star-outline
    - type: custom:librus-grades-card
      device_id: Kuba
      grid_options:
        columns: 12
    - type: custom:librus-lucky-number-card
      device_id: Kuba
      grid_options:
        columns: 12
```

</details>

The screenshots use made-up data. See the [card list](https://github.com/MichalZaniewicz/ha-librus-synergia-cards#cards) for all the cards and what each one shows.
