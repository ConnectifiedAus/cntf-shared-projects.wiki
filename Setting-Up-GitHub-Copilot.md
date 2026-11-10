# Setting Up GitHub Copilot

This guide helps everyone at Connectified — developers, project managers, and other team members — set up GitHub Copilot, sign in with the correct account, and try chat for the first time. No previous Copilot experience is required.

**Choose your editor:** [Visual Studio Code](#set-up-visual-studio-code) | [Visual Studio](#set-up-visual-studio-for-windows)

Visual Studio Code (VS Code) and Visual Studio are different applications. If you are not a developer or are unsure which to use, choose **VS Code**. If you use both, complete setup in each.

> Related: [[GitHub Copilot Features and Models]] | [[Best Practices for Writing Copilot Prompts]] | [[Maximizing GitHub Copilot AI Credits]]

## Prerequisites

- **A GitHub Copilot licence.** You need a Copilot licence assigned by the ConnectifiedAus organisation to your GitHub account. If you do not have one, reach out to your admin to request it before continuing.
- **A GitHub account** that is a member of ConnectifiedAus. A Microsoft account used to sign in to Windows or Visual Studio is not a substitute.
- **Internet access** to download the editor from the web and reach GitHub and Copilot services.

Do not purchase a personal subscription, start a trial, or use a personal Copilot Free plan for work as a workaround; contact your admin instead.

You do not need an API key for this setup. Available models and features depend on your licence, editor version, and organisation policies — see [[GitHub Copilot Features and Models]].

## Set Up Visual Studio Code

### 1. Install VS Code

VS Code is installed by you from the web; it is not deployed by IT.

1. Download the current stable release for your operating system from the [Visual Studio Code website](https://code.visualstudio.com/download).
2. Run the downloaded installer, accept the defaults, then open **Visual Studio Code**.
3. If it is already installed on Windows, select **Help > Check for Updates** and restart if prompted. On macOS, use **Code > Check for Updates**.

The keyboard shortcuts below are for Windows. On macOS, use `Cmd` instead of `Ctrl`.

### 2. Add the GitHub Copilot Extensions

1. Open the Extensions view by selecting the Extensions icon in the left sidebar or pressing `Ctrl+Shift+X`.
2. Search for `GitHub Copilot`.
3. Select **GitHub Copilot** (published by GitHub) and select **Install**.
4. Search for and install **GitHub Copilot Chat** (published by GitHub) if it was not added automatically.
5. Restart or reload VS Code if prompted.

Only install extensions published by **GitHub**. Ignore third-party extensions with similar names.

### 3. Sign In

1. Find the **Copilot** icon in the status bar at the bottom of VS Code and select **Sign in to use GitHub Copilot**.
2. Choose the **GitHub** sign-in option and follow the browser prompts. For ConnectifiedAus on github.com, use your GitHub.com account, not the GHE.com option.
3. Check the username shown in the browser before authorising. It must be the account assigned your Copilot licence.
4. Approve the requested sign-in permissions and allow the browser to reopen VS Code if asked.

If the sign-in option is missing, open the Command Palette (`Ctrl+Shift+P`) and search for **GitHub Copilot: Sign in**. If Copilot is still unavailable, see [Troubleshooting](#troubleshooting).

### 4. Create a Sample File and Test Chat

You do not need an existing project or code for this test. You will create a small sample file and ask Copilot about it.

1. Create a new empty folder on your computer, for example `Documents\copilot-sample`.
2. In VS Code, select **File > Open Folder** and choose that folder. If asked about Workspace Trust, select **Yes, I trust the authors** — it is your own empty folder.
3. Select **File > New File**, name it `meeting-notes.md`, and paste the following sample text:

   ```markdown
   # Project Kick-off Meeting

   - Attendees: Alex (PM), Sam (Developer), Jo (Client)
   - The client wants the new portal live by 30 March.
   - Sam needs access to the test environment by next Friday.
   - Jo will send the branding guidelines this week.
   - Risk: the payment provider has not confirmed its API timeline.
   ```

4. Save the file (`Ctrl+S`).
5. Open **Chat** from the Copilot icon or with `Ctrl+Alt+I`.
6. If a mode selector is available, choose **Ask** for this first test. Ask mode answers questions without changing files.
7. Enter:

   ```text
   Summarise #file:meeting-notes.md and list the action items with owners and due dates in a table. Do not change any files.
   ```

8. Confirm that you receive a relevant summary and table. If Copilot cannot see the file, attach it using the chat's **Add Context** control and try again.

For more ideas on what to ask and how to phrase it, see [[Best Practices for Writing Copilot Prompts]].

### 5. Optional for Developers: Test Inline Code Suggestions

1. In the same sample folder, create a new file named `copilot-test.js`.
2. Type the following comment, then press `Enter` and begin typing `function`:

   ```javascript
   // Return the sum of two numbers.
   ```

3. Pause briefly. Copilot should offer a suggestion as faint text in the editor. The exact suggestion will vary and may not appear on every attempt.
4. Press `Tab` to accept a suggestion or `Esc` to dismiss it.

Delete the sample folder when you are finished.

**Success check:** Chat answers a question about your sample file. Developers should also see an inline code suggestion. If something does not work, use the [Troubleshooting](#troubleshooting) table below.

## Set Up Visual Studio for Windows

### 1. Install or Update Visual Studio

Visual Studio is installed by you from the web; it is not deployed by IT.

1. If Visual Studio is not installed, download the installer from the [Visual Studio website](https://visualstudio.microsoft.com/downloads/) and run it.
2. If it is already installed, open **Visual Studio**, select **Help > About Microsoft Visual Studio**, and check the version. These instructions cover **Visual Studio 2022 version 17.10 or later**, including newer releases.
3. To update, open **Visual Studio Installer** from the Windows Start menu and select **Update** for your installed edition, if available. Close Visual Studio when the installer requests it.

This section is for Visual Studio on Windows, not the retired Visual Studio for Mac.

### 2. Add the GitHub Copilot Component

Copilot may already be installed. If its menu is available, continue to sign-in; otherwise:

1. Open **Visual Studio Installer** and select **Modify** for the Visual Studio installation you use.
2. Select **Individual components**, search for `Copilot`, and select **GitHub Copilot**. It may also appear under a workload's optional components.
3. Select **Modify** to install it, then reopen Visual Studio when installation completes.

The integrated component includes both code suggestions and chat. You do not need separate legacy Copilot and Copilot Chat extensions from **Extensions > Manage Extensions**.

### 3. Sign In With Your GitHub Account

1. Select the **Copilot** status icon near the upper-right corner of Visual Studio.
2. Select **Sign in to use Copilot**, or open the Chat window and select **Sign in**, depending on the options displayed.
3. Follow the prompts to add your **GitHub** account and complete browser authorisation. Use the account assigned your Copilot licence.
4. If necessary, open your profile/account menu in Visual Studio and select **Account settings** to add the GitHub account.
5. If several GitHub accounts are listed, make the account with your Copilot licence the **active** GitHub account.

You can keep your Microsoft account signed in for Visual Studio licensing; Copilot also needs the correct GitHub account.

### 4. Create a Sample Project and Test Copilot

1. Select **File > New > Project**, choose **Console App** (C#), name it `CopilotSample`, and create it in a temporary location.
2. Select **Open Chat Window** from the Copilot menu.
3. Choose **Ask** if a mode selector is available, and enter:

   ```text
   Explain #Program.cs in plain English. Do not change any files or run commands.
   ```

4. Confirm you receive a relevant answer. Attach `Program.cs` using the chat's context control if it is not included automatically.
5. In `Program.cs`, type `// Return the sum of two integers.` on a new line, press `Enter`, and begin a method declaration such as `static int Add(`.
6. Pause for an inline suggestion. Press `Tab` to accept it or `Esc` to dismiss it. Suggestions vary; try a little more context if none appears.
7. Delete the sample project when finished.

**Success check:** Chat answers a question about the sample project and an inline code suggestion appears.

## Use Copilot Safely

- Start with questions and explanations before trying agent workflows. Agents can edit files and run tools; review the requested actions and permission prompts before approving them.
- Never paste passwords, API keys, access tokens, connection strings containing secrets, or customer/personal data into chat. Follow company policy before sharing work code or attaching files.
- Review generated code and the Git diff, run relevant tests, and check security and licensing implications before committing. You remain responsible for the changes.
- Use only approved models and integrations. Do not add a personal API key or bypass organisation restrictions to unlock a feature.
- Model availability and usage allowances can vary. Check the editor's Copilot usage display if you hit a limit; consult the team before enabling paid overages. See [[Maximizing GitHub Copilot AI Credits]] to make your allowance go further.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Copilot asks you to subscribe or offers Copilot Free | Check that you signed in with the correct GitHub username. If it is correct, reach out to your admin to assign a Copilot licence to that account. Do not buy a subscription to bypass this. |
| The browser signs in to the wrong GitHub account | Switch to the correct account in the browser before authorising. In VS Code, check **Accounts > Manage Extension Account Preferences** for Copilot if available; otherwise sign out of the wrong account and sign in again. In Visual Studio, check the active GitHub account in **Account settings**. |
| VS Code has no Copilot or Chat controls | Update VS Code and check that AI features have not been disabled through the `chat.disableAIFeatures` setting. Open Extensions (`Ctrl+Shift+X`) and confirm the GitHub-published **GitHub Copilot** and **GitHub Copilot Chat** extensions are installed and enabled. |
| Visual Studio has no Copilot menu | Confirm your Visual Studio version and install the **GitHub Copilot** component through Visual Studio Installer. Restart Visual Studio. |
| Chat works, but inline suggestions do not | Check the Copilot status/settings menu to enable completions for the current language. In VS Code, also check **Editor: Inline Suggest Enabled** in Settings. Try a normal source file with some surrounding code; content exclusions or organisation policies may limit suggestions. |
| Sign-in loops, expired credentials, or SSO prompts | Finish authorisation in the browser and complete SSO if requested. Sign in again; in Visual Studio, use **Refresh your GitHub credentials** if offered in the Copilot menu. |
| Copilot is unreachable, times out, or reports a certificate/proxy error | Check your connection and [GitHub Status](https://www.githubstatus.com/). Ask IT to check the company proxy, firewall, VPN, and certificates against GitHub's [network guidance](https://docs.github.com/en/copilot/how-tos/troubleshoot-copilot/troubleshoot-network-errors). Do not disable certificate validation or security controls. |
| A model, agent mode, or feature is unavailable | Update the editor and check [[GitHub Copilot Features and Models]] to see whether organisation policies allow it. Not every feature is available in both editors. |
| You reach a usage limit | Check your usage and the limit shown in the editor. Ask the team about approved alternatives or when the allowance resets; reinstalling will not reset usage. |

If you are still blocked, raise a **Request** in [Project DevOps Requests](https://github.com/orgs/ConnectifiedAus/projects/5). For a previously working setup that has stopped working, use **Incident**. Include your editor name/version, GitHub username, the failing step, and the exact error or a redacted screenshot. Do not include tokens, passwords, or sensitive source code.

## Next Steps

- [[GitHub Copilot Features and Models]] - what is enabled for the organisation and which model to choose
- [[Best Practices for Writing Copilot Prompts]] - how to ask Copilot for good results first time
- [[Maximizing GitHub Copilot AI Credits]] - how to get the most from your usage allowance
- [[Home]]


## Official References

Menu wording can change between editor releases. Use these official guides if your screen differs:

- [Set up GitHub Copilot in VS Code](https://code.visualstudio.com/docs/copilot/setup)
- [Manage GitHub Copilot installation and state in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-github-copilot-install-and-states?view=visualstudio)
- [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans)
- [GitHub Copilot Trust Center](https://resources.github.com/copilot-trust-center/)