# Filtering Rules

NoConsoleSpam uses a set of rules to determine which console messages to filter out. This page explains how these rules work and how to customize them.

## Default Filtering Rules

By default, NoConsoleSpam filters out common console spam messages that are generally not useful for most users, including:

- Exception loading screen messages
- Failed model loading notices
- Unknown item/block warnings
- Resource loading failures
- Various timeout and connection messages

These default filters are designed to reduce noise while still allowing important error messages to show in the console.

## How Filtering Works

When a message is sent to the console, NoConsoleSpam intercepts it and checks it against all the enabled filters. If a match is found, the message is filtered according to your configuration settings (either suppressed completely or redirected to a log file).

## Filter Matching Methods

NoConsoleSpam supports three different methods for matching messages:

### Pattern Match (Default)

With `filterMode` set to `PATTERN_MATCH`, the mod will filter any message that contains the specified pattern. This is case-insensitive and looks for the pattern anywhere in the message.

For example, a filter with pattern `"Could not load"` will match messages like:
- "Could not load resource pack"
- "ERROR: Could not load model for item"
- "Server could not load chunk at coordinates"

### Regex Match

With `filterMode` set to `REGEX`, the patterns are treated as regular expressions, allowing for more complex filtering rules.

For example, a filter with pattern `"Failed to load [a-z]+ for .+\.json"` would match messages like:
- "Failed to load model for item/diamond_sword.json"
- "Failed to load texture for blocks/stone.json"

### Exact Match

With `filterMode` set to `EXACT_MATCH`, messages must exactly match the pattern, character for character, to be filtered.

This is useful when you want to filter a very specific message without affecting similar messages.

## Whitelisting Important Messages

If you find that NoConsoleSpam is filtering out messages that you actually want to see, you can either:

1. Disable the specific filter that's catching these messages
2. Modify the filter pattern to be more specific
3. Set `saveFilteredMessages` to `true` to ensure all filtered messages are still saved to a log file

## Advanced Filtering Strategies

### By Message Source

You can target messages from specific mods or systems by including identifying information in your patterns:

- `[ModName]` for messages from a specific mod
- `[Minecraft]` for vanilla Minecraft messages
- `[Server Thread]` for server-side messages

### By Message Type

Filter based on message types by matching their common prefixes:

- `ERROR:` for error messages
- `WARN:` for warning messages
- `INFO:` for informational messages

### Using Negative Lookaheads (Regex Mode)

In regex mode, you can use negative lookaheads to exclude certain patterns:

```
"pattern": "Failed to load (?!critical|important).*"
```

This would filter "Failed to load" messages except those containing "critical" or "important".