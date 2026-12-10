<a name="header"><img src="../../assets/headers/n8n-progress.svg" alt="" width="100%"></a>

# Progress Log

A running log of learning n8n by building a pace tracker. Newest entries at the top.

---

## 2026-12-09 (Wed) · Step 2 begins: the data model

- **Learned how n8n thinks.** A workflow is a chain of nodes. A trigger starts it (a form, a schedule, a webhook), every node after that does one step. Nothing in it is AI unless I add an AI node on purpose.
- **Decided what one row is.** Not one row per chapter but one per smallest unit I can finish in a day: one room of my memory palace, one recorded lecture. A chapter is only a group, so the tracker can count "7 rooms, 3 done today, 4 to go".
- **Picked the columns:** key, subject, chapter, unit type, number, title, size (stations of a room or minutes of a video), deadline, done, done on. Size matters because a room with ten stations is more work than one with three.
- **Built the start file** with 98 rows: 72 rooms from three lectures and 26 recorded statistics lectures. The first chapter is already marked done, with the dates taken from the diary inside my palace app, so nothing was typed from memory.
- **Activated the free license key** that came by mail after registering. It unlocks a few extra features of the Community Edition and stays tied to this instance; the menu entry hides in newer versions, the page is `/settings/usage`.
- **Hit the first import error:** `id` is a reserved column, n8n numbers every row itself. Renamed mine to `kennung` (German for key); it still matches the room ids in the palace diary.
- **Learned that a data table grows.** New columns and new rows can be added at any time, so the next subject is an import, not a rebuild.

- **Imported the file into a data table** called `aufgaben` and set the column types: numbers, dates, a yes/no column for done. Dates come back in UTC, so a deadline on the 13th shows as 23:00 on the 12th; that is the same moment in Berlin.
- **Built the first two pages of the tick-off form.** Page one asks for the subject. A data table node then fetches the units of that subject that are still open; it needs *all conditions* to match, not *any*, and a yes/no column takes *is false* instead of *equals*. Page two is built from those rows with an expression, so it always lists exactly what is left, 26 rooms for the first test.
- **Learned "execute once".** A node runs once per incoming row by default; with 26 rows the form page would have been built 26 times.

- **Closed the loop.** A *Split Out* node turns the list of ticked boxes into one item each, an *Update row(s)* node finds the row by its key (cut out of the label with `.split(" · ")[0]`) and sets done plus today's date, and a closing page says how many units were ticked. First test: one room ticked, one row changed. Lesson from a slip on the way: the key belongs in the *conditions*, not in *values to update*, and empty fields there can wipe a column.

- **Published the workflow as `v1 Abhaken`** and added a fifth subject. Its rooms do not exist yet, so it went in as one row per chapter with the number of flashcards as size; a second CSV import appended the 7 rows to the existing table, 105 units in total. When its rooms are built, the chapter rows get swapped for room rows.

- **Built the receiving end of the diary bridge,** a second workflow called `Tagebuch-Sync`: a webhook takes a list of finished rooms, *Split Out* turns it into one item per room, and *Update row(s)* ticks a row only if it is still open. Sending the same list twice changes nothing, so the sender needs no memory of what it sent before. First test with the five rooms that were already done: nothing changed, as intended.
- **Debugged a silent zero.** Split Out ran green but passed on nothing. The field name had a full stop at the end, copied along from the instructions. A wrong field name gives no error, just zero items, so the item counts on the canvas are the first thing to check.

- **Planned a start-up task, found it could not work.** The diary lives in a Claude artifact, and only the Claude app session can read it; Claude Code run headless from a scheduled task does not get that tool. Tested before building anything, so nothing had to be torn down.
- **Built the sender the other way round:** a session-start hook checks once a day whether the diary was synced. If not, Claude reads the diary in that session and hands it to a small Python script, which keeps only first completions, sends them to the published webhook and stamps the date only on success. First real run: 5 rooms sent, HTTP 200, nothing changed in the table, stamp set. Before publishing the same run gave a 404, and the stamp stayed empty, as it should.
- **Tested it in a fresh session.** Removed the stamp, opened a new Claude session, typed one word. The session read the diary on its own, sent 5 rooms, got HTTP 200 and set the stamp. Checked by the stamp and the script's output, not by what the session said about itself.
- **Learned test URL versus production URL.** `/webhook-test/` only listens while the editor waits; `/webhook/` works after publishing.

