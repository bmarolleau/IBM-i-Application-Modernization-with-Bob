---
name: samco-deploy
description: Use when the user wants to deploy, install, or build the SAMCO application on a new IBM i server or into a new library (e.g. SAMCO, SAMCO1, SAMCO2) from a Windows or macOS workstation - covers PASE environment setup, source upload via scp, QSYS member deployment, Tobi build (3 passes), SQL data population, and Code for IBM i connection registration.
---

# SAMCO Full Deployment

Deploy the SAMCO application from this workspace to any IBM i server and target library. All steps
run from the developer workstation using `ssh` and `scp`. Scripts are always written on the IBM i via
stdin piping to avoid CRLF issues.

## Step 0 - Detect the Workstation OS

Every command below is given twice. Pick the block that matches the workstation:

| Workstation | Shell | Block to use | Notes |
|-------------|-------|--------------|-------|
| Windows | PowerShell | **PowerShell** | `ssh`/`scp` come with Windows OpenSSH |
| macOS (Intel or Apple Silicon) | zsh or bash | **macOS / Linux** | `ssh`, `scp`, `rsync` are built in |
| Linux | bash | **macOS / Linux** | Same commands as macOS |

Detect it with `execute_command`:

```powershell
# PowerShell (Windows)
$PSVersionTable.Platform; [System.Environment]::OSVersion.Platform
```
```bash
# macOS / Linux
uname -s     # Darwin = macOS, Linux = Linux
```

macOS specifics to remember:

- **SSH key permissions are enforced.** OpenSSH on macOS refuses a key readable by others
  (`WARNING: UNPROTECTED PRIVATE KEY FILE!`). Run `chmod 600 "<SSH_KEY>"` once after downloading it.
  Keys downloaded to `~/Downloads` usually have mode 644.
- Use `~/Downloads/ssh_private_key (8).pem` style paths. Always quote them (they contain spaces and
  parentheses).
- Run commands from the repository root (the folder that contains `SAMCO/` and `setup/`).
- `.DS_Store` files exist in the tree. The deploy script skips invalid member names, so they are
  harmless, but `rsync` with `--exclude .DS_Store` keeps the IFS clean.
- Nothing else changes on the IBM i side. PASE, Tobi and `RUNSQLSTM` behave identically.

## Step 1 - Gather Parameters

Use `ask_followup_question` to collect any missing values:

| Variable | Description | Example |
|----------|-------------|---------|
| `TARGETLIB` | IBM i library to build into | `SAMCO1` |
| `IBMI_HOST` | IBM i IP or hostname | `158.175.161.164` |
| `IBMI_USER` | SSH user | `ITZUSER` |
| `SSH_KEY` | Full local path to PEM key | Windows: `C:\Users\<you>\Downloads\ssh_private_key (8).pem` - macOS: `~/Downloads/ssh_private_key (8).pem` |

Derive:
- `IFS_BASE = /home/${IBMI_USER}/IBM-i-Application-Modernization-with-Bob`
- `CONN_NAME = "<YYYY-MM-DD> ITZ <IBMI_HOST>"`  (name shown in Code for IBM i panel)

**Never assume the target library is `SAMCO`** - always confirm with the user. `SAMCO1`, `SAMCO2`,
etc. are independent copies of the application for separate practitioners.

Define the variables once per session.

PowerShell:
```powershell
$sshKey    = "<SSH_KEY>"
$ibmiHost  = "<IBMI_HOST>"
$ibmiUser  = "<IBMI_USER>"
$targetLib = "<TARGETLIB>"
$ifsBase   = "/home/$ibmiUser/IBM-i-Application-Modernization-with-Bob"
```

macOS / Linux:
```bash
SSH_KEY="<SSH_KEY>"          # e.g. "$HOME/Downloads/ssh_private_key (8).pem"
IBMI_HOST="<IBMI_HOST>"
IBMI_USER="<IBMI_USER>"
TARGETLIB="<TARGETLIB>"
IFS_BASE="/home/${IBMI_USER}/IBM-i-Application-Modernization-with-Bob"
SSH_OPTS=(-i "$SSH_KEY" -o StrictHostKeyChecking=no)
chmod 600 "$SSH_KEY"         # required on macOS/Linux
```

## Step 2 - PASE Environment (once per server)

Check if `.bashrc` already exists before uploading. Skip this whole step if `.profile` already
symlinks to `.bashrc` and the packages are already installed.

