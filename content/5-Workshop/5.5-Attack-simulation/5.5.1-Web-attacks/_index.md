---
title : "Web application attacks"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.5.1 </b> "
---

The repository includes `attack_sim.py`, which has two modes:

| Mode | What it does | Rules triggered | Where to run it |
|---|---|---|---|
| `http` | Sends 6 wrong passwords to `/login` through CloudFront, then checks that `/health` returns **403** | `BRUTE_FORCE_DETECTED` | A machine **outside** `admin_cidr` (for example a phone hotspot) |
| `logs` | Writes test events straight into the `/logsentinel/sample-app` log group with the documentation IP `198.51.100.23` | `BRUTE_FORCE_DETECTED`, `SQL_INJECTION`, `MFA_BYPASS_ATTEMPT` | Any machine with your AWS credentials (no second network needed) |

In both modes the rest of the pipeline is real: the subscription filter invokes the Detector, which writes to DynamoDB, alerts by email and Telegram, and WafSync copies the blocked IP to AWS WAF.

For reference, these are all 7 web app rules. This lab triggers the first three directly; the others use the same pipeline with different thresholds.

| Rule | Severity | Condition | Action |
|---|---|---|---|
| `BRUTE_FORCE_DETECTED` | HIGH | 5 failed logins from one IP within 60 s | Alert + block |
| `SQL_INJECTION` | CRITICAL | SQL injection or path traversal payload detected by the web app | Alert + block |
| `MFA_BYPASS_ATTEMPT` | CRITICAL | 5 wrong TOTP codes after a correct password within 60 s | Alert + block |
| `SLOW_BRUTE_FORCE` | HIGH | 20 failed logins from one IP within 1 hour | Alert + block |
| `SCAN_DETECTED` | HIGH | 30 requests to non-existent paths from one IP within 60 s | Alert + block |
| `ACCOUNT_UNDER_ATTACK` | HIGH | 10 failed logins against one account within 5 minutes, from any number of IPs | Alert only |
| `LOGIN_FAILURE_SPIKE` | HIGH | More than 50 failed logins system-wide within 5 minutes | Alert only |

#### 1. Run the attack simulation

**End-to-end attack** from a machine **outside** `admin_cidr`:

```bash
python attack_sim.py http --target https://<CLOUDFRONT_DOMAIN>
```

The script prints the HTTP status of each attempt and ends with `[OK] HTTP 403 - Access Denied by SOAR Active Defense` once the IP is blocked.

**Test all web rules** from your own machine (with the virtual environment activated):

```bash
python attack_sim.py logs
```

Expected: one `BRUTE_FORCE_DETECTED`, one `SQL_INJECTION`, one `MFA_BYPASS_ATTEMPT`, and the item `BLOCKED_IP#198.51.100.23` (sort key `ACTIVE`, `status` = `ENFORCED`, `ttl` 24 hours ahead). Use `--ip <address>` to choose another test IP.

{{% notice tip %}}
Run `python attack_sim.py http --help` or `python attack_sim.py logs --help` to see the options of each mode.
{{% /notice %}}

You can also reproduce the brute-force attack by hand: on the login page, enter a wrong password **5 times within 60 seconds** from the same IP.

#### 2. Check the Telegram alerts

Within a few seconds, your Telegram bot should send one message for each rule that fired: `BRUTE_FORCE_DETECTED` (both modes), plus `SQL_INJECTION` and `MFA_BYPASS_ATTEMPT` (`logs` mode). Each message is a short HTML message with the severity, the rule, the source IP, the targeted account, and the time in UTC+7.

{{% notice info %}}
Each incident is reported only once, even if the attacker keeps going. All attacker-supplied values (usernames, search strings) are HTML-escaped before being sent, so a payload such as `<script>` cannot break or spoof the message.
{{% /notice %}}

#### 3. Check the email alert

Open the alert mailbox. You should have emails from **LogSentinel Alerts** (Amazon SNS) with the same incidents in more detail.

#### 4. Check the incident records in DynamoDB

1. Open the **DynamoDB console → Tables →** the incident table **→ Explore table items**.
2. You should see one item per incident (rule, severity, source IP, timestamp) and a `BLOCKED_IP#<attacker-ip>` item.
3. Open the `BLOCKED_IP#...` item and check its `ttl` attribute. It is set 24 hours ahead, so DynamoDB removes the block automatically.

![dynamodb items](/images/5-Workshop/5.5-Attack-simulation/dynamodb-items.png)

#### 5. Confirm the web app blocks the attacker

From the attacking machine, open any page of the site. The web app now responds with **HTTP 403**:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://<CLOUDFRONT_DOMAIN>/
# 403
```

The web app keeps the block list in an in-memory cache, so blocking a flood of requests does not generate a flood of DynamoDB reads.

#### 6. (Optional) Look at the Detector logs

Open **CloudWatch → Log groups →** the Detector function's log group (`/aws/lambda/<DetectorFunctionName>`) to see each invocation and the rule that matched.
