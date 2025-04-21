# Commands and Permissions

ServerPulse provides two commands to manage the plugin and check its status. All commands are accessible through the main `/serverpulse` command.

## Commands

### Main Command
- `/serverpulse` - Base command for all plugin functionality
  - Alias: None
  - Permission: None required for base command
  - Usage: `/serverpulse <subcommand>`

### Subcommands

#### Status Command
- `/serverpulse status` - Check InfluxDB connection status
  - Permission: `serverpulse.status`
  - Description: Shows if the plugin is successfully connected to InfluxDB
  - Usage Example: `/serverpulse status`
  - Response:
    - Connected: "&7[&bServer&7Pulse] &7Connected to &bInfluxDB"
    - Not Connected: "&7[&bServer&7Pulse] &7Not connected to &bInfluxDB"

#### Reload Command
- `/serverpulse reload` - Reload plugin configuration
  - Permission: `serverpulse.reload`
  - Description: Reloads the config.yml file and reconnects to InfluxDB
  - Usage Example: `/serverpulse reload`
  - Response:
    - Success: "&7[&bServer&7Pulse] &7Configuration &breloaded"
    - Error: "&7[&bServer&7Pulse] &7Error &breloading"

## Permissions

### Command Permissions
- `serverpulse.status` - Allows checking InfluxDB connection status
  - Default: op
  - Recommended for: Staff members who need to monitor plugin status

- `serverpulse.reload` - Allows reloading the plugin configuration
  - Default: op
  - Recommended for: Administrators only

### Permission Examples

#### For LuckPerms
```yaml
/lp group admin permission set serverpulse.* true
/lp group mod permission set serverpulse.status true
```

#### For config.yml (Most Permission Plugins)
```yaml
groups:
  admin:
    permissions:
      - serverpulse.*
  moderator:
    permissions:
      - serverpulse.status
```

## Command Messages

All command messages can be customized in the config.yml file:

```yaml
messages:
  noPerms: "&7[&bServer&7Pulse] &7You don't have &bpermission"
  noArgs: "&7[&bServer&7Pulse] &7You need to specify a &bcommand"
  noCommand: "&7[&bServer&7Pulse] &7This command is not &bavailable"
  playerOnly: "&7[&bServer&7Pulse] &7This command can only be used by &bplayers"
  reloadConfig: "&7[&bServer&7Pulse] &7Configuration &breloaded"
  reloadConfigError: "&7[&bServer&7Pulse] &7Error &breloading"
  statusConnected: "&7[&bServer&7Pulse] &7Connected to &bInfluxDB"
  statusNotConnected: "&7[&bServer&7Pulse] &7Not connected to &bInfluxDB"
```

## Console Usage

All commands can be executed from both in-game and console. There are no player-only commands in ServerPulse.

## Related Pages
- installation
- configuration
- alerts

## Getting Help

If you encounter any issues with commands or permissions:
1. Check the Troubleshooting guide
2. Look for similar issues on GitHub
3. Ensure all commands are spelled correctly
4. Verify permissions are set correctly in your permissions plugin