## 2026-12-10 (Thu) · Step 3: pace and deadlines

- **Measured the pace instead of asking for it.** A new workflow `Tempo` reads all 105 rows and counts what was finished in the last seven days. Asking "how fast are you?" gets a hopeful number; the table already knows.
- **Three nodes:** manual trigger, `Get row(s)` with Return All, and one Code node. The Code node groups by subject and deadline and returns one item per group: open units, days left, units needed per day, actual units per day, a finish date at that pace, a traffic light and the next open unit.
- **Dates again.** The table stores dates in UTC, so a deadline of 13 December can come back as 12 December 23:00. The code turns every date into a Berlin calendar day before comparing.
- **First run:** 6 groups. The subject with the nearest deadline shows "too slow": 21 open rooms, 3 days left, 7 needed per day, 0 first passes in the last week. Reviews are not counted, only first passes. Exactly the warning this step was built for.
- **Checked the result outside the editor:** read the run from n8n's own execution log instead of relying on a screenshot.

- **Added the day plan.** A second Code node turns the pace into a plan: a daily budget of five units, subjects with the nearest deadline first, never more per subject than I realistically manage, and a reserve for tomorrow in case a day goes well. If a deadline cannot be met at a realistic pace, the plan says so and gives the date it would be met instead.
- **One workflow, two triggers.** The manual trigger stays for testing; a GET webhook answers with the plan as JSON. With two triggers the editor waits for the test URL, so I called it from the terminal.

## 2026-12-10 (Thu) · Step 4: the plan lands in my planner

- **Changed the plan for step 4.** Instead of a morning mail, the plan goes straight into the planner app I already use on PC and phone. Nothing new to check.
- **The planner has no API, but its desktop app keeps a local synced database.** Writing to it the way the app itself does (soft delete, its own upload queue) worked: the server accepted every change. Tested on a copy first, backed up before touching the real one.
- **The morning run:** ticks from the planner go to n8n, n8n computes the plan, the script adds missing tasks, moves shifted ones and removes outdated ones. My own tasks are never touched. A second run changes nothing.
- **Bug on the first real run:** the script stumbled over a German umlaut in a Windows message. Nothing had been written yet; fixed the encoding and ran it again.
- **Dropped the messenger bot.** The planner app on the phone covers both directions: the plan is there in the morning, ticks flow back the next day.
- **No server for now.** Everything in the morning run starts on my PC, so AWS would add cost and nothing else. It stays on the road for the first workflow that has to run while the PC is off.

**Next up:** subjects without a deadline never make it into the plan yet; they get a fixed daily slot.

## 2026-12-08 (Tue) · Start

- **Why now.** Reporting by hand what I finished and what I did not got old. I want a tool that tracks it and adjusts deadlines to a pace I set myself, and n8n was next in the queue anyway.
- **Chose self-hosting.** The Community Edition is free; n8n Cloud has no free plan. It runs locally first and moves to AWS EC2 later, paid from the credits on my AWS account.
- **Learned how n8n ships.** There is no Windows installer. n8n comes as a Docker image, Docker runs it in the background, and the editor is a web page in the browser.
- **Created the Docker volume `n8n_data`.** Docker answered with the volume's name, which means it worked. The volume keeps workflows alive when the container is removed.
- **Learned the three parts of Docker by mapping them to AWS:** an image is like an AMI, a container like an EC2 instance, a volume like an EBS volume. `--rm` deletes the container, never the image and never the volume.
- **Wrote a `docker run` command myself,** for Adminer on a different port. It took four attempts: the image has to come last, `--rm` needs two dashes, and the port mapping reads my PC on the left, the container on the right.
- **Started n8n for real,** in the background with `-d`, coming back on its own with `--restart unless-stopped`, on Berlin time, and bound to `127.0.0.1` so nobody else on a shared network can reach it. The health check answered `ok`.
- **Created the owner account** in the editor at `localhost:5678`. It is local to this instance; the one on AWS will get its own.
- **Wrote down what I learned** about Docker in [`setup.md`](./setup.md), in my own words.

**Next up:** step 2, the first workflow.
