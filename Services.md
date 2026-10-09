<p align="center">
  <img src="https://raw.githubusercontent.com/MichalZaniewicz/ha-librus-synergia/main/docs/services-banner.svg" alt="">
</p>

## `librus_synergia.refresh`

Forces an immediate data refresh instead of waiting for the next poll - handy
right before a morning-briefing automation. Optional `device_id` targets one
student; omit it to refresh every configured student. Skips the smart-polling
throttle and the outage backoff, but not quiet hours.

## `librus_synergia.get_message`

Fetches ONE message's full, untruncated content (the Unread messages sensor's
`recent` attribute only ever carries a short preview - Librus itself truncates
that field). **This marks the message as read on Librus's servers, exactly
like opening it in the Librus app or website** - confirmed live: a message's
`readDate` flips from empty to a real timestamp the moment this is called.
Only call it for a message someone has actually chosen to open (e.g. the
[Librus Synergia Cards](https://github.com/MichalZaniewicz/ha-librus-synergia-cards)
Wiadomości card does this when you click a message) - never on a schedule or
from an automation that isn't a direct response to someone opening it.

| Field | Description |
|---|---|
| `device_id` | The Librus Synergia device (student) to fetch from. |
| `message_id` | The message's `id`, from the Unread messages sensor's `recent`/`substitutions_recent`/`alerts_recent`/`justifications_recent`/`outbox_recent`/`archive_recent` attribute. |
| `mailbox` | Which mailbox the message is in - defaults to `inbox`; pass the `mailbox` value from the same attribute entry (e.g. `substitutions`, `alerts`, `justifications`, `outbox`, `archive/inbox`). |

Returns `id`, `mailbox`, `sender`, `topic`, `content` (full text),
`send_date`, `read_date`, `has_attachment`, and `attachments` (a list of
`id`/`filename`).

### Downloading attachments

While logged in to Home Assistant, open:

- `/api/librus_synergia/attachment/<device id>/<message id>/<attachment id>`
  for a message attachment,
- `/api/librus_synergia/homework_attachment/<device id>/<attachment id>` for a
  file attached to a homework assignment (ids from the Homework assignments
  sensor's `recent[].attachments`).

The file goes straight from Librus to the browser, without being saved in
Home Assistant and without opening the message in Librus. The companion
Messages and Homework checklist cards do this when a file name is tapped.

For a sent message (`mailbox: outbox`) it also returns `receivers`: each recipient's `name`, `group` and `read_date` (empty until they read it). Opening a sent message changes nothing in Librus.

## `librus_synergia.get_grades`

Returns every grade for a student in one response, optionally filtered to
one subject via `subject_id` - the single-call equivalent of reading each
subject average sensor's own `grades` attribute separately. Reads straight
from already-fetched data, no extra Librus request, so it's safe to call
from a routine automation (unlike `get_message`).

| Field | Description |
|---|---|
| `device_id` | The Librus Synergia device (student) to fetch grades for. |
| `subject_id` | Optional - limit to one subject, using a subject average sensor's `subject_id` attribute. |

Returns `grades` (a list of `subject`, `subject_id`, `value`, `category`,
`date`, `semester`, `comments`, `teacher`, `improves`, `improved`, newest
first) and `count`, plus `text_grades`, `descriptive_grades` (with the
`skill` each one is for), and `point_grades` with `points_percentage` when
the student has any.
