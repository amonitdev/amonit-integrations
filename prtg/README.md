# Amonit notification template for PRTG

Pages whoever is on call through [Amonit](https://www.amonit.dev/) when a PRTG sensor goes down, and resolves the alert when it is no longer down. It uses PRTG's own **Execute HTTP Action**, so there is nothing to install on the PRTG server.

## Create the template

In Amonit, go to **Integrations → PRTG → Connect**, pick the team to page and copy the webhook URL. In PRTG, go to **Setup → Account Settings → Notification Templates**, add a template, turn on **Execute HTTP Action** and fill in:

| Setting | Value |
|---|---|
| URL | your webhook URL from Amonit |
| SNI Handling | Send SNI |
| SNI Name | `yourteam.amonit.dev` (the host name in your URL) |
| HTTP Method | POST |
| Payload | the line in [`payload.txt`](payload.txt), unchanged |
| HTTP Version | HTTP 1.1 |

The URL is a secret: anyone who has it can open and resolve this integration's alerts.

## Use it in a trigger

Open **Notification Triggers** of the root group, or of whatever should page, and add a **State Trigger**:

- **When sensor status is** Down **for at least** 60 **seconds, perform** the template. Don't go below the sensor's scanning interval.
- **When sensor status is no longer** Down, **perform** the same template. This resolves the alert.

For Warning, Unusual, Unknown or Down (Partial), add a state trigger each, set up the same way.

## Test it

Use **Simulate Error Status** on a sensor, then resume it. PRTG's own test button doesn't fill in the placeholders, so it opens a P5 alert called "Test notification from PRTG".

## What happens

| Sensor status | In Amonit |
|---|---|
| Down, Down (Partial) | P2 alert |
| Warning, Unknown | P3 alert |
| Unusual | P4 alert |
| No longer in that status | Resolves the alert |

Full guide: https://www.amonit.dev/docs/prtg/. Help: support@amonit.dev