PowerShell:
```powershell
# 2a. Upload .bashrc
scp -i $sshKey -o StrictHostKeyChecking=no `
  "setup\.bashrc" `
  "${ibmiUser}@${ibmiHost}:/home/${ibmiUser}/.bashrc"

# 2b. Create ~/.profile -> ~/.bashrc symlink
ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
  "/QOpenSys/pkgs/bin/bash -c 'ln -sf /home/${ibmiUser}/.bashrc /home/${ibmiUser}/.profile && ls -la /home/${ibmiUser}/.profile'"

# 2c. Install PASE packages
ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
  "/QOpenSys/pkgs/bin/yum install -y git tn5250 service-commander mapepire-server rsync ibmichroot nano tobi python39 2>&1"
```

macOS / Linux:
```bash
# 2a. Upload .bashrc
scp "${SSH_OPTS[@]}" setup/.bashrc "${IBMI_USER}@${IBMI_HOST}:/home/${IBMI_USER}/.bashrc"

# 2b. Create ~/.profile -> ~/.bashrc symlink
ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" \
  "/QOpenSys/pkgs/bin/bash -c 'ln -sf /home/${IBMI_USER}/.bashrc /home/${IBMI_USER}/.profile && ls -la /home/${IBMI_USER}/.profile'"

# 2c. Install PASE packages
ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" \
  "/QOpenSys/pkgs/bin/yum install -y git tn5250 service-commander mapepire-server rsync ibmichroot nano tobi python39 2>&1"
```

If the `setup/.bashrc` file does not exist locally, create it first:

```
# PS1: Shell prompt format
PS1="\e[1;34m[\u@\h \W]\$ \e[m"
export PS1
# PATH: All PASE binaries are in /QOpenSys/pkgs/bin
PATH=/QOpenSys/pkgs/bin:$PATH
export PATH
# LANG: some tools (for example: tmux) need UTF-8 charset
LANG=EN_US.UTF-8
export LANG
```

## Step 3 - Upload Source to IFS

Create the target directories, then upload SAMCO source and setup scripts.

PowerShell (`rsync` is not available on Windows by default - use `scp -r`):
```powershell
ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
  "/QOpenSys/pkgs/bin/bash -c 'mkdir -p $ifsBase/SAMCO $ifsBase/setup && echo Dirs ready'"

scp -i $sshKey -o StrictHostKeyChecking=no -r "SAMCO\." "${ibmiUser}@${ibmiHost}:$ifsBase/SAMCO/"
scp -i $sshKey -o StrictHostKeyChecking=no -r "setup\." "${ibmiUser}@${ibmiHost}:$ifsBase/setup/"
```

macOS / Linux (`scp -r` works too; `rsync` is faster on redeployments because it only sends changes,
and requires `rsync` on the IBM i, installed in Step 2c):
```bash
ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" \
  "/QOpenSys/pkgs/bin/bash -c 'mkdir -p ${IFS_BASE}/SAMCO ${IFS_BASE}/setup && echo Dirs ready'"

# Option A - scp (always works)
scp "${SSH_OPTS[@]}" -r SAMCO/. "${IBMI_USER}@${IBMI_HOST}:${IFS_BASE}/SAMCO/"
scp "${SSH_OPTS[@]}" -r setup/. "${IBMI_USER}@${IBMI_HOST}:${IFS_BASE}/setup/"

# Option B - rsync (incremental; excludes macOS and secret files)
rsync -avz --exclude .DS_Store --exclude '*.pem' --exclude .git \
  -e "ssh -i '$SSH_KEY' -o StrictHostKeyChecking=no" \
  --rsync-path=/QOpenSys/pkgs/bin/rsync \
  SAMCO/ "${IBMI_USER}@${IBMI_HOST}:${IFS_BASE}/SAMCO/"
rsync -avz --exclude .DS_Store \
  -e "ssh -i '$SSH_KEY' -o StrictHostKeyChecking=no" \
  --rsync-path=/QOpenSys/pkgs/bin/rsync \
  setup/ "${IBMI_USER}@${IBMI_HOST}:${IFS_BASE}/setup/"
```

> Do not upload `*.pem` keys to the IBM i. `scp -r SAMCO/.` copies everything in the folder, so remove
> stray key files from `SAMCO/` first, or use the rsync option.

## Step 4 - Deploy Source Members to QSYS

The deploy script creates the library, all 21 source PFs, and copies ~148 members. It is idempotent.
The `sed` call strips CR characters in case the script was checked out with Windows line endings.

