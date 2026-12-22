# RainPointClient 1.3.1

Polling-only monitoring (`EnablePush = false`) periodically renews the hub's cloud status subscription independently of REST reads. This addresses the cloud ceasing to refresh its status cache after prolonged absence of a subscription. Renewal honors the reported expiry, uses a bounded fallback if it is omitted, and retries temporary registration failures without stopping the polling worker. A monitor using MQTT continues to maintain its existing subscription lifecycle.

This is a compatibility fix for .NET 10 and .NET Framework 4.7.2. It adds no new device commands or runtime dependencies.

1,401 offline library tests and 87 desktop tests passed per framework and configuration in Debug and Release. Eighteen monitor regressions passed on processor Mono. A full 60-minute live polling-only run completed eight successful status registrations and 60 successful REST polls with zero request failures. The timer remained idle and its reported change timestamp stayed constant, so the observation verifies polling and subscription renewal without a physical state-transition claim. [Validation record](https://github.com/oznetmaster/RainPointClient/blob/v1.3.1/release-validation/v1.3.1.json)
