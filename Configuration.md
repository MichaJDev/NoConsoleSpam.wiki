# Configuration

NoConsoleSpam can be configured to suit your specific needs. This page explains the configuration options available.

## Configuration File

After running Minecraft with NoConsoleSpam installed at least once, a configuration file will be generated at:

```
config/NoConsoleSpam/config.json
```

## Configuration Options

The configuration file uses JSON format and includes the following options:

```json
{
  "enabled": true,
  "filters": [
    {
      "pattern": "Exception loading screen",
      "enabled": true
    },
    {
      "pattern": "Failed to load model",
      "enabled": true
    },
    {
      "pattern": "Unknown item",
      "enabled": true
    },
    {
      "pattern": "Could not load",
      "enabled": true
    },
    {
      "pattern": "Connection lost",
      "enabled": false
    }
  ],
  "filterMode": "PATTERN_MATCH",
  "logFilePath": "logs/filtered_messages.log",
  "saveFilteredMessages": true,
  "displayNotification": true
}
```

### Option Descriptions

| Option | Description | Default Value |
|--------|-------------|---------------|
| `enabled` | Master switch to enable/disable the mod | `true` |
| `filters` | Array of filter patterns to match against console messages | (see above) |
| `filterMode` | Filtering mode: `PATTERN_MATCH`, `REGEX`, or `EXACT_MATCH` | `PATTERN_MATCH` |
| `logFilePath` | Path to save filtered messages (if enabled) | `logs/filtered_messages.log` |
| `saveFilteredMessages` | Whether to save filtered messages to a log file | `true` |
| `displayNotification` | Show notification when messages are filtered | `true` |

## Filter Patterns

Each filter in the `filters` array has the following properties:

| Property | Description | 
|----------|-------------|
| `pattern` | The text pattern to match against console messages |
| `enabled` | Whether this specific filter is enabled |

## Adding Custom Filters

To add a custom filter:

1. Open `config.json` in a text editor
2. Add a new entry to the `filters` array with your custom pattern
3. Save the file
4. Restart Minecraft

Example of adding a custom filter:

```json
{
  "pattern": "Your custom pattern here",
  "enabled": true
}
```

## Filter Modes

NoConsoleSpam supports different filtering modes:

- **PATTERN_MATCH**: Filters messages containing the specified pattern (case-insensitive)
- **REGEX**: Treats patterns as regular expressions for more advanced filtering
- **EXACT_MATCH**: Only filters messages that exactly match the pattern (case-sensitive)

To change the filter mode, modify the `filterMode` value in the configuration file.