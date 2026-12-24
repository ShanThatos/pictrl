# PiCtrl

Turns a Raspberry Pi into a small hosting service. Point it at a Git repo and it installs the app, runs it, puts it online through a Cloudflare Tunnel, and redeploys whenever the repo changes.

It was built to run the [NumBlitz server](https://github.com/ShanThatos/numblitz-server) on a Pi in a remote location, where nobody can easily plug in a keyboard. It still runs there today.

![PiCtrl dashboard with log filters, a restart button and live logs](docs/dashboard.png)

*The dashboard, hosting a small demo app.*

## Features

- **Deploys from Git.** It checks for new commits every 2 minutes, then makes a fresh clone and virtual environment and restarts the app.
- **Public address without opening ports.** It creates the Cloudflare Tunnel and DNS record for the app, and a second one for the dashboard.
- **Web dashboard** with live logs, filters by source and time, and a restart button. Logs are saved and survive reboots.
- **Recovers by itself.** It tries again after a failed deploy, and reboots the Pi if the internet connection is lost.
- **Fresh start every night.** It reboots at 2:00 AM.
- **Watches its own repo too**, and exits when PiCtrl changes so that it can be started again on the new version.

## How it works

```mermaid
flowchart LR
    git["Git repo"] -->|"new commit"| pictrl
    subgraph pi["Raspberry Pi"]
        pictrl["PiCtrl"] -->|"clone, install, run"| app["Your app"]
        pictrl --> dash["Dashboard and logs"]
    end
    app --> cf["Cloudflare Tunnel"]
    dash --> cf
    cf --> web["Internet"]
```

Each deploy runs in a process group, which collects its output for the dashboard and stops every child process before the next deploy starts. PiCtrl gives the app a free port in the `PORT` environment variable and points the tunnel at it.

## Setup

> [!WARNING]
> PiCtrl reboots the machine it runs on: every night if the dashboard is on, and whenever it cannot reach the internet. Use a machine set aside for it.

You need Python 3.12 or later, Git, and [`cloudflared`](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) signed in to your Cloudflare account if you use tunnels. The dashboard uses port 80, which usually needs root.

1. Clone this repo and install the requirements:

   ```bash
   git clone https://github.com/ShanThatos/pictrl.git
   cd pictrl
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Create `config/config.json`, which Git ignores:

   ```json
   {
     "type": "python",
     "git": "https://github.com/you/your-app.git",
     "command": "python main.py",
     "tunnel": "app.example.com",
     "env": { "MY_SETTING": "value" },
     "pictrl_server": {
       "key": "a long password for the dashboard",
       "secret": "a long random string that signs sessions",
       "tunnel": "pictrl.example.com"
     }
   }
   ```

3. Start it:

   ```bash
   python -m pictrl.main
   ```

   Set your system to pull this repo and run that command at startup, and again whenever it exits.

| Setting | Meaning |
|---|---|
| `type` | Kind of app. Only `python` is supported |
| `git` | Repo to deploy, from its default branch |
| `command` | Command that starts the app. It must listen on `PORT` |
| `tunnel` | Optional. Public hostname for the app |
| `env` | Optional. Extra environment variables for the app |
| `pictrl_server` | Optional. Turns on the dashboard, and needs `key` and `secret` |

**Built with** Python, Flask, HTMX, Tailwind CSS and Cloudflare Tunnel.

## Credits

Created by [Shanth Koka](https://github.com/ShanThatos) in November 2024. This README was written with [Claude](https://claude.com/claude-code).
