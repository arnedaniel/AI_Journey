<a name="header"><img src="../../assets/headers/n8n.svg" alt="" width="100%"></a>

# n8n: a pace tracker

Workflow automation, learned by building something I use every day: part of my [AI Journey](../../README.md).

<!-- STATUS:START -->
🔵 &nbsp;Step 2 of 5: tick off items &nbsp;&nbsp;&nbsp; 🟢 &nbsp;n8n running locally &nbsp;&nbsp;&nbsp; ⚪ &nbsp;Next: the first workflow
<!-- STATUS:END -->

---

### <a name="leaf-1"><img src="../../assets/leaves/leaf-1.svg" width="16" alt=""></a> &nbsp;The goal

Learn n8n hands on, from a blank machine to a self-hosted instance on AWS, and build a tool that tracks what I get done and plans deadlines around the pace I can actually keep.

**Why a pace tracker.** Most plans set a fixed date and leave you behind the moment life gets in the way. This one works the other way round. Every goal is split into small items I tick off. I set the pace I consider realistic, and the tracker recalculates every deadline from what is left and that pace. Doing more than planned moves dates forward; it never raises the pace on its own.<br>
**Not only for university.** Anything with steps fits: a lecture chapter, a side project, training, job applications.<br>
**Built by hand.** I type every command and click every node myself, with AI as the guide. The point is the practice, not a finished tool by Friday.

### <a name="leaf-2"><img src="../../assets/leaves/leaf-2.svg" width="16" alt=""></a> &nbsp;Where this stands

<!-- STATE:START -->
**Step 2 of 5**: tick off items<br>
**Steps 1 to 4 done 2026-12-10**: every morning the tracker computes a realistic day plan and it lands in my planner app<br>
**Next up**: subjects without a deadline get a fixed daily slot
<!-- STATE:END -->

### <a name="leaf-3"><img src="../../assets/leaves/leaf-3.svg" width="16" alt=""></a> &nbsp;The road

| | Step | What it is | Status |
|:---:|:---|:---|:---:|
| 1 | Local setup | n8n in Docker on my PC, editor in the browser | ✅ |
| 2 | Tick off items | a form, a webhook, and units ticked off from the study tower's diary | ✅ |
| 3 | Pace and deadlines | remaining items divided by my pace gives the new date | ✅ |
| 4 | Day plan | today's units plus a reserve for tomorrow, written into the planner app I already use | ✅ |
| 5 | Server | AWS only when a workflow has to run while my PC is off | ⏸ |

**Local first, on purpose.** The editor is the new part; a server is a second new part. One at a time. A workflow is a JSON file, so everything built locally moves to the server unchanged.<br>
**No new app.** The plan lands in the planner app I already use on PC and phone; ticking off there flows back the next morning.<br>
**No server for now.** The whole morning run starts on my PC anyway, so a server would add cost and nothing else. It comes back with the first workflow that has to run while the PC is off, such as a mail summary twice a day.

### <a name="leaf-4"><img src="../../assets/leaves/leaf-end.svg" width="16" alt=""></a> &nbsp;The files here

[`setup.md`](./setup.md): how to run n8n locally, every command explained, and Docker in my own words<br>
[`progress.md`](./progress.md): dated entries, what I did and what broke<br>
[`study-plan.md`](./study-plan.md): the five steps and what each one should teach me
