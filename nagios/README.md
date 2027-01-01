# Amonit notifications for Nagios Core

Pages whoever is on call through [Amonit](https://www.amonit.dev/) when Nagios Core reports a problem, and resolves the alert on recovery. Two commands run `curl`; there is no script to install.

## Install

1. In Amonit, go to **Integrations → Nagios → Connect**, pick the team to page and copy the webhook URL.
2. Copy [`amonit.cfg`](amonit.cfg) next to your other object files and put your URL in both commands. The file contains a secret: keep it readable only for Nagios.
3. Load it in `nagios.cfg`, with your own path:

```text
cfg_file=/usr/local/nagios/etc/objects/amonit.cfg
```

4. Add the contact `amonit` to the contact group of the hosts and services that should page, often `admins`.
5. Keep `illegal_macro_output_chars` in `nagios.cfg` as Nagios ships it. Nagios runs commands in a shell, and this setting takes shell characters out of the check output.
6. Check the configuration with `nagios -v` and the path to your `nagios.cfg`, then restart Nagios.

It needs `/usr/bin/curl` on the Nagios server.

## What happens

| Notification | In Amonit |
|---|---|
| Service `CRITICAL`, host `DOWN` | P1 alert |
| `WARNING`, `UNKNOWN` or `UNREACHABLE` | P3 alert |
| Recovery | Resolves the alert |

Repeated notifications don't page again. A warning that turns critical does.

Tested with Nagios Core 4.5.12. Full guide: https://www.amonit.dev/docs/nagios/. Help: support@amonit.dev
