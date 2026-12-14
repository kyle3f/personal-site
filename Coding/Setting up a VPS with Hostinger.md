---
title: Setting up a VPS with Hostinger
published: 2026-12-14
lastModified: 2026-12-14
description: Notes on setting up a virtual private server for developing and sharing Python apps
tags: ["notes to self", "linux", "vps", "hostinger"]
sort: 2
---

In a previous series of articles (starting with [[Setting up RunPod]]), I wrote about how I use RunPod to test machine-learning models and share Streamlit apps with colleagues. However, as of late, I've started using a different approach, sans RunPod. 

The problem with my previous approach is that I was using the same machine for two different tasks:

1. Hosting an app that I want people to be able to access at any time.
2. Running computationally expensive tasks that require a GPU.

The first task requires few computational resources, but it needs a machine that is always running. The second task requires substantial computational resources, but only when someone is actually using the app.

Using a RunPod Pod for both tasks means I'm paying for a GPU even when no one is using it. And, given that I'm typically just sharing demos for a handful of colleagues, no one is using it most of the time.

So, instead, I've started using a Virtual Private Server (VPS) to host my apps. So far, it's been much better. Here are my notes on setting one up.

## What is a VPS?

A Virtual Private Server (VPS) is essentially a computer that I rent from someone else and access remotely. Technically, it's a virtual machine running on a physical server alongside other virtual machines, but, for my purposes, it's a little Linux computer that lives somewhere else and is always on.

I can install software on it, clone GitHub repositories to it, run Python scripts on it, and generally do most of the things I would do on my laptop. The main difference is that the server is "headless" meaning it doesn't have a graphical user interface and I communicate with it only via text commands I send from my terminal via Secure Shell (SSH). 

Of course, RunPod Pods are similar since they still involve renting a portion of a computer that I access remotely via SSH. But there is a technical distinction: A VPS is a virtual machine with its own operating system and kernel, whereas a RunPod Pod is a containerized environment that shares the underlying machine's kernel. In RunPod, I only manage my application and it'd dependencies. With a VPS, I also manage the operating system, and other software and services. 

This has practical implications. For example, I no longer need to use a tool like `tmux` to keep my app alive (see [[Using tmux with Streamlit]]). Rather I would set up my apps as services controlled by the native Linux service manager, `systemd` (which is closer to how I would be working in a production environment). But, more on this later. 

Here are some other advantages to using a VPS for sharing apps with colleagues:

1. **It's always on.** I can close my laptop, go on vacation, etc., and my colleagues can still access whatever app I'm sharing.
2. **It's publicly accessible.** I don't need to expose my personal computer or configure my home network to allow other people to access it.
3. **It's cheap.** I don't need a particularly powerful machine to host a Streamlit app or a FastAPI backend. A modest VPS costs a few dollars per month, depending on the provider and billing term.
4. **It's reusable.** Unlike my previous approach with RunPod, I don't need to provision a new machine every time I want to share something. I can use the same VPS to host multiple, completely unrelated projects.

## Step 1: Get a VPS