PowerShell:
```powershell
$remoteCmd = "/QOpenSys/pkgs/bin/bash -c '" +
  "export PATH=/QOpenSys/pkgs/bin:`$PATH; " +
  "/QOpenSys/pkgs/bin/sed -i s/\r//g ${ifsBase}/setup/1_deploy_samco_src_to_qsys.sh; " +
  "chmod +x ${ifsBase}/setup/1_deploy_samco_src_to_qsys.sh; " +
  "bash ${ifsBase}/setup/1_deploy_samco_src_to_qsys.sh --library ${targetLib} --base ${ifsBase}/SAMCO 2>&1" +
  "'"

ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" $remoteCmd
```

macOS / Linux:
```bash
ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" "/QOpenSys/pkgs/bin/bash -c '
  export PATH=/QOpenSys/pkgs/bin:\$PATH
  /QOpenSys/pkgs/bin/sed -i \"s/\\r\$//\" ${IFS_BASE}/setup/1_deploy_samco_src_to_qsys.sh
  chmod +x ${IFS_BASE}/setup/1_deploy_samco_src_to_qsys.sh
  bash ${IFS_BASE}/setup/1_deploy_samco_src_to_qsys.sh --library ${TARGETLIB} --base ${IFS_BASE}/SAMCO 2>&1
'"
```

Expected result: `COMPLETED SUCCESSFULLY  Copied: 148  Errors: 0`

## Step 5 - Build with Tobi (3 Passes)

**Critical:** Write the build script via stdin piping. On Windows never use a PowerShell heredoc or
inline string passed to SSH, as they produce CRLF line endings that break bash on IBM i. On macOS
`printf` already produces LF, but keep the same stdin pattern for consistency.

PowerShell:
```powershell
# 5a. Write a clean LF-only build script on the IBM i
$script = "#!/QOpenSys/pkgs/bin/bash`n" +
           "export PATH=/QOpenSys/pkgs/bin:`$PATH`n" +
           "export lib1=${targetLib}`n" +
           "system QSYS/ADDLIBLE ${targetLib} 2>/dev/null || true`n" +
           "cd ${ifsBase}/SAMCO`n" +
           "/QOpenSys/pkgs/bin/makei b`n"

$script | ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
  "cat > /home/${ibmiUser}/bld.sh && chmod +x /home/${ibmiUser}/bld.sh"

# Verify no CRLF (should show only \n, never \r\n)
ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
  "od -c /home/${ibmiUser}/bld.sh | head -5"

# 5b. Run 3 build passes (each pass resolves more circular dependencies)
foreach ($pass in 1,2,3) {
  Write-Host "=== Build pass $pass ===" -ForegroundColor Cyan
  ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
    "/QOpenSys/pkgs/bin/bash /home/${ibmiUser}/bld.sh 2>&1"
}
```

macOS / Linux:
```bash
# 5a. Write a clean LF-only build script on the IBM i
printf '%s\n' \
  '#!/QOpenSys/pkgs/bin/bash' \
  'export PATH=/QOpenSys/pkgs/bin:$PATH' \
  "export lib1=${TARGETLIB}" \
  "system QSYS/ADDLIBLE ${TARGETLIB} 2>/dev/null || true" \
  "cd ${IFS_BASE}/SAMCO" \
  '/QOpenSys/pkgs/bin/makei b' \
  | ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" \
    "cat > /home/${IBMI_USER}/bld.sh && chmod +x /home/${IBMI_USER}/bld.sh"

# Verify no CRLF (should show only \n, never \r\n)
ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" "od -c /home/${IBMI_USER}/bld.sh | head -5"

# 5b. Run 3 build passes (each pass resolves more circular dependencies)
for pass in 1 2 3; do
  echo "=== Build pass $pass ==="
  ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" \
    "/QOpenSys/pkgs/bin/bash /home/${IBMI_USER}/bld.sh 2>&1"
done
```

**Expected final pass:** `Objects: 0 failed N succeed N total  Build Successful!`

Acceptable non-fatal output during build:
- `CPDA08A: CCSID attribute does not match` - harmless, objects are created correctly
- `bld.sh: line N: $'\r': command not found` - only the very last blank line; build still succeeded

## Step 6 - Populate SQL Sample Data

The SQL file contains `SET SCHEMA SAMCO`. When `TARGETLIB != SAMCO`, patch the schema before running.

PowerShell:
```powershell
# 6a. Copy SQL to a simple IFS path (RUNSQLSTM cannot take hyphens in the path)
ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
  "cp ${ifsBase}/SAMCO/POPULATE_SAMCO_TABLES.sql /home/${ibmiUser}/populate.sql"

