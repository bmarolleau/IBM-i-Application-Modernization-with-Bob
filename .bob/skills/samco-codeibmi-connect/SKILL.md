---
name: samco-codeibmi-connect
description: Use when the user wants to add, register, or configure a new IBM i connection for the SAMCO application in Code for IBM i (Bob IDE) on Windows or macOS - adds the connection definition and full connection settings block to the Bob IDE settings.json with the correct library list, lib1 custom variable, IFS shortcuts, and database browser for the target library.
---

# Add a SAMCO Connection to Code for IBM i (Bob IDE)

The Code for IBM i extension in **Bob IDE** stores all connections in the Bob user `settings.json`.
The location depends on the workstation OS:

| OS | Bob IDE settings.json |
|----|-----------------------|
| Windows | `C:\Users\<username>\AppData\Roaming\IBM Bob\User\settings.json` |
| macOS | `~/Library/Application Support/IBM Bob/User/settings.json` |
| Linux | `~/.config/IBM Bob/User/settings.json` |

**Not** in the standard VS Code `settings.json` (`...\Code\User\settings.json` on Windows,
`~/Library/Application Support/Code/User/settings.json` on macOS).
Writing to the wrong file is the most common error - always target the `IBM Bob` folder.

On macOS, confirm the folder exists before editing (the path contains a space, so quote it):

```bash
ls -la "$HOME/Library/Application Support/IBM Bob/User/settings.json"
```

If it is missing, locate it with
`find "$HOME/Library/Application Support" -maxdepth 3 -path "*Bob*" -name settings.json`.

## Step 1 — Gather Parameters

Use `ask_followup_question` for any missing values:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `CONN_NAME` | Display name in the connections panel | `2026-12-08 ITZ 158.175.161.164` |
| `IBMI_HOST` | IBM i IP or hostname | `158.175.161.164` |
| `IBMI_USER` | SSH username | `ITZUSER` |
| `SSH_KEY` | Full local path to the PEM file (forward slashes on Windows) | Windows: `C:/Users/<you>/Downloads/ssh_private_key (8).pem` - macOS: `~/Downloads/ssh_private_key (8).pem` |
| `TARGETLIB` | IBM i library the application is built in | `SAMCO1` |
| `LOCAL_USER` | Workstation username (Windows only, for the settings.json path) | `jdoe` |

## Step 2 — Read the Current Settings File

```
Windows: read_file  C:\Users\<LOCAL_USER>\AppData\Roaming\IBM Bob\User\settings.json
macOS:   read_file  /Users/<LOCAL_USER>/Library/Application Support/IBM Bob/User/settings.json
```

`read_file` and `apply_diff` need absolute paths, so expand `~` to `$HOME` (`echo $HOME`) on macOS.

Identify:
- The last entry in `code-for-ibmi.connections[]`
- The last entry in `code-for-ibmi.connectionSettings[]`

Both arrays must be extended — a connection entry without a matching settings entry will show up
in the panel but will have no library list, no IFS shortcuts, and no database browser configured.

## Step 3 — Add the Connection Entry

Append to the end of the `code-for-ibmi.connections` array. Use `apply_diff` targeting the closing
brace of the last existing connection entry:

```json
{
    "name": "<CONN_NAME>",
    "host": "<IBMI_HOST>",
    "port": 22,
    "username": "<IBMI_USER>",
    "privateKeyPath": "<SSH_KEY>",
    "passphrase": "",
    "enableMfa": false,
    "useSshAgent": false
}
```

The `name` field is the **unique key** — it must match exactly between `connections[]` and
`connectionSettings[]`. Use a name that includes the date and host so it stays unique across
multiple deployments (e.g. `"2026-12-08 ITZ 158.175.161.164"`).

## Step 4 — Add the Connection Settings Entry

Append to the end of `code-for-ibmi.connectionSettings[]`. Copy the full block below,
substituting `<CONN_NAME>` and `<TARGETLIB>`:

