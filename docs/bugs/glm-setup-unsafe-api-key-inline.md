# Bug: GLM Setup Shows --api-key Inline — Unsafe Key Entry Pattern

## Summary
When a user asks Spark for GLM/Z.AI provider setup, Spark
shows a command with the API key passed as a visible inline
argument: `spark providers add glm --api-key <your-key>`.
This teaches users an unsafe key entry pattern.

## Actual Behavior
Spark responded with:
spark providers add glm --api-key <your-key> --base-url https://open.bigmodel.cn/api/paas/v4

This shows the key as a visible command-line argument,
which exposes it in shell history, terminal logs, and
screenshots.

## Expected Behavior
Spark should never show --api-key <your-key> as the
first or primary option. The only safe patterns are:
1. Environment variable: export ZAI_API_KEY="***"
2. Interactive prompt: spark providers add glm
   (Spark asks for key securely without echoing)
3. Credentials file: ~/.spark/providers.toml

The unsafe --api-key inline pattern must be removed
entirely from all setup guidance.

## Impact
Critical security risk. Users following this guidance
will expose their API keys in shell history and logs,
risking key theft and unauthorized access.

## Fix
Remove --api-key <your-key> from all provider setup
examples. Lead with the interactive prompt or environment
variable method only.

## Team
Team name: K Lord Team
Members: klordafrica, caliphman, bettykonou
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #11
LLM used: Claude
