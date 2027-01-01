# Amonit integrations

Ready-made configuration for sending alerts from your monitoring to [Amonit](https://www.amonit.dev/), the on-call alerting tool for small dev and ops teams. Amonit pages whoever is on call by push notification and phone call, escalates if nobody acknowledges, and resolves the alert when your monitoring reports the recovery.

| Tool | What's here |
|---|---|
| [Icinga 2](icinga/) | Notification commands, a user and apply rules |
| [Nagios Core](nagios/) | Notification commands and a contact |
| [PRTG](prtg/) | Notification template and its payload |

Each folder has its own README with the steps. You need an Amonit account: [30 days free, no card](https://www.amonit.dev/signup/), then free for up to 5 users (20 phone calls in total).

Other tools, from Alertmanager to Zabbix, need only a URL: [all integrations](https://www.amonit.dev/integrations/).

Something doesn't work? Open an issue or write to support@amonit.dev.

License: [MIT](LICENSE)