There are lots of companies that offer VPS hosting (DigitalOcean, Hetzner, Linode, etc.). I went with [Hostinger](https://www.hostinger.com/vps-hosting), mostly because its easy to set up and well-priced.[^1] 

When setting up the VPS, there is an option to choose an operating system. I went with Ubuntu 24.04 LTS.

Once the VPS is provisioned, I should be able to see its public IP address in the Hostinger dashboard. I'll need this in the following steps.

## Step 2: Set up SSH access

I want to be able to access the VPS from a terminal on my laptop using Secure Shell (SSH).

### 1. Create an SSH key

If I don't already have an SSH key on my laptop, I can create one:

```shell
ssh-keygen -t ed25519
```

This will create two files (assuming I use the default location):

```shell
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

The first is my *private* key and the second is my *public* key.

I can view (and copy) the public key using:

```shell
cat ~/.ssh/id_ed25519.pub
```

> [!warning]- Public vs. private keys
> The public key is the one I share with servers, GitHub, etc. The private key stays on my laptop. I should never copy the private key to the VPS.

> [!note] - Managing SSH keys
> In my case, I actually have separate SSH keys for connecting to my personal VPS vs. my work-related servers (e.g., `id_ed25519_personal.pub` vs `id_ed25519_hypeddit.pub`). This is for security purposes; if my VPS private key is compromised, someone can't use that key to access my work-related servers.

Hostinger has an option to add an SSH key when setting up the VPS. Just paste the contents of the public key there.

### 2. Configure the Hostinger firewall

One thing I didn't have to think much about when using RunPod was securing the server itself. However, now that I'm setting up a machine that will be publicly accessible and running indefinitely, I want to be a little more careful.

Hostinger has a firewall that allows me to specify which incoming connections are permitted to access my VPS.

Initially, I only need to allow SSH connections (Port 22). And, since I'm the only one who needs to SSH into the machine, I can restrict access to my own public IP address.

To get my current public IP address, run the following from my laptop:

```shell
curl -4 https://checkip.amazonaws.com
```

Then, in the Hostinger firewall settings, add the following rule:

| Action | Protocol | Port | Source | Source details |
|---|---|---|---|---|
| Accept | TCP | 22 | Custom | MY_PUBLIC_IP/32 |
| Drop | Any | Any | Any | Any |

The `/32` at the end of the IP address specifies that only that particular IPv4 address is permitted.

The second rule drops everything that isn't explicitly permitted by the first rule.

Make sure the firewall is actually attached to the VPS!

> [!warning]- My IP address can change!
> The public IP address assigned to me by my internet service provider is not necessarily permanent. If I haven't accessed my VPS in a while and my SSH connection is timing out, the first thing I should do is check my public IP address and update the firewall rule accordingly.
>
> Also, the firewall changes may take a little time to take effect. I spent some time troubleshooting my SSH configuration only to find that, by the time I got around to testing it again, everything worked.

### 3. Connect to the VPS

Initially, I'll connect as the `root` user:

```shell
ssh root@VPS_IP
```

Obviously, replace `VPS_IP` with the IP address of the VPS (not the IP address of my laptop from the previous step).

At this point, I should be connected to the VPS and can execute commands on it from my laptop.

## Step 3: Set up a non-root user

The `root` user has unrestricted access to the machine. While this is convenient for initially setting up the machine, I don't want to be doing all of my work as `root`.

Instead, I'll create a new user for myself (I've called mine `kds` which, conveniently, are my initials).

While connected to the VPS as `root`, run:

```shell
adduser kds
```

Then, give the user administrative privileges:

```shell
usermod -aG sudo kds
```

Now I can perform administrative tasks as `kds` by explicitly prepending `sudo` to the relevant commands.

### Add SSH access for the new user

The SSH key I added earlier is associated with the `root` user. I want to be able to use the same key to connect as `kds`.

While still connected as `root`, run:

```shell
install -d -m 700 -o kds -g kds /home/kds/.ssh

install -m 600 -o kds -g kds \
  /root/.ssh/authorized_keys \
  /home/kds/.ssh/authorized_keys
```

This assumes my public key was added to `/root/.ssh/authorized_keys` during the initial setup.

Now, open another terminal on my laptop and try connecting as the new user:

```shell
ssh kds@VPS_IP
```

And make sure I can execute commands with `sudo`:

```shell
sudo whoami
```

This should return `root`.

> [!warning]+ Don't close the original SSH session yet!
> Before making any more changes to the SSH configuration, make sure I can successfully connect as the new user and that the new user can execute commands with `sudo`. Otherwise, I risk locking myself out of my own machine.

## Step 4: Disable root login and password authentication

There are two things I no longer need:

1. The ability to SSH into the VPS as `root`.
2. The ability to SSH into the VPS using a password.

I can disable both by editing the SSH configuration on the VPS[^2]:

```shell
sudo vim /etc/ssh/sshd_config
```

Make sure the following settings are present:

```shell
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
```

> [!info]- A gotcha with cloud-init
> My VPS also had an SSH configuration file at `/etc/ssh/sshd_config.d/50-cloud-init.conf` that enabled password authentication.
>
> For most settings, SSH uses the first value it encounters. Thus, if I put `PasswordAuthentication no` after the `Include` directive in the main configuration file, the setting in the cloud-init configuration may take precedence.
>
> Make sure the desired settings are specified before the `Include` directive and check for any conflicting settings.

Before applying the changes, check that the configuration is valid:

```shell
sudo sshd -t
```

If there is no output, the configuration passed the syntax check.

I can also check the effective configuration using:

```shell
sudo sshd -T | grep -E \
'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication'
```

This should return:

```shell
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

Then, reload the SSH service:

```shell
sudo systemctl reload ssh
```

Again, before closing my existing SSH sessions, open a new terminal and make sure I can still connect as `kds`.

Note that this doesn't disable the `root` user itself, nor does it prevent me from using a password with `sudo`. It just disables these methods of accessing the machine remotely via SSH.

## Step 5: Make an SSH alias

I don't want to have to remember the IP address of my VPS every time I want to connect to it.

On my laptop (NOT on the VPS), open the following file:

```shell
vim ~/.ssh/config
```

And add the following:

```shell
Host hostinger
    HostName VPS_IP
    User kds
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Now, instead of typing:

```shell
ssh kds@VPS_IP
```

I can simply type:

```shell
ssh kds@hostinger
```

Technically, since I've specified the user in my SSH configuration, I can shorten this even further:

```shell
ssh hostinger
```

I can of course replace "hostinger" with any alias I choose (e.g., "vps"). This alias also works with other tools that use SSH (e.g., `scp` and `rsync`), which will come in handy when transferring files to the VPS.

## Step 6: Update the VPS

Now that I have a reasonably secure way of accessing the VPS, I want to make sure the software on it is up to date.

Connect to the VPS and run:

```shell
sudo apt update
sudo apt upgrade -y
```

If the updates require a reboot, I can do so with:

```shell
sudo reboot
```

This will disconnect my SSH session. Just wait a bit and reconnect.

### Enable automatic security updates

Unlike a RunPod Pod, which I might terminate after a few hours of use, this machine is going to be running indefinitely. I may go weeks or months without logging into it.

Thus, I want it to automatically install security updates.

Ubuntu has a package for doing this:

```shell
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

When prompted, enable automatic updates.

I can check that the timer responsible for running the updates is active:

```shell
systemctl status apt-daily-upgrade.timer
```

This doesn't obviate the need to periodically log into the machine and update things myself, but it means I'm not relying entirely on my own (unreliable) memory to keep the machine reasonably up to date.

## Step 7: Set up the machine for Python development

At this point, I have a Linux machine that I can access remotely and do whatever I want with.

Since most of my work is in Python, there are a few packages I want to install:

```shell
sudo apt install -y git python3-pip python3-venv
```

I also do a lot of work with audio and video files, so I'll install FFmpeg:

```shell
sudo apt install -y ffmpeg
```

And that's pretty much it for the machine itself. I'll set up separate Python virtual environments for each project rather than install project-specific dependencies globally.

### Alternative: Use uv for Python environment management

As of late, I've been using [uv](https://docs.astral.sh/uv/) to manage my Python environments and dependencies rather than `venv` or `conda`.

One nice thing about `uv` is that it can manage both Python environments and Python installations. Thus, I don't need to concern myself with which version of Python comes installed on the VPS. If I'm working on a project that requires a particular version of Python, `uv` can download and install that version for me.

If I'm using `uv`, I can also forego installing `python3-pip` and `python3-venv` above, since `uv` provides the functionality of both.

#### Install uv

While connected to the VPS as my non-root user, run:

```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then, reload the shell:

```shell
exec $SHELL -l
```

And make sure `uv` is installed:

```shell
uv --version
```

#### Install a specific version of Python (optional)

If I want to use a particular version of Python (e.g., Python 3.12), I can install it using:

```shell
uv python install 3.12
```

This installs a separate Python interpreter managed by `uv` &mdash; it doesn't replace or otherwise interfere with the version of Python that comes with Ubuntu.

#### Set up a Python environment

If I've already been using `uv` to manage a project locally, setting up the environment on the VPS is particularly easy. Assuming I've included the `pyproject.toml` and `uv.lock` files in my repository, I can simply navigate to the repository on the VPS and run:

```shell
uv sync --locked
```

This creates a virtual environment (`.venv`), obtains a compatible version of Python if needed, and installs the dependencies specified in the lockfile. Thus, I can recreate my local project's Python environment on the VPS with a single command. 

In my experience, this approach is *much* more foolproof than trying to `pip install` from a `requirements.txt` that probably hasn't been kept up-to-date. 

However, if I am working with a project that has a traditional `requirements.txt` file, I can use `uv` much like I would use `venv` and `pip`:

```shell
uv venv --python 3.12
source .venv/bin/activate
uv pip install -r requirements.txt
```

> [!info]- No need to activate the virtual environment
> For projects managed by `uv` (i.e., those with a `pyproject.toml`), I don't actually need to activate the virtual environment before executing code. Instead, I can prepend `uv run` to my commands (e.g., `uv run python script.py`), and `uv` will execute them within the project's environment.

Another nice thing about this setup is that I can update the software on my VPS (via `sudo apt upgrade`) without also updating my `uv`-managed Python installations or project dependencies. I can manage these independently, which is particularly useful when I'm hosting multiple projects on the same machine.

## Adding code to the VPS

There are a couple of ways I can get my code onto the VPS.

### Option 1: Clone a GitHub repository

If the code I want to run is already in a public GitHub repository, I can just clone it from the VPS:

```shell
git clone https://github.com/USERNAME/REPOSITORY.git
```

If it's a private repository, I can set up a GitHub Deploy Key using the same approach described in [[Setting up RunPod#Private GitHub repo]].

This has the advantage that I can make changes locally, push them to GitHub, and then pull the changes onto the VPS.

LEFT OFF HERE

### Option 2: Use rsync

Sometimes, I don't actually want to deploy the entirety of a GitHub repository.

For instance, I recently built a demo that used a small subset of the code in a much larger repository. Rather than clone the entire repository (and install a bunch of dependencies that I didn't need), I put the relevant files into a separate folder on my laptop and copied that folder to the VPS using `rsync`.

Here's how I did that:

```shell
rsync -av ./my-demo/ hostinger:~/my-demo/
```

Note that I'm using the SSH alias I set up earlier.

The trailing slash after `./my-demo/` tells `rsync` to copy the *contents* of the folder to the specified location on the VPS.

One nice thing about `rsync` is that, if I subsequently make changes to the code on my laptop, I can run the same command again and it will only transfer the new or changed files.

> [!warning]- Don't transfer everything!
> Depending on how my project is set up, I may have a local Python virtual environment, API keys, cached files, etc., that I don't want to transfer to the VPS.
>
> Note that `rsync` does not automatically respect `.gitignore`. I can explicitly exclude files and folders using `--exclude`:
>
> ```shell
> rsync -av \
>   --exclude='.venv/' \
>   --exclude='.git/' \
>   --exclude='.env' \
>   --exclude='__pycache__/' \
>   ./my-demo/ hostinger:~/my-demo/
> ```


## A quick sanity check

Before moving on to actually hosting apps on the VPS, I like to see what services are currently listening for incoming connections:

```shell
sudo ss -tulnp
```

The main thing I want to see is SSH listening on Port 22. There may also be some system services listening on local addresses (e.g., the system's DNS resolver).

There's an important distinction between a service listening on `127.0.0.1` and one listening on `0.0.0.0`:

- `127.0.0.1` means the service is only accessible from the machine itself.
- `0.0.0.0` means the service is listening on all IPv4 network interfaces (though access may still be restricted by a firewall).

This distinction will become important when I start hosting apps. I don't actually want my apps to be directly accessible from the internet.

Instead, I'll use a *reverse proxy* (specifically, [Caddy](https://caddyserver.com/)) to manage public access to my apps. This will also allow me to give each app its own subdomain, automatically set up HTTPS, and password-protect apps without having to implement authentication in the apps themselves.

I'll cover that in a separate article.

## What about GPUs?

The original reason I started using RunPod was that I needed access to GPUs to test machine-learning models. My little VPS doesn't have a GPU, so how is this any better?

Well, a lot of the apps I've been building lately don't actually require a GPU. Or, more accurately, they don't require *me* to have a GPU. They use third-party APIs for the computationally expensive tasks (e.g., generating images, videos, or text).

In these cases, all I need is a machine to host the app, send requests to the APIs, and do something with the results. My VPS is perfectly capable of doing this.

However, suppose I want to build an app that uses an open-source machine-learning model that requires a GPU and for which there is no readily available API.

One approach would be to go back to using RunPod Pods. But there's another approach: *serverless GPUs*.

### Serverless GPUs

There are a number of services that allow me to execute code on cloud GPUs without having to provision and maintain a GPU server myself. A couple that I'm interested in trying are:

- [Modal](https://modal.com/)
- [Beam](https://www.beam.cloud/)

RunPod also has a [Serverless offering](https://www.runpod.io/serverless), which is distinct from the Pods I've used previously.

What I find particularly appealing about services like Modal and Beam is that they take a code-first approach to provisioning computational resources. That is, I define the computational resources required to execute a particular piece of code *in the code itself*.

The idea is that I could host my app on my VPS, but offload the computationally expensive tasks to one of these services.

Here's a rough sketch of what this would look like:

```text
User
  |
  v
VPS (always running)
  |
  |-- frontend app
  |-- FastAPI backend
  |
  v
Serverless GPU (on demand)
  |
  |-- Machine-learning model
  |
  v
Results returned to VPS
```

The nice thing about this setup is that I don't need to provision a GPU until someone actually does something in my app that requires one.

### Why is this better (for my purposes)?

In [[Setting up RunPod]], I used the example of a GPU that costs $0.40/hr. If I wanted to share an app with colleagues for a week, and I wanted them to be able to access the app at any time during that week, I would spend $67.20 just keeping the Pod running.

Suppose, instead, I host the app on a VPS that costs $8/month and use a serverless GPU that costs an equivalent $0.40/hr of active compute time.

Here's what the cost would look like over the course of a month, assuming a 30-day month:

| GPU usage | Always-on GPU Pod | VPS + on-demand GPU |
|---|---:|---:|
| No usage | $288.00 | $8.00 |
| 1 hour | $288.00 | $8.40 |
| 10 hours | $288.00 | $12.00 |
| 100 hours | $288.00 | $48.00 |

Obviously, these are illustrative numbers. Serverless GPU pricing is not necessarily equivalent to Pod pricing, and there may be additional costs associated with storage, model loading, startup time, etc.

But the point is that the cost of hosting an app is no longer tied to the cost of the computational resources required to execute the most computationally expensive task in that app.

There are some downsides to this approach. For instance, if a GPU worker isn't already running when a request comes in, it may take some time to start up the worker and load the model into memory (*cold start*). And, if I'm doing a lot of interactive experimentation with a model, having a dedicated GPU machine that I can SSH into may still be preferable.

I haven't actually had to use a serverless GPU with my VPS yet, so I'll have to save the implementation details for a future article.

However, for the kinds of things I'm typically building &mdash; demos that I want a handful of people to be able to access over an extended period of time &mdash; I suspect this will be a better approach.

I can leave my apps running indefinitely without worrying much about how much money I'm spending when no one is using them.

[^1]: I'm currently on their "KVM 2" plan which gives a server with 2 CPU cores, 8GB of memory, and 100GB of disk space. So far, this has been enough for the kinds of apps I'm making. For a 2-year commitment, this costs me $8.79/mo (after 2 years, it will renew at $14.99/mo).

[^2]: I use vim as my defacto terminal-based text editor on remote servers because it's almost always already available on any Unix-like system. However, if vim is intimidating, nano is the simpler (and also likely available) alternative. 