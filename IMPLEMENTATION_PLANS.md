# Implementation Plans

## Notification Permission

Goal: make foreground-service notifications work cleanly on Android 13+ and clear the lint failure.

### Plan

1. Add `android.permission.POST_NOTIFICATIONS` to [app/src/main/AndroidManifest.xml](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/AndroidManifest.xml#L4).
2. In [app/src/main/java/io/proxyt/hotspot/MainActivity.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/MainActivity.kt#L44), add a runtime permission request flow for API 33+.
3. Gate service start on notification permission state:
   - If granted, start normally.
   - If denied, show a blocking explanation because the app depends on foreground notifications.
4. In [app/src/main/java/io/proxyt/hotspot/ProxyService.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/ProxyService.kt#L190), avoid calling `notify` when permission is missing, or degrade gracefully.
5. Add user-visible status text for “notifications required” so failure is not silent.

### Notes

- Starting a foreground service without reliable notification posting is a bad failure mode.
- This should be treated as a required permission, not optional polish.

### Validation

- `:app:lintDebug` passes.
- Fresh install on Android 13+ requests permission before first start.
- Deny path is understandable and recoverable.

## Input Validation

Goal: fail fast in the UI instead of letting bad config reach the Go binary.

### Plan

1. Introduce a validation layer around `ProxyConfig`, likely in [app/src/main/java/io/proxyt/hotspot/MainActivity.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/MainActivity.kt#L126) or a small new validator file.
2. Validate port:
   - integer
   - range `1..65535`
   - optionally reserve against known-bad values if needed
3. Validate advertised base URL:
   - optional field allowed
   - if present, must parse as `http` or `https`
   - must include host
   - if hotspot/local mode is intended, warn on non-private IP or public hostname
4. Surface validation inline on the relevant controls instead of only with `Toast`.
5. Keep service-side defensive parsing in [app/src/main/java/io/proxyt/hotspot/ProxyService.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/ProxyService.kt#L164), but make UI validation the primary path.
6. Add normalization:
   - trim whitespace
   - strip trailing slash
   - canonicalize generated local URLs

### Notes

- The UI should own user input quality.
- The service should still reject bad values in case config arrives externally later.

### Validation

- Invalid port/base URL never starts the service.
- Valid normalized values are persisted and reused.

## Service State Robustness

Goal: make service/process state survive restarts better and stop lying about actual runtime state.

### Plan

1. Separate “desired state” from “observed state” in [app/src/main/java/io/proxyt/hotspot/ProxyPreferences.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/ProxyPreferences.kt#L19):
   - desired: user wants proxy running
   - observed: running, stopped, failed, starting
2. Replace ad hoc booleans with a small explicit state model:
   - `Idle`
   - `Starting`
   - `Running`
   - `Stopping`
   - `Failed`
3. On app launch and service start, reconcile stored state with reality instead of assuming `SharedPreferences` is accurate.
4. Stop wiping logs on every start in [app/src/main/java/io/proxyt/hotspot/ProxyService.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/ProxyService.kt#L54). Rotate or append instead.
5. Improve process lifecycle handling:
   - track start timestamp
   - track last successful start
   - track last failure reason
6. Consider using a bound/local observable state source instead of polling and broadcasts alone.
7. If the process exits unexpectedly, persist enough metadata for the activity to explain what happened after restart.

### Notes

- `START_STICKY` alone is not enough if status persistence is weak.
- The current in-memory `process` handle is fine for one process lifetime, but not for crash recovery or UI truthfulness.

### Validation

- Force-stop, process crash, and app reopen all show sane state.
- Logs and failure reason survive restart.

## Hotspot IP Handling

Goal: avoid guessing wrong on vendor-specific interfaces and make the chosen control URL explicit.

### Plan

1. Replace single-value detection in [app/src/main/java/io/proxyt/hotspot/HotspotAddressDetector.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/HotspotAddressDetector.kt#L6) with a richer result model:
   - interface name
   - IP address
   - heuristic score
   - whether it looks hotspot-like, Wi-Fi, USB tethering, or generic LAN
2. Show all candidate private IPv4 addresses in the UI instead of only one inferred choice.
3. Let the user select a candidate or keep manual entry.
4. In [app/src/main/java/io/proxyt/hotspot/MainActivity.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/MainActivity.kt#L145), surface the final effective URL more prominently than the raw detected address.
5. Consider validating the chosen host against current local interfaces before start.
6. Optionally add a “copy control URL” action.

### Notes

- Interface-name heuristics are acceptable as ranking, not as truth.
- This is especially important across Samsung, Motorola, Pixel, and OEM variants.

### Validation

- Devices with multiple private interfaces show multiple choices.
- User can intentionally choose the correct hotspot-facing address.

## UI Error Reporting

Goal: make failures understandable without requiring the user to inspect raw logs.

### Plan

1. Add a visible error/status panel in [app/src/main/res/layout/activity_main.xml](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/res/layout/activity_main.xml) for:
   - current state
   - last failure
   - last exit code
   - next recommended action
2. Expand `ProxyStatus` in [app/src/main/java/io/proxyt/hotspot/ProxyPreferences.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/ProxyPreferences.kt#L12) to carry structured error info, not just one message string.
3. In [app/src/main/java/io/proxyt/hotspot/ProxyService.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/ProxyService.kt#L133), classify startup failures:
   - missing binary
   - invalid config
   - bind failure or port in use
   - proxy exit code
   - permission issue
4. Render these categories differently in [app/src/main/java/io/proxyt/hotspot/MainActivity.kt](/Users/arthurdzieniszewski/Documents/workspaces/hotspot-tailscale-proxy/app/src/main/java/io/proxyt/hotspot/MainActivity.kt#L145), with concise plain-English guidance.
5. Keep logs as a secondary diagnostic tool, not the primary UX.
6. Add a “copy last error” button if troubleshooting is expected.

### Notes

- A single free-form status string is too weak once multiple failure modes exist.
- Structured error reporting will also help future testing.

### Validation

- Common failures can be diagnosed from the main screen alone.
- User can distinguish “bad config”, “permission missing”, and “proxy crashed”.

## Suggested Order

1. Notification permission handling
2. Input validation
3. UI error reporting
4. Service state robustness
5. Hotspot IP handling

That order fixes correctness first, then observability, then resilience and UX.
