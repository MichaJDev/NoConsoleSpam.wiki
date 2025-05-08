# Frequently Asked Questions

## General Questions

### What is NoConsoleSpam?

NoConsoleSpam is a Minecraft mod for the Fabric mod loader that reduces console spam by filtering out unnecessary or repetitive messages, making it easier to identify important information in your console logs.

### Does NoConsoleSpam work with Forge?

No, NoConsoleSpam is specifically designed for the Fabric mod loader. There are currently no plans to port it to Forge.

### Which Minecraft versions are supported?

The current version of NoConsoleSpam supports Minecraft 1.21. For older Minecraft versions, check the [Releases](https://github.com/Prismm/NoConsoleSpam/releases) page for compatibility information.

### Does NoConsoleSpam work on both client and server?

Yes, NoConsoleSpam works on both client and server installations. On servers, it helps administrators focus on important log messages, while on clients it cleans up the development environment.

## Technical Questions

### How does NoConsoleSpam affect performance?

NoConsoleSpam has a minimal impact on performance. The filtering process is highly optimized and should not cause any noticeable lag or frame rate drops.

### Can NoConsoleSpam filter out mod-specific messages?

Yes, NoConsoleSpam can filter messages from specific mods. You can add custom filters for any mod by editing the configuration file.

### Will NoConsoleSpam filter out important error messages?

By default, NoConsoleSpam is configured to filter out common, non-critical spam while preserving important error messages. However, you can customize the filtering rules to suit your needs. If you're concerned about missing important messages, you can set `saveFilteredMessages` to `true` in the configuration to save all filtered messages to a log file.

### How do I restore default settings?

To restore default settings, delete the `config/NoConsoleSpam/config.json` file and restart Minecraft. A new configuration file with default settings will be generated.

## Troubleshooting

### NoConsoleSpam doesn't seem to be working

Check the following:
1. Verify that you have installed Fabric Loader correctly
2. Make sure the NoConsoleSpam JAR file is in your `mods` folder
3. Check that the mod is compatible with your Minecraft version
4. Look for any error messages related to NoConsoleSpam in the Minecraft logs
5. Ensure the `enabled` option is set to `true` in the configuration file

### Messages I want to see are being filtered

If NoConsoleSpam is filtering messages you want to see:
1. Open the configuration file (`config/NoConsoleSpam/config.json`)
2. Identify the filter that's catching these messages
3. Either disable that filter by setting `enabled` to `false` or modify the pattern to be more specific
4. Save the file and restart Minecraft

### Where can I find the filtered messages?

If you have `saveFilteredMessages` set to `true` in the configuration, filtered messages will be saved to the log file specified by `logFilePath` (default: `logs/filtered_messages.log`).

## Support and Contribution

### I found a bug, where do I report it?

Bug reports can be submitted on the [GitHub Issues page](https://github.com/Prismm/NoConsoleSpam/issues). Please provide as much detail as possible, including your Minecraft version, Fabric Loader version, and steps to reproduce the issue.

### How can I contribute to NoConsoleSpam?

Contributions are welcome! Check out the [Contributing](Contributing) page for information on how to contribute to the project.