# Snort → Splunk detection pipeline

**Goal:** stand up Snort as a network IDS, write a rule that fires on specific traffic, and forward its alerts into Splunk so they're searchable alongside other logs.

**Environment:** Kali Linux VM in the isolated lab network.

## Approach

1. **Install and configure Snort.** Set `HOME_NET` to the monitored interface's address and enabled full alert output.
2. **Write a detection rule.** A local rule to alert on UDP traffic reaching the monitored network (see [`rules/local.rules`](rules/local.rules)).
3. **Generate traffic and confirm alerts.** Sent UDP traffic and watched Snort alert on the console in real time.
4. **Forward to Splunk.** Installed the Splunk Universal Forwarder, pointed it at Snort's alert file ([`splunk/inputs.conf`](splunk/inputs.conf)), and sent the data to a Splunk indexer listening on 9997 ([`splunk/outputs.conf`](splunk/outputs.conf)).
5. **Confirm end to end.** Searched `index=snort` in Splunk and saw the alerts arrive.

![Snort alerting on UDP traffic at the console](images/01-snort-console-alerts.jpg)

![Forwarder input monitoring the Snort alert file](images/02-forwarder-inputs.jpg)

![Forwarder output pointing at the indexer](images/03-forwarder-outputs.jpg)

![Alerts arriving in Splunk under index=snort](images/04-splunk-search.jpg)

## What this demonstrates

A single IDS alerting to a console is only useful if someone's watching that console. The point of this lab is the **pipeline**: detection (Snort) feeding into a searchable, central store (Splunk), which is how detection actually works at scale — alerts become data you can query, correlate, and alert on.

## Takeaways

- Snort rules are the detection logic; the alert's `sid` and message are what make it findable later. Keep custom rules in a dedicated local file so they survive a ruleset update.
- Getting the forwarder working is mostly plumbing: the input has to point at the exact alert file Snort writes, and the output at an indexer that's actually listening. A mismatch anywhere and the console still shows alerts while Splunk stays empty — so always confirm end to end, not just that Snort fired.
- The UDP rule here is deliberately broad for a demo. In production you'd scope rules tightly to avoid drowning analysts in noise.

## Files

- [`rules/local.rules`](rules/local.rules) — the custom Snort rule
- [`splunk/inputs.conf`](splunk/inputs.conf) — forwarder input (monitors Snort's alert file)
- [`splunk/outputs.conf`](splunk/outputs.conf) — forwarder output (sends to the indexer)