```json
{
    "name": "<CONN_NAME>",
    "enableSourceDates": true,
    "host": "",
    "objectFilters": [
        {
            "buttons": "SAVE",
            "name": "<TARGETLIB> objects",
            "filterType": "simple",
            "library": "<TARGETLIB>",
            "object": "*",
            "types": ["*ALL"],
            "member": "*",
            "memberType": "*",
            "memberText": "*",
            "memberCreated": "",
            "memberChanged": "",
            "protected": false
        }
    ],
    "libraryList": [
        "<TARGETLIB>",
        "QGPL",
        "QTEMP"
    ],
    "autoClearTempData": false,
    "customVariables": [
        {
            "name": "lib1",
            "value": "<TARGETLIB>"
        }
    ],
    "connectionProfiles": [],
    "ifsShortcuts": [
        "/home/<IBMI_USER>",
        "/home/<IBMI_USER>/IBM-i-Application-Modernization-with-Bob/SAMCO"
    ],
    "autoSortIFSShortcuts": false,
    "homeDirectory": "/home/<IBMI_USER>",
    "tempLibrary": "ILEDITOR",
    "tempDir": "~/.vscode/tmp",
    "sourceFileCCSID": "*FILE",
    "autoConvertIFSccsid": false,
    "hideCompileErrors": [],
    "sourceDateGutter": false,
    "encodingFor5250": "default",
    "terminalFor5250": "default",
    "setDeviceNameFor5250": false,
    "connectringStringFor5250": "+uninhibited localhost",
    "autoSaveBeforeAction": false,
    "showDescInLibList": false,
    "debugPort": "8005",
    "debugSepPort": "8008",
    "debugUpdateProductionFiles": false,
    "debugEnableDebugTracing": false,
    "debugIgnoreCertificateErrors": false,
    "readOnlyMode": false,
    "quickConnect": true,
    "defaultDeploymentMethod": "changed",
    "protectedPaths": [],
    "showHiddenFiles": true,
    "secureSQL": false,
    "keepActionSpooledFiles": false,
    "autoUpdateDirectoryPermissions": "always",
    "mapepireJavaVersion": "default",
    "mapepireUseServer": false,
    "mapepireServerPort": 8076,
    "mapepireAllowSelfCert": false,
    "ccsidConversionEnabled": false,
    "ccsidConvertFrom": "",
    "ccsidConvertTo": "",
    "sqlJobNaming": "sql",
    "statusBarColor": "",
    "databaseBrowserList": [
        "<TARGETLIB>"
    ]
}
```

**Key settings explained:**

| Field | Value | Why |
|-------|-------|-----|
| `libraryList` | `[TARGETLIB, QGPL, QTEMP]` | Required for programs in TARGETLIB to compile/run |
| `customVariables[lib1]` | `TARGETLIB` | `iproj.json` uses `&lib1` — must match the target library |
| `defaultDeploymentMethod` | `changed` | Only deploy changed IFS files, not the entire project |
| `ifsShortcuts[1]` | SAMCO subfolder | Adds the project IFS path to the IFS browser panel |
| `databaseBrowserList` | `[TARGETLIB]` | Shows TARGETLIB tables in the Db2 for i browser |

## Step 5 — Apply the Changes

Use `apply_diff` to insert the new entries — **do not rewrite the entire file**.

Target the closing brace `}` of the last existing connection entry in each array and change it to
`},` before inserting the new entry.

After editing, verify the JSON is still valid using `execute_command`.

PowerShell (Windows):
```powershell
Get-Content "C:\Users\<LOCAL_USER>\AppData\Roaming\IBM Bob\User\settings.json" |
  ConvertFrom-Json | Select-Object -ExpandProperty 'code-for-ibmi.connections' |
  Select-Object name, host
```

macOS / Linux (the settings file is JSONC and may hold comments, so use Python only as a check
and fall back to a visual review if it reports a comment error):
```bash
python3 - <<'EOF'
import json, os
p = os.path.expanduser("~/Library/Application Support/IBM Bob/User/settings.json")  # Linux: ~/.config/IBM Bob/User/settings.json
d = json.load(open(p))
for c in d["code-for-ibmi.connections"]:
    print(c["name"], c["host"])
EOF
```

The `privateKeyPath` value on macOS is written as `~/Downloads/ssh_private_key (8).pem` (the extension
expands `~`) or as the absolute `/Users/<LOCAL_USER>/Downloads/...` path. Run `chmod 600` on the key
file, otherwise the SSH connection from Bob IDE is refused.

## Step 6 - Reload Bob IDE

Instruct the user to reload the window (`Ctrl+Shift+P` on Windows, `Cmd+Shift+P` on macOS, then
"Reload Window"). The new connection `<CONN_NAME>` will appear in the IBM i Connections panel under
SERVERS.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Connection does not appear | File written to the `Code/User/settings.json` instead of `IBM Bob/User/settings.json` | Re-read the correct path for the OS and re-apply |
| SSH key rejected on macOS (`UNPROTECTED PRIVATE KEY FILE`) | Key mode is 644 | `chmod 600 "<SSH_KEY>"` |
| Connection appears but library list is empty | `connectionSettings` entry missing or `name` does not match exactly | Add/fix the `connectionSettings` entry with the identical `name` value |
| SSH key rejected | Path uses backslashes or contains spaces not quoted | Use forward slashes; the path is passed through JSON so no extra quoting needed |
| `lib1` not resolved at build time | `customVariables` block absent or key spelled differently | Key must be `lib1` (lowercase) to match `&lib1` in `iproj.json` |
