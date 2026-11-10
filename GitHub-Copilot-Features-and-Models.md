# GitHub Copilot Features and Models

This page explains which GitHub Copilot features and models are recorded as enabled for ConnectifiedAus, what they mean, and how to check what is available to you.

**New to Copilot?** Complete [[Setting Up GitHub Copilot]] first, using the GitHub account assigned your organisation licence.

## About This Configuration

This is a documentation snapshot prepared on **10 November 2026** from the policy and model lists in the [cntf-tf-github configuration notes](https://github.com/ConnectifiedAus/cntf-tf-github#policies). It is not a live check of GitHub organisation settings, and does not mean these settings are all managed by Terraform.

An enabled policy permits a feature; it does not guarantee that the feature appears in every editor or repository. Your licence, editor version, repository settings, service availability, and more specific policies can affect access. Where the source is unclear, this page calls that out rather than assuming access.

## Features You Can Use

| Feature | Recorded status | What this means for developers |
| --- | --- | --- |
| Copilot Chat in the IDE | Enabled | Ask questions and get help with code in VS Code or Visual Studio. Attach the relevant file or selection so Copilot has useful context. |
| Agent mode in IDE chat | Enabled | Where supported, an agent can edit files and run tools from your editor. Review its plan, requested permissions, commands, and changes. This is different from the cloud agent below. |
| Copilot code review | Enabled | Request a Copilot review where supported to help identify issues. It does not replace required human review or testing. |
| Copilot CLI | Enabled | Terminal-based Copilot use is permitted. It requires its own setup and sign-in; enabling it does not install it or authorise every suggested command. |
| Copilot in GitHub Desktop | Enabled | Copilot integration is permitted in supported GitHub Desktop versions. This is separate from the disabled standalone GitHub Copilot app. |
| Copilot-generated commit messages | Enabled | Generate a draft commit message where supported. Check that it accurately describes the diff before committing. |
| Copilot web search | Enabled | Copilot may use its supported web-search integration to find information. Check sources and do not put confidential information into search requests. Model-native search is separately disabled. |
| Copilot Spaces | Enabled | Spaces can organise context for Copilot. Individual access and sharing have separate settings below; do not assume all Space workflows are available. |
| AI credit paid usage | Enabled | Paid usage is permitted by policy, but budgets and other limits may still apply. It is not unlimited or free usage, and is not approval to increase spending. |

Inline code suggestions are covered in the setup guide. The supplied policy list does not separately state whether completions are enabled; check your editor. The public-code matching restriction below applies to suggestions.

## Disabled or Restricted Features

| Feature | Recorded status | What this means for developers |
| --- | --- | --- |
| Copilot in the cloud | Disabled | Do not expect to delegate work to a Copilot cloud agent through this organisation. You can still use the separately enabled agent mode in your IDE. |
| MCP servers in Copilot | Disabled | Do not configure MCP server integrations as part of this organisation's Copilot workflow. MCP connects an AI assistant to external tools and data. |
| Editor preview features | Disabled | Preview editor features are not enabled by this policy. Use supported features rather than switching to preview builds to bypass the restriction. |
| Standalone GitHub Copilot app | Disabled | Use an approved editor, CLI, or other enabled integration instead. This is not the GitHub Desktop integration. |
| Model-native web search | Disabled | Do not assume a model's own search capability is available, even though Copilot's separate web-search integration is enabled. |
| Semantic indexing for non-GitHub repositories | Disabled | Do not expect this indexing feature for repositories hosted outside GitHub. This is not a statement that all local-file context is blocked. |
| Copilot Spaces Individual Access | Disabled | Treat individual access as restricted. Ask the team which Space workflows are approved before relying on them. |
| Copilot Spaces Individual Sharing | Enabled | The sharing policy is enabled, but it does not override the separate individual-access restriction. Verify access and recipients before sharing context. |
| Copilot user memories | Disabled | Do not rely on Copilot retaining personal instructions through its user-memory feature. |
| Copilot repository memories | Source says `no repo` | The source does not identify an enabled repository or a clear enabled/disabled value. Repository-memory availability needs administrator confirmation. |
| Bring Your Own Language Model Key in select IDEs | Disabled | Do not add a personal or external model API key to bypass the organisation's model selection. No API key is required for normal Copilot setup. |
| Suggestions matching public code | Blocked | Matching suggestions are filtered by policy. This is not a guarantee of originality or licence compliance; still review generated code. |

The recorded **Copilot memory retention is 30 days**. A retention setting does not enable user or repository memory, and should not be read as a retention promise for all Copilot chat or service data.

## Available Models

The following names are copied exactly from the source's **Enabled** model list. They are recorded policy entries, not independently verified model releases or a guarantee that your editor will show these names. If a name is missing or different, ask the team to confirm the current configuration.

| Recorded enabled model |
| --- |
| GPT-5.3-Codex |
| Anthropic Claude Haiku 5.5 |
| Anthropic Claude Opus 4.8 |
| Anthropic Claude Opus 5.5 |
| Anthropic Claude Sonnet 5.5 |
| Google Gemini 4 Argon |
| OpenAI GPT-6 Astra |
| OpenAI GPT-6 Luna |
| OpenAI GPT-6.1 Sol |
| OpenAI GPT-6.1 Terra |
| xAI Grok 4.7 |

### Check and Select a Model

1. Sign in to your editor with the GitHub account assigned your organisation licence.
2. Open Copilot Chat. In **VS Code**, use the Copilot menu to open Chat. In **Visual Studio**, select **Open Chat Window** from the Copilot menu.
3. Find the model selector near the chat input, if available in your editor and current mode. Open it to see the models offered to your account.
4. Choose an available model. For a first check, use a question-only mode such as **Ask**, if offered, and submit:

   ```text
   Explain the currently open file in plain English. Do not edit files or run commands.
   ```

5. If the file is not included, attach it using the chat's context control. Check that you receive a relevant answer.

The Chat model selector does not necessarily control inline code suggestions, code review, or other Copilot surfaces. Model options may differ by editor and mode.

Start with your editor's default available model. Evaluate its answer against your task and tests before switching models. Model names alone do not establish quality, speed, context limits, or cost; check the current usage information shown by Copilot rather than assuming a model is free or unlimited.

## Code Review Rules

| Setting | Recorded value | Developer impact |
| --- | --- | --- |
| Default review effort | Balanced | The default review effort is balanced. |
| Maximum review effort | Balanced (source says `balance`) | Treat balanced as the recorded cap; confirm with the team if the UI offers a different value. |
| Allow Copilot to approve pull requests | Disabled | Copilot feedback does not count as an approval. Follow the repository's required human-review and merge rules. |
| Block reviews requested with an external Copilot licence | Disabled | This particular blocking policy is off. It does not grant repository access or authorise using a personal licence for work. |

Enabling code review does not itself configure automatic reviews for every pull request. Check the repository's workflow or ask your team how to request a review.

## Other Organisation Settings

These settings are mainly for administrators, but help explain behaviour you may see:

| Setting | Recorded value |
| --- | --- |
| Default policy for new features and clients | Enabled; specific feature restrictions still apply |
| Copilot metrics API | Enabled |
| Copilot metrics industry comparison | Enabled |
| Copilot usage metrics | Enabled |

Metrics being enabled does not give every developer permission to access organisation reports. Do not treat it as a statement about exactly which data is collected; consult the organisation's privacy guidance.

### Cloud and Code Review Network Settings

The source records the following settings for **both Copilot in the cloud and Copilot code review**:

| Setting | Recorded value |
| --- | --- |
| Firewall | Enabled |
| Recommended allowlist | Let repositories decide |
| Repository custom rules | Disabled |
| Custom allowlist | Not configured |
| Runner type | Standard GitHub runner |
| Allow repositories to customise runner type | Off |

These are service-side settings, not your workstation's firewall configuration. A firewall being enabled does not mean all network access is blocked. Letting repositories decide the recommended allowlist is separate from allowing custom rules. Cloud settings do not enable the cloud agent: **Copilot in the cloud remains recorded as disabled**.

## Missing a Feature or Model?

1. Check your GitHub account and licence using [[Setting Up GitHub Copilot]].
2. Update your editor and its Copilot components through the approved installation process, then restart if requested.
3. Check whether the feature is supported in your editor, selected mode, and repository. For models, use the actual picker as the check of what is offered to you now.
4. If access differs from this page, raise a **Request** in [Project DevOps Requests](https://github.com/orgs/ConnectifiedAus/projects/5). Include your GitHub username, editor/version, repository if relevant, expected feature or model, and a redacted error or screenshot. Use **Incident** if something previously working has stopped.

Do not include secrets or sensitive code in a request, switch to a personal account to bypass a restriction, or enable paid overages without approval. Administrators should check the live organisation policy before changing access and update this page when the configuration changes.

## Related Guides

- [[Setting Up GitHub Copilot]]
- [[Best Practices for Writing Copilot Prompts]]
- [[Maximizing GitHub Copilot AI Credits]]
- [[Home]]