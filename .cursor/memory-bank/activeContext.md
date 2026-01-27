# Active Context

Current goal: commit/push the latest `World/` save to `origin/main`, then wipe/reprovision the VPS cleanly.

Constraints:
- VPS access must be performed by the user (this environment cannot SSH directly).
- Avoid committing large runtime artifacts (jars, libraries, caches, node_modules).


