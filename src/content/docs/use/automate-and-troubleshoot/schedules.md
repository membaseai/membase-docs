---
title: "Schedules"
description: "Every schedule in one place: a memory's learning schedule, a memory flow's, pause and resume, UTC times."
---

Every schedule in one place: a memory's learning schedule, a memory flow's, pause and resume, UTC times.

Every schedule in one place, on Studio's **Schedules** tab.

![Schedules](/images/shots/schedules-page.png)

The tab has **Calendar** and **List** views and a **New schedule** button. The **List** view shows
each scheduled memory flow with its schedule and next run. A memory's learning schedule, set in
its Settings or by a Schedule block in Studio, appears here. Each row offers
**Pause** / **Resume**, **Edit schedule** (the pencil beside the schedule) and **Run now**.
**Edit schedule** takes effect at once. A memory whose flow feeds several memories learns on that
flow's schedule: its row offers **Open flow** instead, and you change the schedule there. Pausing is how a memory's or memory flow's schedule stops: it has no delete
verb, so the row says *Paused* rather than pretending it is gone. A schedule the assistant
created for itself is listed under *Assistant-created schedules* and has **Delete** instead
(“Delete this assistant schedule? This cannot be undone.”).

Schedules are picked, not typed: **Every hour**, **Every day**, **Every week**, **Every month**,
or **Custom cron**. Times are UTC; the picker also shows your local time.

## If something looks wrong

Look up the word on screen.

| It says | What it means | Do |
|---|---|---|
| *No scheduled memory flows yet.* | nothing is scheduled | **New schedule**, or add a Schedule block to a memory's canvas in Studio and save |
| *Paused* | the schedule exists and does not fire | **Resume** |
| the time looks wrong | schedules run in UTC | check the local time the picker shows, or **Edit schedule** |
| a scheduled result never reached Telegram | only the assistant's own scheduled runs go to Telegram, and only to a chat connected to it; a memory's schedule never does | Home › **Connect Telegram** |
