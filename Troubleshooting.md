# Troubleshooting

This page provides solutions to common issues you might encounter with NoConsoleSpam.

## Installation Issues

### Mod Not Loading

If NoConsoleSpam isn't loading:

1. **Verify Fabric Installation**:
   - Ensure you have installed Fabric Loader correctly
   - Confirm you're using Fabric Loader 0.15.10 or newer
   - Check that you're launching the game with the Fabric profile

2. **Check Mod Compatibility**:
   - Verify that you're using NoConsoleSpam with Minecraft 1.21
   - If using an older Minecraft version, download the appropriate version of NoConsoleSpam

3. **Inspect Logs**:
   - Check the Minecraft launcher logs for errors
   - Look for messages indicating why the mod failed to load

4. **Mod File Placement**:
   - Ensure the NoConsoleSpam JAR file is in the correct `mods` folder
   - Verify the JAR file isn't corrupted by downloading it again

### Conflicts with Other Mods

If NoConsoleSpam conflicts with other mods:

1. **Identify the Conflict**:
   - Disable mods one by one to find which one conflicts with NoConsoleSpam
   - Check the logs for specific error messages related to mod conflicts

2. **Update Mods**:
   - Ensure all your mods are updated to the latest versions
   - Some conflicts can be resolved by updating either NoConsoleSpam or the conflicting mod

3. **Report the Issue**:
   - If you can't resolve the conflict, report it on the [GitHub Issues page](https://github.com/Prismm/NoConsoleSpam/issues) with details about the conflicting mod

## Configuration Issues

### Configuration File Not Generated

If the configuration file is not being generated:

1. **Run the Game**:
   - Launch Minecraft with NoConsoleSpam installed at least once
   - The config file should be generated on first run

2. **Check Permissions**:
   - Ensure Minecraft has write permissions to the config directory
   - Try running Minecraft with administrator privileges if on Windows

3. **Manual Creation**:
   - Create the config directory manually: `config/NoConsoleSpam/`
   - Create a basic config file using the example in the [Configuration](Configuration) page

### Changes to Configuration Not Applied

If changes to the configuration aren't being applied:

1. **Save Format**:
   - Ensure your JSON syntax is correct
   - Check for missing commas or brackets

2. **Game Restart**:
   - Remember to restart Minecraft after changing the configuration
   - Changes are only loaded when the game starts

3. **Reset Configuration**:
   - If all else fails, delete the config file and let it regenerate with default settings

## Filtering Issues

### Too Many Messages Filtered

If too many important messages are being filtered:

1. **Check Filter Patterns**:
   - Review your filter patterns in `config.json`
   - Make patterns more specific to target only unwanted messages

2. **Disable Specific Filters**:
   - Set `enabled` to `false` for filters that are catching important messages

3. **Change Filter Mode**:
   - Try using `EXACT_MATCH` mode for more precise filtering

### Not Enough Messages Filtered

If console spam continues despite NoConsoleSpam:

1. **Enable All Default Filters**:
   - Ensure all default filters have `enabled` set to `true`

2. **Add Custom Filters**:
   - Identify common spam messages in your console
   - Add new filter patterns to target these specific messages

3. **Use Broader Patterns**:
   - Try more general patterns to catch variants of spam messages
   - Switch to `PATTERN_MATCH` mode if using `EXACT_MATCH`

## Performance Issues

### Game Lag When Filtering Messages

If you experience lag when messages are filtered:

1. **Reduce Filter Complexity**:
   - Simplify regex patterns if using `REGEX` mode
   - Use `PATTERN_MATCH` or `EXACT_MATCH` for better performance

2. **Limit Active Filters**:
   - Disable filters you don't need
   - Keep only the most essential filters enabled

3. **Disable Log File Writing**:
   - Set `saveFilteredMessages` to `false` to avoid file I/O overhead

## Getting Further Help

If you're still experiencing issues:

1. **Check the FAQ**:
   - Many common questions are answered in the [FAQ](FAQ) page

2. **Join the Community**:
   - Ask for help in Minecraft modding communities or forums
   - Other users may have encountered and solved similar issues

3. **GitHub Issues**:
   - Submit a detailed bug report on the [GitHub Issues page](https://github.com/Prismm/NoConsoleSpam/issues)
   - Include your Minecraft version, Fabric version, and complete logs