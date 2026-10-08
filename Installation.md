<p align="center">
  <img src="https://raw.githubusercontent.com/MichalZaniewicz/ha-librus-synergia/main/docs/installation-banner.svg" alt="">
</p>

You need Home Assistant **2024.12 or newer** ([Weekly AI summary](Weekly-AI-summary): 2025.8+) and [HACS](https://hacs.xyz/).

## Installing

1. HACS → ⋮ → **Custom repositories** → add this repo as category **Integration** (or open it straight in HACS with [this link](https://my.home-assistant.io/redirect/hacs_repository/?owner=MichalZaniewicz&repository=ha-librus-synergia&category=integration)).
2. Install **Librus Synergia (unofficial)**, restart Home Assistant.
3. Settings → Devices & services → **Add integration** → search "Librus Synergia".
4. Enter your Librus **login** (e.g. `1234567u` - a direct student/account login, not a Librus Portal e-mail) and password.

Each child is a separate login and a separate integration entry: to add another child, add the integration again with that child's login.

## Your password and the session

<p align="center">
  <img src="https://raw.githubusercontent.com/MichalZaniewicz/ha-librus-synergia/main/docs/credentials-banner.svg" alt="">
</p>

Unlike some cloud-polling integrations, **your Librus password is stored** in Home Assistant's config storage, alongside the session. This is a deliberate tradeoff, not an oversight: the integration keeps its session alive through Librus's own session refresh (every couple of hours), but once a session has lapsed - Home Assistant was off for a while, Librus restarted its sessions - the only way back in is a fresh login, and doing that unattended needs the password. Your password never leaves your Home Assistant instance.

A long-lived device-recognition cookie is also persisted and re-sent on every login - this is believed to be why a normal login skips any captcha/2FA challenge, so treat it as load-bearing, not just a convenience.

If you change your Librus password or mistype the login, use the integration's **Reconfigure** option (⋮ menu on the entry, in Settings → Devices & services) rather than deleting and re-adding it - that keeps your entity ids, dashboards and automations intact. Reconfigure refuses to repoint an entry at a genuinely different Librus account; add a new integration entry instead if you want to add another student.

## After installing

- [Configuration](Configuration): the integration's options (poll interval, what to fetch, quiet hours, forecast thresholds).
- [Weekly AI summary](Weekly-AI-summary) and [Ask Assist](Ask-Assist), if you use an AI provider in Home Assistant.
- [Blueprints](Blueprints): ready-made notifications and automations.
- [Librus Synergia Cards](https://github.com/MichalZaniewicz/ha-librus-synergia-cards) for a dashboard.
