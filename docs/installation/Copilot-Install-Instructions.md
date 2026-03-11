
# GitHub Copilot CLI — Installation Guide

> **Goal:** Install GitHub Copilot CLI and configure plugins (e.g. WorkIQ) so you can interact with them from the terminal.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| **`copilot-prereqs.json`** | Winget import file - download prior to starting |
| **Microsoft corp account** | `_microsoft` GitHub account - in format of alias_microsoft. All FTEs get one |

---

## Step 1 — Install Dependencies

1. Open **Terminal as Administrator**.
   - In the Start menu, type Terminal. In the app pane on the right, expand the choices and select 'Run as Administrator'.
   - Accept the UAC prompt.
1. Install Pre-requesite Applications
   - Download the Copilot-prereqs.json file.
   - This file contains the following list of applications to install. These are required for GitHub Copilot and GitHub Copilot CLI to function on your machine.
      - Microsoft PowerShell (Version 7.x)
      - Microsoft Visual Studio Code
      - GitHuh CLI - Interact with GitHub repositories using the CLI.
      - GitHub Copilot - GitHub Copilot CLI for using GHCP in the terminal.
      - Git - version control software
      - Node/npm - node.js and node package manager. This is required for WorkIQ
   - In Terminal, navigate to the location where you downloaded the Copilot-prereqs.json file.
   - Run this powershell command.

   ```powershell
   winget import -i copilot-prereqs.json
   ```

1. While the install is running, confirm your Microsoft GitHub Enterprise and Copilot access:
   - Open <https://aka.ms/copilot> and complete any required authentication.
      - Click the Quick Access button and follow the instructions.
      
      ![GitHub Copilot Access Page](images/GH_Copilot_Access_page.png)
      
   - Once you have access to GitHub Copilot, navigate to your personal home page so you can see where you can store your own repos:
     `https://github.com/[YOUR_CORP_ALIAS]_microsoft`

1. Now go back to the Terminal window and view the progress of the install.
1. Once the install finishes, **close the admin terminal**.  
   - This is so we no longer run with elevated permissions and so the applications we just installed are accessible in the terminal.

---

## Step 2 — Authenticate with GitHub

1. Open a **new Terminal** (_without_ Admin).
1. Lets see if we have GitHub CLI installed. Run this commnad:

   ```
   gh
   ```

   This will show all of the commmands available from the GitHub CLI. 

1. Now let's get you signed into the GH-CLI. Run:

   ```
   gh auth login
   ```

1. Answer the prompts with the following responses:

   | Prompt | Selection |
   |---|---|
   | Account | **github.com** |
   | Protocol | **HTTPS** |
   | Authenticate Git? | **Yes** |
   | Auth method | **Login with a web browser** |

> [!TIP]
> Highlight the one-time code and **right-click** to copy it — pressing `Ctrl+C` will kill the terminal session.

> [!TIP]
> Close the browser tab once the terminal confirms you are authenticated.

1. To verify you have access to the Microsoft GitHub Environment, run the following command. 

   ```
   gh auth status
   ```

   This will show information simlar to this image.

![GitHub CLI Status](images/GitHub-Auth-Status.png)


---

## Step 3 — Install WorkIQ

**Microsoft Work IQ** is a command-line interface (CLI) and Model Context Protocol (MCP) server that connects AI assistants to your Microsoft 365 Copilot data. Work IQ enables you to query your emails, meetings, documents, Teams messages, workplace insights, people-related information, and more by using natural language.

There are 2 options for accessing WorkIQ:
- Option A - Copilot Plugin Method
- Option B - Install MCP Server Method

These instructions focus on the Copilot Plugin Method. If you want to know more about the MCP Server installation, you can follow the instuctions [here](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/workiq-overview#install-globally). 

> *Note* - Installing the WorkIQ MCP Server is not required for Copilot to leverage this skill. The plugin will actually run a command to run the MCP without installing it. The Option A instructions are sufficient to communicate with WorkIQ. There may be additional system configurations and permissions you may need to enable to allow for the installation of the WorkIQ MCP server. 

### Option A — Copilot Plugin Method

1. Launch Copilot:

   ```
   copilot
   ```

1. Complete any authentication prompts that appear.
1. Add the GitHub Copilot Plugins repo as a marketplace.

   ```
   /plugin marketplace add github/copilot-plugins
   ```

1. Install the plugin from inside Copilot:

   ```
   /plugin install workiq@copilot-plugins
   ```
1. Close the Terminal window.
---

## Step 4 — Verify Everything Works

1. Open a **Terminal** window (no Admin mode).
1. Launch Copilot:

   ```
   copilot
   ```
1. Notice the information once Copilot loads. You should see 2 MCP servers running.
   - 1 is for GitHub MCP, which was installed with GH Copilot.
   - 1 si for the connection to WorkIQ
![WorkIQ MCP Server](images/WorkIQ-MCP-Working.png)

1. Try a test query — for example:

   ```
   ask copilot about my schedule this week
   ```

---

## Troubleshooting

This section will be updated as we here of issues.

| Issue | How to Check |
|---|---|
