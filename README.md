# F5OS rSeries by SNMP – Zabbix template

Zabbix 7.0 template for the **platform layer (F5OS-A)** of F5 rSeries appliances (tested on **r5600**).
It covers hardware, platform resources, license, tenants and physical interfaces.

The BIG-IP **tenant** that runs on top of F5OS is a separate host and should keep using a BIG-IP template
(for example the official *F5 Big-IP by SNMP*). On rSeries, the tenant cannot see fans, PSUs or physical ports, and the F5OS layer cannot see pools or virtual servers, so you need both hosts.

| Layer | Example | Template |
|---|---|---|
| F5OS platform (management IP of the appliance) | `192.0.2.10` | this template |
| BIG-IP tenant (management IP of the tenant) | `192.0.2.20` | F5 Big-IP by SNMP |

## What it monitors

| Area | Items |
|---|---|
| System | sysName, sysDescr (F5OS version), sysObjectID (model), uptime, SNMP availability |
| License | end date, days until end date (99999 = perpetual), service check date, platform ID, chassis serial |
| CPU / memory | per-component CPU utilization (1m / 5m), memory utilization / total / used |
| Disk | read / write rate (bytes/s) |
| Temperature | per-component current temperature, fan tray temperature |
| Fans | speed (rpm) of every fan column the device returns |
| PSU | input voltage, input / output power, temperature 1, fan 1 / 2 speed, serial |
| Inventory | component model / serial, firmware version / update status |
| Tenants | running state (desired), status (actual), image version, management IP, upgrade status |
| Interfaces (IF-MIB) | oper / admin status, type (LAG = 161), speed, bits in / out, errors, utilization in / out (%) |

## Host setup

1. Allow the Zabbix server/proxy in the F5OS SNMP configuration (allowed IPs + community / SNMPv3).
2. Create a host with an **SNMP interface** pointing at the F5OS management IP and link **F5OS rSeries by SNMP**.
3. **Untick "Use combined requests"** on the SNMP interface (see *Known F5OS behaviour* below).

## Macros

| Macro | Default | Description |
|---|---|---|
| `{$F5OS.CPU.UTIL.CRIT}` | 90 | CPU utilization threshold (%) |
| `{$F5OS.MEMORY.UTIL.MAX}` | 90 | Memory utilization threshold (%) |
| `{$F5OS.TEMP.WARN}` / `{$F5OS.TEMP.CRIT}` | 70 / 80 | Temperature thresholds (°C). Placeholder values – adjust to F5 specs. Context supported, e.g. `{$F5OS.TEMP.CRIT:"psu"}` |
| `{$F5OS.FAN.SPEED.MIN}` | 1 | Fan speed below this (rpm) = stopped |
| `{$F5OS.FAN.NAME.NOT_MATCHES}` | CHANGE_IF_NEEDED | Regex of fan columns to exclude from discovery |
| `{$F5OS.PSU.VOLTAGE.IN.MIN}` | 1 | PSU input voltage below this (V) = no input |
| `{$F5OS.LICENSE.DAYS.WARN}` / `{$F5OS.LICENSE.DAYS.CRIT}` | 30 / 7 | Days before license end date |
| `{$F5OS.TENANT.STATUS.OK}` | `^Running` | Regex for a healthy tenant status |
| `{$F5OS.TENANT.PHASE.OK}` | `^Running` | Regex for a healthy tenant instance phase (instance discovery is disabled by default) |
| `{$F5OS.IFCONTROL}` | 1 | 1 = alert on link down, 0 = no alert. Context supported, e.g. `{$F5OS.IFCONTROL:"1.0"}` |
| `{$F5OS.IF.ERRORS.WARN}` | 2 | Interface errors per second threshold |
| `{$F5OS.IF.NAME.MATCHES}` / `{$F5OS.IF.NAME.NOT_MATCHES}` | `.*` / CHANGE_IF_NEEDED | Interface name filters |
| `{$F5OS.IF.ADMIN.MATCHES}` | `^1$` | Only discover admin-up interfaces |
| `{$SNMP.TIMEOUT}` | 5m | No SNMP data alert period |

## Known F5OS behaviour (found on r5600)

The MIB files describe more objects than F5OS actually returns. These were found in production and the template already works around them:

| Symptom | Cause | Handling in this template |
|---|---|---|
| `Disk [...]: space utilization` → noSuchInstance | `diskPercentageUsed` is not implemented (walk is empty) | Item removed; read / write rates kept |
| `Tenant [...]: HA state` → noSuchInstance | `tenantHAState` is not implemented | Item removed; use the tenant's own *Failover status* |
| `Tenant [...]: status` → noSuchInstance, although `snmpwalk` returns `Running` | `tenantStateTable` only answers GETNEXT / walk, a direct GET of the instance fails | Status and running state are **dependent items** of a `walk[]` master item (`Tenant table walk`) |
| Some items randomly unsupported | A combined SNMP request that contains an unsupported OID makes F5OS reject other OIDs in the same request | Untick **Use combined requests** on the host interface |
| Interface names show a literal `({#IFALIAS})` | `ifAlias` is not returned | ifAlias removed from discovery and item names |
| `License: end date` → noSuchInstance | Perpetual license has no end date | Value set to `Perpetual`; days item returns 99999 |

Other notes:

- Temperatures use DISPLAY-HINT `d-1` (×0.1) and PSU values `d-3` (×0.001). Verify against `snmpwalk` on your device.
- `inlet-*` / `exhaust-*` fan columns belong to VELOS controllers and are usually not returned by rSeries. Columns that are not returned are not discovered.
- If an item shows noSuchInstance: walk the column (`walk[<column OID>]` in a test item). Empty walk = not implemented, disable it. Walk works but GET fails = use the walk + dependent item pattern above.

## MIB sources

OIDs were derived with `snmptranslate` from F5-PLATFORM-STATS-MIB (2024-04-18), F5-OS-SYSTEM-MIB (2024-04-26) and F5-OS-TENANT-MIB (2024-04-22).
Official MIBs can be downloaded from the F5OS web UI (*System Settings → File Utility → mibs*).

## Changelog

- **Current**
  - Interface items no longer use `{#IFALIAS}`
  - Interface utilization in / out (%) calculated items, rounded to 2 decimals
  - Disk space utilization removed (not implemented by F5OS)
  - Tenant HA state removed (not implemented by F5OS)
  - Tenant status / running state collected through a walk master item
  - License end date: perpetual license handled
  - Fan discovery name filter macro
  - Interfaces: only admin-up ports discovered by default
  - Tenant instance discovery disabled by default
  - Hardware sensors polled every 5m
