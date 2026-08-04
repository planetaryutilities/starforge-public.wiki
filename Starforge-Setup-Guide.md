# Starforge Setup Guide

This guide walks you through installing and running Starforge locally with Docker. It covers both **Windows** and **Mac/Linux**, and two types of people:

- **Users** — you just want to run the app. You'll receive a zip file with a ready-made `.env`, and use simple tools.
- **Developers** — you're working on the code. You'll clone the repository and set up your own `.env`.

Throughout the guide, look for the labels **[Windows]**, **[Mac/Linux]**, **[User]**, and **[Developer]** to follow the path that applies to you. Steps marked **[Everyone]** apply to all.

---


## Step 1 — Install Docker Desktop [Everyone]

Docker is the program that runs Starforge behind the scenes.

Download and install it here: [Docker Desktop](https://www.docker.com/products/docker-desktop/)

Run the installer and follow the prompts. Restart your computer if it asks you to.


---

## Step 2 — Install WSL [Windows only]

WSL (Windows Subsystem for Linux) is required for Docker Desktop to work properly on Windows. **Mac and Linux users can skip this step.**

Open your terminal and type:

```
wsl --install
```

Then **restart your computer**. This step is required — Docker will not work correctly until you've restarted.


---

## Step 3 — Get the Starforge files

This is the first place the steps differ depending on whether you're a user or a developer.

### [User]

You'll receive a **zip file** of the whole Starforge project. This zip already includes a ready-made `.env` file, so you won't need to set that up yourself.

1. Save the zip file somewhere easy to find, like your Desktop.
2. Extract it:
   - **[Windows]** Right-click the zip file and choose **Extract All**.
   - **[Mac/Linux]** Double-click the zip file, or right-click and choose to extract/unarchive it.
3. Remember where you extracted it — you'll need this folder for the rest of the guide.


### [Developer]

You'll open the project (the "repository" or "repo") in a code editor. We recommend **VS Code**.

1. Download and install VS Code here: [VS Code](https://code.visualstudio.com/)
2. Open VS Code.
3. Load the repo into VS Code:
   - Press `Ctrl + Shift + P` (Windows) or `Cmd + Shift + P` (Mac) to open the command menu
   - Type **Git: Clone** and select it
   - Paste the repository URL and choose a folder to save it to
   - When it finishes, click **Open** to open the repo


---

## Step 4 — Set up your environment file

### [User] — all platforms

Good news — your `.env` file has already been set up for you and included in the files you received. You don't need to do anything for this step. Skip ahead to **Step 5**.

### [Developer] — all platforms

Starforge needs a settings file called `.env`. The project comes with an example file named `.env.example` that you'll copy and then edit.

1. Open the terminal in VS Code.
2. Copy the example file by typing:

```
cp .env.example .env
```

3. Open the new `.env` file in VS Code and fill in the values below.

**Values to fill in (developers only).** Only the first is required; the rest are optional depending on what features you need.

- `FLEXO_AUTH` — Bearer token (get from `flexo-mms-dev/env/flexo-sysmlv2.env`)
- `SYSIDE_LICENSE_KEY` — Optional, for SysIDE features
- `OPENAI_API_KEY` — Optional, for LLM service
- `ANTHROPIC_API_KEY` — Optional, for LLM service
- `PROMPT_REPO_TOKEN` — Optional, for prompt repository access
- `ACCESS_KEY`, `SECRET_KEY` — Optional, for AWS/storage
- `ONSHAPE_TARGET_ASSEMBLY_URL` — Optional, for OnShape integration


---

## Step 5 — Log in to the Starforge registry [Everyone]

Before Starforge can download what it needs, you have to log in.

1. Open a terminal (in VS Code for developers, or a standard terminal for users).
2. Type:

```
docker login artifactory.starforge.app
```

3. Enter your credentials when prompted.
4. You'll see a **Login Succeeded** message when it works.



---

## Step 6 — Start Starforge

The way you start Starforge depends on your operating system.

### [Windows]

Windows uses a **start file** that handles everything for you.

1. In the Starforge folder, find the file named **start** and click it.
2. A terminal window will open and show a prompt that looks like this:

<img width="713" height="163" alt="image" src="https://github.com/user-attachments/assets/e0488b10-2b25-41aa-bbbd-f5ee7b814721" />


3. Type **Y** and press Enter.
4. Starforge will now start downloading all of its images (the components it needs to run). This can take a while.



5. When the downloads finish, find the **start** file and click it again.
6. The same prompt appears — type **Y** and press Enter.
7. Starforge will load. When it's ready, you'll see **Starforge is running**.

### [Mac/Linux]

Mac and Linux start Starforge using manual commands in the terminal, run from inside the Starforge folder.

1. Start all services:

```
docker compose up -d
```

2. Seed the Flexo organization:

**[Mac]**
```
./flexo-mms-dev/seed-org.sh
```

**[Linux]**
```
./flexo-mms-dev/seed-org.sh
```

If the above command doesn't work on your Linux machine, use this one instead:

```
./flexo-mms-dev/seed-org-ubuntu.sh
```


---

## Step 7 — Open JupyterLab [Everyone]

Once Starforge is running, open JupyterLab in your browser at:

[http://localhost:8889](http://localhost:8889/)

Note: authentication is disabled — no token required.

You're now in and ready to use Starforge.


---

## Troubleshooting

### TLS Handshake Timeout error [Windows / Developer]

If the first run fails with an error called **TLS Handshake Timeout**, this is likely a network issue where downloading everything at once times out.

You can work around it by downloading the images one at a time. In the terminal, run:

```
docker compose config --services | ForEach-Object { docker compose pull $_ }
```

This pulls each image individually. Once it finishes, go back to **Step 6** and continue as normal.


### Browser still asks for a token

If your browser redirects to a token page even though the server logs show no token:

1. Clear browser cache and cookies:
   - Chrome/Edge: press `Ctrl+Shift+Delete` (or `Cmd+Shift+Delete` on Mac)
   - Select "Cookies and other site data" and "Cached images and files"
   - Set time range to "All time"
   - Click "Clear data"
2. Clear site-specific cookies:
   - Open browser DevTools (F12)
   - Go to the Application/Storage tab
   - Find "Cookies" → `http://localhost:8888`
   - Delete all cookies for localhost:8888
3. Use incognito/private mode:
   - Open a new incognito/private window
   - Navigate to [http://localhost:8888](http://localhost:8888/)
4. Check server logs:

```
docker logs jupyterlab | grep -i token
```

This should show URLs without tokens (e.g. `http://localhost:8888/lab` not `http://localhost:8888/lab?token=...`)

5. Restart the container:

```
docker compose restart jupyterlab
```