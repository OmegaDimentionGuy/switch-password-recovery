# PASSWORD RECOVERY — SWITCH
**THEORY • PRACTICE • CHECKLIST • SCHEMATIC • TABLES**

---

> **GOAL:** regain administrative access when local passwords are lost by booting the device so it does not load saved configuration, then restore configuration and set new passwords.

---

## KEY CONCEPTS
- **ROMMON / BOOT PROM:** low-level boot environment used to change boot behavior.
- **STARTUP-CONFIG / FLASH FILE:** saved configuration file that contains users, passwords, VLANs, routing, etc. Common filenames: `startup-config`, `config.text`.
- **IGNORING THE CONFIG:** rename or move config file or change config-register to ignore startup-config (model-dependent).
- **RESTORING CONFIG:** after booting with no config, copy saved config into running-config, update passwords, then save.
- **VARIATION WARNING:** commands and filenames differ by vendor/model — consult model docs.

---

## GENERAL STEP-BY-STEP (PRACTICAL)
1. **PREPARE:** console cable, power, document current state (photo console).
2. **ENTER ROMMON / BOOT PROM:** vendor-specific method (e.g., hold `MODE` on many Catalyst switches).
3. **IDENTIFY CONFIG FILE:** `dir flash:` or equivalent to find `config.text` or `startup-config`.
4. **RENAME OR MOVE CONFIG:** rename so it won't load (e.g., `rename flash:config.text flash:config.text.old`).
5. **BOOT DEVICE:** `boot` — device starts with NO CONFIG.
6. **RESTORE ORIGINAL FILE:** rename/restore file or copy into running-config.
7. **COPY CONFIG INTO RUNNING:** `copy startup-config running-config` or `copy flash:config.text running-config` (model-dependent).
8. **UPDATE PASSWORDS:** e.g., `enable secret NEWPASS`, `username admin secret NEWPASS`.
9. **SAVE:** `write memory` or `copy running-config startup-config`.
10. **CLEANUP & VERIFY:** reboot, test logins, verify services.

> **NOTE:** routers sometimes use `config-register 0x2142` to ignore startup-config; switch families often use a file-rename method.

---

## MODEL-SPECIFIC EXAMPLES

### Cisco Catalyst (2960/3650-style) — RENAMING `config.text`
