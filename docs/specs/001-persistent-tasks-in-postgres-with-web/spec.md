---
spec_id: 001-persistent-tasks-in-postgres-with-web
title: Persistent tasks in Postgres with web task board
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with web task board

## Problem

The Task API keeps tasks in the memory of one process: every restart, redeploy or crash of the API empties the list, and a second replica would hold a different list. The web site of the system has no features yet, so the only way to create or read a task is to call the API by hand. People who want to use the task board therefore cannot rely on it to remember anything, and cannot use it from a browser. Now that the API's create-and-list contract exists, tasks need durable storage and a page people can use.

## Stories

As a task board user, I want the tasks I create to still be there after the system restarts or is redeployed, so that I can rely on the board to remember what I have to do.
**Repos:** taskboard42-api, taskboard42-gitops

As a task board user, I want to open the task board in my browser and see all tasks with their title and due date, so that I can see what is outstanding without calling an API.
**Repos:** taskboard42-web, taskboard42-api, taskboard42-gitops

As a task board user, I want to create a task with a title and an optional due date from a form on the same page, so that I can record work without any tool besides the browser.
**Repos:** taskboard42-web, taskboard42-api

## Acceptance criteria

- **AC-001.1** Given tasks "A" and "B" were created through `POST /tasks`, when the API is restarted or redeployed (all of its instances replaced), then `GET /tasks` still returns both tasks with the same `id`, `title` and `due_date` they were created with, in creation order.
- **AC-001.2** Given the API runs with two instances, when a task is created through one instance, then a `GET /tasks` answered by either instance contains that task.
- **AC-001.3** Given tasks were created through the API, when a person opens the task board home page of the web site, then the page lists every task, in creation order, each showing its title and its due date as `YYYY-MM-DD` (or no date when `due_date` is null); given no task exists, the page shows the text "No tasks yet".
- **AC-001.4** Given the task board home page is open, when a person enters the title "Buy milk" and the due date 2027-01-15 in the create form and submits it, then "Buy milk" with 2027-01-15 appears in the list on the page without a manual reload, the form is cleared, and a following `GET /tasks` on the API contains that task; submitting with the due date left empty creates the task without a due date.
- **AC-001.5** Given the task board home page is open, when a person submits the create form with a title that is empty, only whitespace, or longer than 200 characters, then the page shows a message next to the title field saying what is wrong, the entered values stay in the form, and no task is created (the list on the page and `GET /tasks` are unchanged).
- **AC-001.6** Given the database is unreachable, when a client sends `POST /tasks` or `GET /tasks`, then the API answers 503 with a JSON body holding `"detail": "storage unavailable"` and its readiness endpoint reports not ready; when the database is reachable again, both endpoints work again without restarting the API, and no task stored before the outage is lost.
- **AC-001.7** Given the API cannot serve tasks (database or API unreachable), when a person opens the task board home page or submits the create form, then the page still loads and shows the message "Tasks are unavailable right now. Please try again later." instead of the list or next to the form, keeping the entered values, and never a blank page or a raw error.
- **AC-001.8** Given the API's existing task contract, when clients call `POST /tasks` and `GET /tasks`, then requests, response fields (`id`, `title`, `due_date`), status codes (201, 200, 422 naming the field) and the absence of any authentication stay as they are today. (guard)

## Non-goals

- Editing, completing or deleting tasks, in the API or in the web UI.
- Authentication and authorization: the web page and the API's task endpoints stay open without login, so anyone who reaches the web site can read and create tasks (decided 2026-12-13; a login can be a later spec).
- Users, ownership or per-user task lists.
- Filtering, sorting options, search or pagination.
- Fields beyond title and due date.
- Database backups, restore and point-in-time recovery (a follow-up once the board holds data people care about).
- Carrying over tasks held in the API's memory at the moment of the switch.
- Promoting the system beyond dev; this spec does not change which environments the components run in.

## Assumptions

- **A1** Tasks are kept in one Postgres database declared as a resource of the system and used only by the API; the web site never talks to the database, only to the API (other option: the web site reads the database directly; affects AC-001.1–AC-001.7).
- **A2** Tasks held in memory when the new version is deployed are dropped, not migrated: they are lost on every restart already and are not durable data today (other option: a one-off copy; affects AC-001.1).
- **A3** The web UI is one page, the site's home page, showing the list and the create form together (other option: separate list and create pages; affects AC-001.3, AC-001.4, AC-001.5, AC-001.7).
- **A4** The list on the page shows tasks in creation order, oldest first, the same order as `GET /tasks` (other option: newest first; affects AC-001.3, AC-001.4).
- **A5** The web form applies the same title rule as the API (1 to 200 characters after trimming) and offers a date picker producing `YYYY-MM-DD`, so an invalid due date cannot be entered; a 422 from the API is still shown next to the field it names (other option: rely on the API's 422 only; affects AC-001.5).
- **A6** A database outage answers 503 with `"detail": "storage unavailable"` and makes the API report not ready (other option: 500, or staying ready; affects AC-001.6).
- **A7** User-facing texts are in English: "No tasks yet" and "Tasks are unavailable right now. Please try again later." (other option: other wording or language; affects AC-001.3, AC-001.7).
- **A8** The page reads the current tasks when it is opened; it does not update by itself when someone else creates a task (other option: polling or live updates; affects AC-001.3).

## Notes for the architect

- AC-001.1 contradicts AC-001.7 of the API's component spec `001-create-and-list-in-memory-tasks` (tasks lost on restart, status done). The API's component spec derived from this plan must supersede it with `(replaces AC-001.7)`; this system spec does not edit the component repo.
- The API's component spec 001 recommends a single replica while storage is in memory; with AC-001.2 that restriction goes away.

## Open questions

- ~~The task board stays open without login, as the API is today, but tasks now persist and can be read and created by anyone who reaches the web site's address in every environment where it is exposed. Is that acceptable? (suggested: yes, no authentication in this spec; affects AC-001.3, AC-001.4, AC-001.8)~~ Answered 2026-12-13: yes, no authentication in this spec; a login can be a later spec. Folded into the authentication non-goal and AC-001.8.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-13 created
- 2026-12-13 priority P1 proposed: P1: normal bug or feature
- 2026-12-13 open question on authentication answered (no login in this spec): added the authentication non-goal
- 2026-12-13 approved
- 2026-12-13 building
- 2026-12-13 done