# 6b. Patch schema name if target is NOT SAMCO
if ($targetLib -ne "SAMCO") {
  ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
    "/QOpenSys/pkgs/bin/sed -i -E 's/SET SCHEMA SAMCO[A-Za-z0-9]*/SET SCHEMA ${targetLib}/g' /home/${ibmiUser}/populate.sql"
}

# 6c. Write LF-only runner script via stdin
$sqlRunner = "#!/QOpenSys/pkgs/bin/bash`n" +
  "system `"QSYS/RUNSQLSTM SRCSTMF('/home/${ibmiUser}/populate.sql') COMMIT(*NONE) NAMING(*SQL)`" 2>&1`n"

$sqlRunner | ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
  "cat > /home/${ibmiUser}/runsql.sh && chmod +x /home/${ibmiUser}/runsql.sh"

# 6d. Run
ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
  "/QOpenSys/pkgs/bin/bash /home/${ibmiUser}/runsql.sh 2>&1"
```

macOS / Linux:
```bash
# 6a. Copy SQL to a simple IFS path (RUNSQLSTM cannot take hyphens in the path)
ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" \
  "cp ${IFS_BASE}/SAMCO/POPULATE_SAMCO_TABLES.sql /home/${IBMI_USER}/populate.sql"

# 6b. Patch schema name if target is NOT SAMCO
if [ "$TARGETLIB" != "SAMCO" ]; then
  ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" \
    "/QOpenSys/pkgs/bin/sed -i -E 's/SET SCHEMA SAMCO[A-Za-z0-9]*/SET SCHEMA ${TARGETLIB}/g' /home/${IBMI_USER}/populate.sql"
fi

# 6c. Write LF-only runner script via stdin
printf '%s\n' \
  '#!/QOpenSys/pkgs/bin/bash' \
  "system \"QSYS/RUNSQLSTM SRCSTMF('/home/${IBMI_USER}/populate.sql') COMMIT(*NONE) NAMING(*SQL)\" 2>&1" \
  | ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" \
    "cat > /home/${IBMI_USER}/runsql.sh && chmod +x /home/${IBMI_USER}/runsql.sh"

# 6d. Run
ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" "/QOpenSys/pkgs/bin/bash /home/${IBMI_USER}/runsql.sh 2>&1"
```

Expected: 9 lines of `SQL7956  Position 1  N rows inserted in <TABLE> in <TARGETLIB>`, severity 0.

## Step 7 - Register the Connection in Code for IBM i

Use the `samco-codeibmi-connect` skill to add the connection. Pass it:
- `CONN_NAME`, `IBMI_HOST`, `IBMI_USER`, `SSH_KEY`, `TARGETLIB`

That skill resolves the correct `settings.json` location for Windows, macOS and Linux.

## Verification

After all steps, confirm on the IBM i.

PowerShell:
```powershell
ssh -i $sshKey -o StrictHostKeyChecking=no "${ibmiUser}@${ibmiHost}" `
  "system 'QSYS/DSPOBJD OBJ(${targetLib}/*ALL) OBJTYPE(*PGM)' 2>&1 | tail -5"
```

macOS / Linux:
```bash
ssh "${SSH_OPTS[@]}" "${IBMI_USER}@${IBMI_HOST}" \
  "system 'QSYS/DSPOBJD OBJ(${TARGETLIB}/*ALL) OBJTYPE(*PGM)' 2>&1 | tail -5"
```

## Troubleshooting (workstation side)

| Symptom | Cause | Fix |
|---------|-------|-----|
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` / `Permission denied (publickey)` on macOS | Key file mode is 644 | `chmod 600 "<SSH_KEY>"` |
| `Identity file ... not accessible` | Path with spaces or parentheses not quoted, or `~` inside single quotes | Quote the path with double quotes; use `$HOME` instead of `~` inside `'...'` |
| `ssh: connect to host ... Connection timed out` | ITZ environment stopped or recycled, or VPN/firewall | Check the reservation in IBM Technology Zone; `nc -vz <host> 22` (macOS) or `Test-NetConnection <host> -Port 22` (Windows) |
| `bash: line N: $'\r': command not found` on the IBM i | Script was created with CRLF | Rewrite it with the stdin `printf` pattern |
| `.DS_Store` appears in deploy output | macOS Finder metadata uploaded | Harmless (skipped as invalid member name); use rsync with `--exclude .DS_Store` |
