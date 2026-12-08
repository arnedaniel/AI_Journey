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
**Step 1 done 2026-12-08**: n8n runs in Docker in the background, bound to my own PC only<br>
**Next up**: the first workflow
<!-- STATE:END -->

### <a name="leaf-3"><img src="../../assets/leaves/leaf-3.svg" width="16" alt=""></a> &nbsp;The road

| | Step | What it is | Status |
|:---:|:---|:---|:---:|
| 1 | Local setup | n8n in Docker on my PC, editor in the browser | ✅ |
| 2 | Tick off items | a form I can open on my phone, items stored in n8n | 🔵 |
| 3 | Pace and deadlines | remaining items divided by my pace gives the new date | · |
| 4 | Morning report | a daily email: done yesterday, due today, deadlines at risk | · |
| 5 | Move to AWS | the same container on an EC2 instance, reachable from anywhere | · |

**Local first, on purpose.** The editor is the new part; a server is a second new part. One at a time. A workflow is a JSON file, so everything built locally moves to the server unchanged.<br>
**No new app.** Ticking off happens in an n8n form, the report arrives by email. Nothing to install on the phone.

### <a name="leaf-4"><img src="../../assets/leaves/leaf-end.svg" width="16" alt=""></a> &nbsp;The files here

[`setup.md`](./setup.md): how to run n8n locally, every command explained, and Docker in my own words<br>
[`progress.md`](./progress.md): dated entries, what I did and what broke<br>
[`study-plan.md`](./study-plan.md): the five steps and what each one should teach me
