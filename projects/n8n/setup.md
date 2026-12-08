<a name="header"><img src="../../assets/headers/n8n-setup.svg" alt="" width="100%"></a>

# Setup: n8n locally with Docker

How I run n8n on my own PC, every part of every command explained.

---

### <a name="leaf-1"><img src="../../assets/leaves/leaf-1.svg" width="16" alt=""></a> &nbsp;Why Docker

**n8n has no classic Windows installer.** It ships as a Docker image: the software packed together with everything it needs.<br>
**Docker is the engine, the browser is the interface.** n8n runs invisibly in a container; the editor is a web page on port 5678.<br>
**The same command works on a server.** What I learn here is what I type on AWS later.

### <a name="leaf-2"><img src="../../assets/leaves/leaf-2.svg" width="16" alt=""></a> &nbsp;The steps

**1. Start Docker Desktop** and wait until it reports the engine as running.

**2. Create a volume**, a storage space that outlives the container:

```
docker volume create n8n_data
```

**3. Start n8n** in the background, for real use:

```
docker run -d --restart unless-stopped --name n8n -p 127.0.0.1:5678:5678 -e GENERIC_TIMEZONE=Europe/Berlin -e TZ=Europe/Berlin -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

**`-d`**: detached, runs in the background; the terminal can be closed<br>
**`--restart unless-stopped`**: the container stays and comes back with Docker, until I stop it myself<br>
**`--name n8n`**: a fixed name instead of a random one<br>
**`-p 127.0.0.1:5678:5678`**: only my own PC may connect (`127.0.0.1`), not the rest of a shared network; then my port, free to choose, and the port n8n listens on inside the container, set by n8n<br>
**`-e GENERIC_TIMEZONE=... -e TZ=...`**: environment variables; without them n8n runs on UTC and every schedule is an hour off<br>
**`-v n8n_data:/home/node/.n8n`**: the volume on the left, the folder where n8n keeps its data on the right<br>
**`docker.n8n.io/n8nio/n8n`**: the image, always last; without a tag Docker takes `latest`

**For a quick test instead**, `-it --rm` in place of `-d --restart unless-stopped`: the log shows in the terminal, and the container is deleted when stopped. The volume survives either way.

**4. Open the editor** at `localhost:5678` and create the owner account. It exists only on this machine.

### <a name="leaf-3"><img src="../../assets/leaves/leaf-3.svg" width="16" alt=""></a> &nbsp;Docker, in my own words

What I had to understand before typing anything, mapped to AWS where it fits.

**Image**: the packed software, read only, a template. Like an AMI.<br>
**Container**: one running copy made from an image, disposable. Like an EC2 instance.<br>
**Volume**: storage Docker keeps outside every container. Like an EBS volume: the instance can go, the data stays. It depends on Docker, not on any container; resetting Docker Desktop deletes it.<br>
**Bind mount**: a real folder on my PC hung into a container, like `./backend:/app` in my seminar project. It survives even Docker.<br>
**Tag**: the version after the colon. `adminer:5` and `adminer:latest` are two different images side by side. No tag means `latest`.<br>
**"Created"**: when the publisher built the image, not when I downloaded it. Docker does not record the download.

**Flags and values**: `-v` is the label, `n8n_data:/home/node/.n8n` the value. One dash for the short form (`-v`), two for the long one (`--volume`, `--rm`). `-rm` with one dash reads as `-r` plus `-m`.<br>
**Order**: flags in any order, but all of them before the image name. Whatever follows the image goes to the software inside, not to Docker.<br>
**Left and right of a colon**: in `-p` and `-v` the left side is mine (my port, my volume), the right side belongs to the container and is set by the software's documentation.<br>
**`-it`**: `-i` keeps my keyboard connected, `-t` gives a terminal (TTY, from teletypewriter).<br>
**`--rm` against `--restart unless-stopped`**: throw the container away on stop, or keep it and bring it back with Docker. The volume survives both.

**Building a `docker run` command from five questions:** what do I want (`docker run`)? Do I watch it, and should it vanish afterwards (`-it --rm`) or run in the background (`-d`)? What is it called (`--name`)? Which door from outside (`-p`)? What has to survive, and where does the software store it (`-v`)? Then the image, last.

**Compose is the same thing written down.** My seminar project starts three containers from one `docker-compose.yml`; every line there has a `docker run` flag behind it.

**PowerShell, CMD or Bash** run the same `docker` program. They differ in how a command continues on the next line: a backtick, a caret, a backslash. Documentation is usually written for Bash.

### <a name="leaf-4"><img src="../../assets/leaves/leaf-end.svg" width="16" alt=""></a> &nbsp;What went wrong

**The first version of the command opened the port to every network.** `-p 5678:5678` listens on all of my PC's network connections, so on a shared network others might reach the editor. `-p 127.0.0.1:5678:5678` limits it to my own machine. My seminar project already does this; the command I started from did not.<br>
**I named the container like the volume.** `--name n8n_data` would have worked, but two different things with one name are a mix up waiting to happen.<br>
**I thought `--rm` had deleted the image.** It deletes the container. The image stays and the next start is instant.
