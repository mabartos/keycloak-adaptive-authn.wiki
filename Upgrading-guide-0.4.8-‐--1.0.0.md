## Upgrading from 0.4.x

Key breaking changes:

- `weight` renamed to `trust` across the API
- `Risk.Score.INTERMEDIATE` renamed to `Risk.Score.HIGH`
- Virtual Threads risk engine renamed to `"default"`
- Default SPI providers removed from `application.properties` — configuration is now realm-level
- Brute force detector no longer required — `LoginFailuresRiskEvaluator` uses the event store directly
- Attribute names now use hyphens
- Environment variable names updated
- AI evaluators removed (`AiTimeAccess`, `AiLoginFailures`, `AiDevice`) — replaced by local evaluators
- Default risk scoring algorithm is now Log-Odds — re-export and re-import realm or manually update `adaptive-engine-scoreAlgorithm` to `log-odds`