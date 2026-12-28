# Day 6: Linux and the path of a web request

## The case: why did orders fail?
- Failed requests, how many: 6
- Page that failed: orders
- First failure, time: 10:14
- Last failure, time: 10:21
- Cause, from error.log: No space left on device.
- So that it doesn't happen again, I would: Set an alert when storage reaches 80% and automatically delete old log files.

## Web request
- Slowest stage in my timing (DNS, TCP, TLS or answer): TLS
- What a listener can read with http but not with https: Passwords, Requested pages and website content.

## For my mentor
- The command I will use most, and why: grep, because it helps me find errors i n log files quickly.
- One question I still have: what is difference between TCP and TLS, and why do we need both in a web request?
