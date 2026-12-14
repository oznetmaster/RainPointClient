# RainPointClient 1.3.0

`RainPointTimerStatus.BatteryCondition` exposes the timer's reported battery severity. Battery code 3 is `TooLowToOperate` and now returns `true` through `IsBatteryLow`. The raw flag remains available, and absent or unknown flags yield a nullable result.

This release targets .NET 10 and .NET Framework 4.7.2, updates the .NET Framework System.Text.Json dependency to 10.0.16 and includes matching portable symbols. The critical-battery regression uses a protocol fixture.

1,400 offline tests passed per framework and configuration in Debug and Release. Eleven focused regressions passed on Crestron processor Mono. [Validation record](https://github.com/oznetmaster/RainPointClient/blob/v1.3.0/release-validation/v1.3.0.json)
