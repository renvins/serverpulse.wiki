# Alert System

ServerPulse includes a robust alert system that can notify you about important server events through Discord. This guide covers setting up and customizing alerts.

## Discord Integration Setup

### Creating a Discord Webhook
1. Open your Discord server settings
2. Navigate to "Integrations" → "Webhooks"
3. Click "Create Webhook"
4. Choose a name and channel for alerts
5. Copy the webhook URL

### Configuring Discord Integration
1. Open `infra/grafana/provisioning/alerting/discord_contact.yml`
2. Replace the example webhook URL with yours:
```yaml
apiVersion: 1
contactPoints:
  - orgId: 1
    name: Discord contact point
    receivers:
      - uid: deiz0m4w2afpcb
        type: discord
        settings:
          url: https://discord.com/api/webhooks/your-webhook  # Replace this
          message: '{{ template "discord.default.message" . }}'
          title: '{{ template "default.title" . }}'
```
3. Restart Docker containers to apply changes:
```bash
docker compose down
docker compose up -d
```

## Default Alert Rules

ServerPulse comes with pre-configured alerts:

### TPS Monitoring
```yaml
# From metrics.yml
condition: C
data:
  - refId: A
    datasourceUid: P5697886F9CA74929
    model:
      query: "from(bucket: \"metrics_db\")
        |> range(start: v.timeRangeStart)
        |> filter(fn: (r) => r._measurement == \"minecraft_stats\")
        |> filter(fn: (r) => r._field == \"tps_1m\")
        |> filter(fn: (r) => r.server == \"bed1\")"
```
- Triggers when TPS drops below 18
- Evaluates every 10 seconds
- Includes 5-minute historical context

## Customizing Alerts

### Alert Timing
Edit `infra/grafana/provisioning/alerting/contact_policy.yml`:
```yaml
apiVersion: 1
policies:
  - orgId: 1
    receiver: Discord contact point
    group_wait: 0s          # Initial wait before first alert
    group_interval: 30s     # Wait between alert groups
    repeat_interval: 3m     # Time before resending same alert
```

### Creating New Alert Rules

1. **Memory Usage Alert Example**:
```yaml
groups:
  - name: Memory Alerts
    rules:
      - title: High Memory Usage
        condition: when used_memory > 80% of committed_memory
        data:
          # InfluxDB query for memory metrics
          query: from(bucket: "metrics_db")
            |> filter(fn: (r) => r._field == "used_memory")
```

2. **Player Count Alert Example**:
```yaml
groups:
  - name: Player Alerts
    rules:
      - title: High Player Count
        condition: when players_online > 50
        data:
          # InfluxDB query for player count
          query: from(bucket: "metrics_db")
            |> filter(fn: (r) => r._field == "players_online")
```

## Alert Message Templates

You can customize alert message formatting:

### Default Template
```
Server: {{ $labels.server }}
Alert: {{ $labels.alertname }}
Details: {{ $values.B }}
```

### Custom Template Example
```
🚨 **SERVER ALERT**
Server: {{ $labels.server }}
Issue: {{ $labels.alertname }}
Value: {{ $values.B }}
Time: {{ $values.time }}
```

## Testing Alerts

1. Simulate low TPS:
   - Use a plugin or command to stress test the server
   - Wait for alert notification (should arrive within 30s)

2. Verify Discord Integration:
   - Check Discord channel for alert messages
   - Confirm formatting and content

## Best Practices

1. **Alert Thresholds**
   - Set realistic thresholds to avoid alert fatigue
   - Consider server patterns and peak times
   - Adjust based on historical data

2. **Alert Grouping**
   - Group related alerts to reduce noise
   - Use meaningful alert names
   - Include context in messages

3. **Maintenance**
   - Regularly review alert effectiveness
   - Update thresholds as needed
   - Clean up unused alerts

## Related Pages
- [[Installation](https://github.com/renvins/serverpulse/wiki/installation)](https://github.com/renvins/serverpulse/wiki/installation)
- [[Configuration](https://github.com/renvins/serverpulse/wiki/configuration)](https://github.com/renvins/serverpulse/wiki/configuration)
- [[Custom Dashboards](https://github.com/renvins/serverpulse/wiki/dashboards)](https://github.com/renvins/serverpulse/wiki/dashboards)
- [[Docker Infrastructure](https://github.com/renvins/serverpulse/wiki/docker)](https://github.com/renvins/serverpulse/wiki/docker)
- [[Metrics Reference](https://github.com/renvins/serverpulse/wiki/metrics)](https://github.com/renvins/serverpulse/wiki/metrics)
- [[Troubleshooting](https://github.com/renvins/serverpulse/wiki/troubleshooting)](https://github.com/renvins/serverpulse/wiki/troubleshooting)