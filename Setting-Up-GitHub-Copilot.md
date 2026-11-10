# Setting Up GitHub Copilot

This guide helps ConnectifiedAus developers set up GitHub Copilot, sign in with the correct account, and check that code suggestions and chat work. No previous Copilot experience is required.

**Choose your editor:** [Visual Studio Code](#set-up-visual-studio-code) | [Visual Studio](#set-up-visual-studio-for-windows)

Visual Studio Code (VS Code) and Visual Studio are different applications. Follow only the section for the application you use. If you use both, complete setup in each.

## Before You Start

1. Sign in to [GitHub](https://github.com) with the account you use for ConnectifiedAus work. Accept any pending organisation invitation and complete single sign-on (SSO) if prompted.
2. Open your [Copilot settings](https://github.com/settings/copilot) to check whether that account has Copilot access. Organisation membership alone does not grant a Copilot licence.
3. If you need an organisation-provided licence, raise a **Request** in [Project DevOps Requests](https://github.com/orgs/ConnectifiedAus/projects/5). Include your GitHub username and ask for GitHub Copilot access. Wait for confirmation before proceeding with work projects.
4. Install or update your chosen editor using the steps below. Installing software may require IT assistance on a managed device.
5. Make sure your device can access GitHub and Copilot services through the company network or VPN.

**Use the account assigned your organisation licence.** A Microsoft account used to sign in to Windows or Visual Studio is not a substitute for the GitHub account with Copilot access. Do not purchase a personal subscription, start a trial, or use a personal Copilot Free plan for work as a workaround for missing organisation access; ask the team first.

You do not need an API key for this setup. Available models and features depend on your licence, editor version, and organisation policies.

## Set Up Visual Studio Code

### 1. Install or Update VS Code

1. Download the current stable release from [Visual Studio Code](https://code.visualstudio.com/download), or use your company's approved software installation process.
2. Install and open **Visual Studio Code**.
3. If it is already installed on Windows, select **Help > Check for Updates** and restart if prompted. On macOS, use **Code > Check for Updates**.

The keyboard shortcuts below are for Windows. On macOS, open the Command Palette with `Cmd+Shift+P` instead of `Ctrl+Shift+P`.

### 2. Enable Copilot and Sign In

1. Find the **Copilot** icon in the status bar at the bottom of VS Code. Hover over it and select **Use AI Features**. Depending on your version and sign-in state, you may see **Set up Copilot** or **Sign in to use Copilot** instead.
2. Choose the **GitHub** sign-in option and follow the browser prompts. For ConnectifiedAus on github.com, use your GitHub.com account, not the GHE.com option.
3. Check the username shown in the browser before authorising. It must match the account assigned your organisation licence.
4. Approve the requested sign-in permissions and allow the browser to reopen VS Code if asked.
5. Follow any remaining setup prompts. VS Code installs the required Copilot extensions automatically; restart or reload if prompted.
6. Open the Copilot status menu and confirm you are signed in without an access error.

If the setup option is missing, open the Command Palette (`Ctrl+Shift+P`) and search for **GitHub Copilot: Sign in**. If Copilot is still unavailable, see [Troubleshooting](#troubleshooting).

### 3. Open a Project and Test Chat

1. Select **File > Open Folder** and choose a local development repository. If you have not cloned it yet, ask your team for the repository URL and cloning instructions.
2. If VS Code asks about Workspace Trust, trust the folder only if you know and trust its contents.
3. Open a source file, then open **Chat** from the Copilot menu.
4. If a mode selector is available, choose **Ask** for this first test. If the editor uses different labels, choose a question-only mode rather than an agent that makes changes.
5. Enter:

   ```text
   Explain the currently open file in plain English. Do not change any files or run commands.
   ```

6. Confirm that you receive a relevant response. If Copilot cannot see the file, attach it using the chat's **Add Context** control and try again.

### 4. Test Inline Code Suggestions

1. Open a temporary source file in a language you use, such as a JavaScript file named `copilot-test.js`.
2. Type the following comment, then press `Enter` and begin typing `function`:

   ```javascript
   // Return the sum of two numbers.
   ```

3. Pause briefly. Copilot should offer a suggestion as faint text in the editor. The exact suggestion will vary and may not appear on every attempt.
4. Press `Tab` to accept a suggestion or `Esc` to dismiss it.
5. Remove the temporary test file when finished; there is no need to commit it.

**Success check:** You can ask a question in Chat and receive an inline code suggestion. If only one works, use the troubleshooting table below.

## Set Up Visual Studio for Windows

### 1. Check Your Version

1. Open **Visual Studio**, then select **Help > About Microsoft Visual Studio** to check the version.
2. Use a current, supported Visual Studio release approved by your team. These instructions cover the integrated Copilot component available in **Visual Studio 2022 version 17.10 or later**, including newer Visual Studio releases.
3. To update, open **Visual Studio Installer** from the Windows Start menu and select **Update** for your installed edition, if available. Close Visual Studio when the installer requests it.

If you are on an older release, update or ask IT for help rather than following legacy extension-installation instructions. This section is for Visual Studio on Windows, not the retired Visual Studio for Mac.

### 2. Install the Copilot Component

Copilot may already be installed. If its menu is available, continue to sign-in; otherwise:

1. Open **Visual Studio Installer** and select **Modify** for the Visual Studio installation you use.
2. Select **Individual components**, search for `Copilot`, and select **GitHub Copilot**. It may also appear under a workload's optional components.
3. Select **Modify** to install it, then reopen Visual Studio when installation completes.

The integrated component includes both code suggestions and chat. You do not need separate legacy Copilot and Copilot Chat extensions.

### 3. Sign In With Your GitHub Account

1. Select the **Copilot** status icon near the upper-right corner of Visual Studio.
2. Select **Sign in to use Copilot**, or open the Chat window and select **Sign in**, depending on the options displayed.
3. Follow the prompts to add your **GitHub** account and complete browser authorisation. Use the same account whose Copilot access you checked earlier.
4. If necessary, open your profile/account menu in Visual Studio and select **Account settings** to add the GitHub account.
5. If several GitHub accounts are listed, make the account with your organisation Copilot licence the **active** GitHub account.
6. Reopen the Copilot status menu and confirm it is active rather than asking you to sign in or obtain access.

You can keep your Microsoft account signed in for Visual Studio licensing; Copilot also needs the correct GitHub account.

### 4. Open a Solution and Test Copilot

1. Open a development project or solution using **File > Open > Project/Solution**.
2. Open a source file, then select **Open Chat Window** from the Copilot menu.
3. Choose **Ask** if a mode selector is available, and enter:

   ```text
   Explain the currently open file in plain English. Do not change any files or run commands.
   ```

4. Confirm you receive a relevant answer. Attach the file using the chat's context control if it is not included automatically.
5. In a temporary C# file inside a C# project, type `// Return the sum of two integers.`, press `Enter`, and begin a method declaration such as `public static int Add(` inside a class.
6. Pause for an inline suggestion. Press `Tab` to accept it or `Esc` to dismiss it. Suggestions vary; try a little more context if none appears.
7. Remove the temporary test file when finished and do not commit test-only changes.

**Success check:** The Copilot status is active, Chat answers a question, and an inline code suggestion appears.

## Use Copilot Safely

- Start with questions and explanations before trying agent workflows. Agents can edit files and run tools; review the requested actions and permission prompts before approving them.
- Never paste passwords, API keys, access tokens, connection strings containing secrets, or customer/personal data into chat. Follow company policy before sharing work code or attaching files.
- Review generated code and the Git diff, run relevant tests, and check security and licensing implications before committing. You remain responsible for the changes.
- Use only approved models and integrations. Do not add a personal API key or bypass organisation restrictions to unlock a feature.
- Model availability and usage allowances can vary. Check the editor's Copilot usage display or your Copilot settings if you hit a limit; consult the team before enabling paid overages.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Copilot asks you to subscribe or offers Copilot Free | Check the signed-in GitHub username and your [Copilot settings](https://github.com/settings/copilot). Ask the team to confirm a licence is assigned to that exact account. Do not buy a subscription to bypass this. |
| The browser signs in to the wrong GitHub account | Switch to the correct account in the browser before authorising. In VS Code, check **Accounts > Manage Extension Account Preferences** for Copilot if available; otherwise sign out of the wrong account and sign in again. In Visual Studio, check the active GitHub account in **Account settings**. |
| VS Code has no Copilot or Chat controls | Update VS Code and check that AI features have not been disabled through the `chat.disableAIFeatures` setting. Check Extensions (`Ctrl+Shift+X`) for disabled GitHub-published Copilot extensions. If the setting is managed by your organisation, contact IT rather than overriding it. |
| Visual Studio has no Copilot menu | Confirm your Visual Studio version and install the **GitHub Copilot** component through Visual Studio Installer. Restart Visual Studio. |
| Chat works, but inline suggestions do not | Check the Copilot status/settings menu to enable completions for the current language. In VS Code, also check **Editor: Inline Suggest Enabled** in Settings. Try a normal source file with some surrounding code; content exclusions or organisation policies may limit suggestions. |
| Sign-in loops, expired credentials, or SSO prompts | Finish authorisation in the browser and complete SSO if requested. Sign in again; in Visual Studio, use **Refresh your GitHub credentials** if offered in the Copilot menu. |
| Copilot is unreachable, times out, or reports a certificate/proxy error | Check your connection and [GitHub Status](https://www.githubstatus.com/). Ask IT to check the company proxy, firewall, VPN, and certificates against GitHub's [network guidance](https://docs.github.com/en/copilot/how-tos/troubleshoot-copilot/troubleshoot-network-errors). Do not disable certificate validation or security controls. |
| A model, agent mode, or feature is unavailable | Update the editor and check with the team whether your plan and organisation policies allow it. Not every feature is available in both editors. |
| You reach a usage limit | Check your usage and the limit shown in the editor. Ask the team about approved alternatives or when the allowance resets; reinstalling will not reset usage. |

If you are still blocked, raise a **Request** in [Project DevOps Requests](https://github.com/orgs/ConnectifiedAus/projects/5). For a previously working setup that has stopped working, use **Incident**. Include your editor name/version, GitHub username, the failing step, and the exact error or a redacted screenshot. Do not include tokens, passwords, or sensitive source code.

## Next Steps

- [[Best Practices for Writing Copilot Prompts]]
- [[Maximizing GitHub Copilot AI Credits]]
- [[Home]]

## Official References

Menu wording can change between editor releases. Use these official guides if your screen differs:

- [Set up GitHub Copilot in VS Code](https://code.visualstudio.com/docs/copilot/setup)
- [Manage GitHub Copilot installation and state in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-github-copilot-install-and-states?view=visualstudio)
- [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans)
- [GitHub Copilot Trust Center](https://resources.github.com/copilot-trust-center/)