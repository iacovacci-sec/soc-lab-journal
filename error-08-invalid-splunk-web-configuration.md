# Error 08 – Invalid Splunk Web Configuration

## Context (what I was doing)

While migrating Splunk Enterprise from a legacy SysV init script to a native systemd service running under a dedicated non-root account, I discovered a configuration warning during service startup.

Although Splunk successfully started, I investigated the warning before proceeding with the planned software upgrade.

Related documentation: [Step 20 – Splunk Least Privilege and systemd](step-20-splunk-least-privilege-systemd.md)

## Error Message

I observed the following warning while reviewing the service status.

```bash
systemctl status Splunkd.service --no-pager
```

```text
Invalid key in stanza [settings]
```

Splunk remained active and operational despite the configuration warning.

![Splunk startup configuration warning](Step-20/06-system-least-privilege-configuration.png)

## Root Cause

I retrieved the complete error message from the systemd journal and independently validated the Splunk configuration using `btool`.

```bash
sudo journalctl -u Splunkd.service -b --no-pager -l \
| grep -i 'invalid key'
```

```bash
sudo -u splunk /opt/splunk/bin/splunk btool check 2>&1 | head -50
```

Both commands identified the same configuration error.

```text
Invalid key in stanza [settings] in /opt/splunk/etc/system/local/web.conf,
line 4: serverName (value: 0.0.0.0).
```

![Invalid configuration diagnosis](Error-08/02-invalid-directive-investigation.png)

The following unsupported configuration entry was present in `web.conf`.

```ini
[settings]
serverName = 0.0.0.0
```

Splunk did not recognize `serverName` as a valid configuration key within the `[settings]` stanza of `web.conf`.

The warning originated from the existing Splunk Web configuration and was discovered during the systemd migration.

## Fix Applied

1. **Backed up the original configuration file.**

   I preserved the original configuration and its file attributes before making changes.

   ```bash
   CONF="/opt/splunk/etc/system/local/web.conf"

   sudo cp -a "$CONF" \
   /root/splunk-pre-upgrade/web.conf.original
   ```

2. **Removed the invalid configuration entry.**

   I used the dedicated Splunk service account to remove the offending line while preserving the remaining configuration.

   ```bash
   sudo -u splunk sed -i \
   '/^serverName = 0\.0\.0\.0$/d' "$CONF"
   ```

3. **Validated the corrected configuration.**

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk btool check
   ```

   The command returned no configuration errors.

4. **Verified HTTPS settings and file ownership.**

   ```bash
   sudo grep -E '^(enableSplunkWebSSL|httpport|serverName)' "$CONF"

   ls -l "$CONF"
   ```

   The remaining relevant configuration settings were:

   ```ini
   enableSplunkWebSSL = true
   httpport = 8000
   ```

   ![Corrected Splunk Web configuration and validation](Error-08/03-web-configuration-remdiation.png)

## Result

| Validation Check | Result |
|---|---|
| Original configuration backed up | Passed |
| Invalid configuration entry removed | Passed |
| Splunk btool configuration validation | Passed |
| HTTPS configuration preserved | Passed |
| Splunk Web port 8000 preserved | Passed |
| File ownership | splunk:splunk |
| File permissions | 600 |

The invalid configuration entry was successfully removed, and Splunk's configuration validation completed without errors.

## Lesson Learned

A successfully running service can still contain configuration errors.

This incident reinforced the importance of reviewing startup logs, investigating configuration warnings, and using application-specific validation tools before performing software upgrades.

I also reinforced the practice of backing up configuration files before modification and verifying that security settings and file ownership remain intact after remediation.
