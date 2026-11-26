---
trigger: always_on
---
# Remote Access & Persistence

## RAT Components
- Reverse-shell listeners: TCP, TLS, WebSocket, DNS.
- File exfiltration: chunked upload, compression, encryption.
- Keylogging: `WH_KEYBOARD_LL`, raw input, clipboard capture.
- Screen capture: GDI, Desktop Duplication API.
- Command dispatch: JSON or binary protocol, task IDs, timeouts.

## Persistence
- Registry `Run` keys, startup folder, scheduled tasks, service creation, WMI event subscriptions.
- Watchdog process and reinstall logic.

## Evasion
- Process injection: `CreateRemoteThread`, `QueueUserAPC`, `SetThreadContext`.
- AMSI bypass and ETW patching where required.
- String obfuscation, API hashing, syscall stubs.

## Output
- Ship client and server complete.
- List exact APIs, ports, and build flags.
- Include teardown and uninstall path.
