# Amonit notifications for Icinga 2

Pages whoever is on call through [Amonit](https://www.amonit.dev/) when Icinga 2 reports a problem, and resolves the alert on recovery. Two notification commands run `curl`; there is no script to install.

## Install

1. In Amonit, go to **Integrations → Icinga → Connect**, pick the team to page and copy the webhook URL.
2. Save [`amonit.conf`](amonit.conf) as `/etc/icinga2/conf.d/amonit.conf` and put your URL in its first line. The file contains a secret: keep it readable only for Icinga.
3. `assign where true` pages for every host and service. To narrow it down, use for example `assign where host.vars.oncall == true`.
4. Check and reload:

```bash
icinga2 daemon -C
systemctl reload icinga2
```

It needs `/usr/bin/curl` on the Icinga server.

## What happens

| Notification | In Amonit |
|---|---|
| Service `CRITICAL`, host `DOWN` | P1 alert |
| Service `WARNING` or `UNKNOWN` | P3 alert |
| Recovery | Resolves the alert |

Repeated notifications don't page again. A warning that turns critical does.

Tested with Icinga 2.16.7. Full guide: https://www.amonit.dev/docs/icinga/. Help: support@amonit.dev
