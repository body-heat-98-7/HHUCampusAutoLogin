# HHUCampusAutoLogin

[中文说明与安装指南](README.md) · [Tests](tests/) · [Third-party notices](THIRD_PARTY_NOTICES.txt)

A Windows utility I built at Hohai University to help students reconnect to campus Wi-Fi with their own accounts.

## Why I built it

My laptop would sometimes reconnect to campus Wi-Fi but still ask me to sign in through the portal. I built this tool to handle that step automatically, including when I switch back from my phone hotspot.

## Feedback from classmates

I shared the tool with classmates mostly on USB drives. In an anonymous paper survey, 27 of 30 respondents (90%) said they used the tool almost every day. All 30 were satisfied or very satisfied overall.

[Read the survey report (PDF, English on page 2)](docs/user-feedback.pdf) · [View the setup wizard](docs/setup-wizard.png)

## When should the tool leave the connection alone?

| Situation | Expected behavior |
| --- | --- |
| The laptop is on a phone hotspot or another Wi-Fi network | Keep the current connection. |
| The laptop is offline and a saved campus network is available | Try to reconnect when the network checks allow it. |
| The campus connection is already online | Exit without signing in again. |
| A proxy may be active, or its status is uncertain | Skip automatic connection and sign-in for this run. |

## Implementation

Windows schedules checks at sign-in, on network events and periodically. The Python script uses the standard library and exits after each check. It needs no browser driver or continuously running Python service.

The installer and scripts can change Windows network settings, including renewing a network lease and disabling a stale local proxy setting. Review the [Chinese guide](README.md) before installing. Use only your own authorized account and keep personal configuration files private.

## Development and credits

I used AI coding assistants and adapted portions of earlier open-source work. See the [third-party notices](THIRD_PARTY_NOTICES.txt) for attribution and the [MIT license](LICENSE) for the project license.
