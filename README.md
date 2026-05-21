# Mikrotik-Scripts

A collection of RouterOS scripts for MikroTik devices.

## Scripts

### `isp-failover-script.rsc`

Monitors one or more WAN interfaces by pinging external hosts through each interface, and enables/disables the corresponding routing rules when an interface goes down or comes back up. Useful for multi-WAN / ISP failover setups where routing-rule-based policy routing decides which uplink is in use.

#### How it works

For each configured interface, the script:

1. Pings every host in `arrHostsToPing` through that interface.
2. Aggregates the ping results into a single success percentage.
3. Increments a fail counter on poor results, or decrements it (then increments a success counter) on good results.
4. Marks the interface `DOWN` once the fail counter reaches `numFailLimit`, or `UP` once the success counter reaches `numSucLimit`.
5. On a status transition, runs `strActionOnDown` / `strActionOnUp` with `%interface%` substituted for the interface name.

State (`strStatus<iface>`, `numFailCount<iface>`, `numSucCount<iface>`) is persisted in `/system script environment` so the counters survive between runs.

The default actions assume each WAN has a routing rule whose comment matches the interface name:

```
/routing/rule/disable [find where comment=<interface>]
/routing/rule/enable  [find where comment=<interface>]
```

#### Configuration

Edit the variables at the top of the script:

| Variable | Purpose |
| --- | --- |
| `strScriptName` | Name this script is saved as under `/system scripts`. Used to prevent overlapping runs. |
| `vInterface` | Single interface name or tuple of interface names to monitor. |
| `strActionOnDown` / `strActionOnUp` | Command run on a DOWN/UP transition. `%interface%` is replaced with the interface name. |
| `numFailLimit` | Consecutive failures required before marking an interface DOWN. |
| `numSucLimit` | Consecutive successes required before marking an interface UP. |
| `arrHostsToPing` | Hosts pinged through each interface. |
| `numPingCount` | Pings sent to each host per check. |
| `numSucPerc` | Minimum percentage of successful pings (across all hosts) for the check to count as a success. |

#### Installation

1. Copy the script into the router:

   ```
   /system script add name=Check-Net source=[/file get [/file find name=isp-failover-script.rsc] contents]
   ```

   Or paste the contents into a new script via WinBox / WebFig under **System → Scripts**.

2. Ensure `strScriptName` matches the script name you used.

3. Create a scheduler entry to run it periodically:

   ```
   /system scheduler add name=Check-Net interval=30s on-event="/system script run Check-Net"
   ```

4. Add a routing rule per WAN, with a comment matching the interface name, so the default `enable`/`disable` actions take effect.

## Requirements

- MikroTik RouterOS (tested with the modern `/routing/rule` path — RouterOS 7.x).
