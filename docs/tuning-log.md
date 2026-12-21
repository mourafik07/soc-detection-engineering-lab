# Tuning log

Record every false positive found while running normal activity, and the change made. This is the evidence that the rules were tuned rather than just written.

| Date | Rule | False positive (what triggered it) | Root cause | Change made | Result |
|---|---|---|---|---|---|
| | 100100 | | | | |
| | 100101 | | | | |
| | 100132 | | | | |

## Common sources to check

- Windows Update and Defender running PowerShell with encoded commands
- Software installers that use `bitsadmin` or `certutil`
- Admin scripts launched hidden from Task Scheduler

## Tuning approach

1. Confirm the event is benign (parent process, signer, user, frequency).
2. Exclude on the narrowest stable field: parent image path or signed hash, not the whole command line.
3. Re-run the attack simulation to prove the rule still fires.
