<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/readme-header-dark.png">
  <img alt="kwtSMS for Prometheus" src=".github/assets/readme-header-light.png">
</picture>

# kwtSMS for Prometheus

Send Prometheus and Grafana alerts by SMS through [kwtSMS](https://www.kwtsms.com), the SMS gateway for Kuwait and the Gulf.

All kwtSMS integrations: [kwtsms.com/integrations](https://www.kwtsms.com/integrations/)

Prometheus does not send notifications itself: its alerts go to **Alertmanager**, which groups them and passes them on
to receivers (e-mail, chat, webhooks). `kwtsms-prometheus` is a small service that Alertmanager calls as a webhook
receiver; it turns each alert group into one SMS. You add one receiver to your Alertmanager configuration, nothing in
Prometheus itself changes.

```
Prometheus  --alerts-->  Alertmanager  --webhook-->  kwtsms-prometheus  --SMS-->  kwtSMS  -->  phones
```

## Features

- One SMS per alert group: `[FIRING:3] HighCPU critical` and the summary, or `[RESOLVED] ...`.
- Recipients per Alertmanager receiver, so your existing routes decide who gets which alert.
- Retries do not send twice: a repeated notification within 5 minutes is skipped. Only when the answer of kwtSMS is
  lost (network error) is the alert sent again: a phone can then get it twice, but no alert is lost.
- Cost guards: messages cut to 2 SMS pages by default, at most 10 numbers per alert, at most 30 SMS per minute.
- English and Arabic. Arabic is sent as Unicode (70 characters per SMS page).
- Permanent kwtSMS errors (wrong login, zero balance) are not retried; a full queue or a network error is.
- Requires a bearer token, so nobody else on the network can spend your credits.

## Requirements

- Alertmanager (webhook payload version 4; tested with the current prom/alertmanager image, 2026-11-06).
- Outbound HTTPS to `www.kwtsms.com`.
- A kwtSMS account with API access. [Sign up free](https://www.kwtsms.com/cportal/signup/?utm_source=prometheus&utm_medium=readme&utm_campaign=integrations).

## Run it

Docker:

```sh
docker run -d --name kwtsms-prometheus -p 9097:9097 \
  -e KWTSMS_USERNAME=your_api_username \
  -e KWTSMS_PASSWORD_FILE=/run/secrets/kwtsms_password \
  -e AUTH_TOKEN_FILE=/run/secrets/kwtsms_token \
  -v /etc/kwtsms:/run/secrets:ro \
  ghcr.io/kwtsms/kwtsms-prometheus:1
```

Or build the binary: `go build -o kwtsms-prometheus .` and run it with the same environment variables.

## Configure Alertmanager

```yaml
route:
  receiver: oncall-sms
  group_by: [alertname]
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: oncall-sms
    webhook_configs:
      - url: http://kwtsms-prometheus:9097/alert?to=965XXXXXXXX,965XXXXXXXX
        max_alerts: 5
        http_config:
          authorization:
            credentials_file: /etc/alertmanager/kwtsms-token
```

The file `kwtsms-token` holds the same value as `AUTH_TOKEN`.

## Grafana alerts

Grafana Alerting can use the same service, with no extra software:

1. In Grafana open **Alerting, Notification configuration, Contact points, New contact point** (in older versions:
   **Alerting, Contact points**).
2. Name it (for example `oncall-sms`) and choose the integration **Webhook**.
3. URL: `http://kwtsms-prometheus:9097/alert?to=965XXXXXXXX,965XXXXXXXX` (the address Grafana can reach).
4. In the optional settings keep **Authorization Header - Scheme** `Bearer` and put your `AUTH_TOKEN` value in
   **Authorization Header - Credentials**.
5. Click **Test**, then **Send test notification**. Then **Save contact point** and select it in a notification policy or an alert rule.

When the alerts in one notification have different names, the SMS lists each alert by name with its summary.

Grafana's settings: [Configure webhook notifications](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/integrations/webhook-notifier/).

## Settings

| Variable | Default | What it does |
| --- | --- | --- |
| `KWTSMS_USERNAME` | required | kwtSMS API username (not your mobile number) |
| `KWTSMS_PASSWORD` / `KWTSMS_PASSWORD_FILE` | required | kwtSMS API password; prefer the file |
| `AUTH_TOKEN` / `AUTH_TOKEN_FILE` | required | Bearer token Alertmanager must send, 16 characters or more |
| `KWTSMS_SENDER` | `KWT-SMS` | Sender ID shown on the phone |
| `KWTSMS_TEST_MODE` | `0` | `1` = queued on kwtSMS, not delivered; credits held until you delete the message from the Sending Queue |
| `MAX_PAGES` | `2` | Longest SMS, in pages |
| `MAX_NUMBERS` | `10` | Most numbers in one `to=` |
| `MAX_SMS_PER_MINUTE` | `30` | Hard cap; extra notifications get HTTP 429 |
| `LISTEN_ADDR` | `:9097` | Listen address |

`GET /healthz` answers `ok` for liveness checks.

Docker Compose `env_file`: a `$` in a value is read as a variable. If your API password contains `$`, write it as `$$`,
or use `KWTSMS_PASSWORD_FILE`, which is read as it is.

## Keep alert storms under control

Every SMS uses credits. `group_by`, `group_interval` and `repeat_interval` decide how many messages you get: group
related alerts, and repeat no more than every few hours. Route only critical alerts to the SMS receiver. Watch your
kwtSMS balance: at zero, sending stops with `ERR010` in the log.

Alertmanager retries a webhook only on a 5xx answer. A notification refused with HTTP 429 (over `MAX_SMS_PER_MINUTE`)
is not retried: Alertmanager sends it again at the next `group_interval`. Set the cap above your normal alert
rate.

## Troubleshooting

The service logs one line per notification. Common kwtSMS errors: `ERR003` wrong API login, `ERR010` zero balance,
`ERR024` this server's IP is not in your kwtSMS API IP whitelist, `ERR026` the country is not active on your account.
HTTP 401 in the Alertmanager log means the token does not match.

## Support

Help: https://www.kwtsms.com/support.html | FAQ: https://www.kwtsms.com/faq/ | support@kwtsms.com

## Security

See [SECURITY.md](SECURITY.md).

## License

MIT, (c) kwtSMS
