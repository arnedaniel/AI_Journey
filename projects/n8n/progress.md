<a name="header"><img src="../../assets/headers/n8n-progress.svg" alt="" width="100%"></a>

# Progress Log

A running log of learning n8n by building a pace tracker. Newest entries at the top.

---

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
