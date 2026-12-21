# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Build System (Non-Standard)

- Build uses Tobi (`/QOpenSys/pkgs/bin/makei`) NOT gmake or standard make
- Build MUST set `export lib1=<TARGETLIB>` before running (`iproj.json` uses `&lib1` variable)
- Compile single file: `/QOpenSys/pkgs/bin/makei c -f QRPGLESRC/filename.PGM.SQLRPGLE`
- Full build: `/QOpenSys/pkgs/bin/makei build` (from `SAMCO/` directory on the IFS)
- `Rules.mk` files define build dependencies — always check them before modifying source
- BNDDIR must be deleted before recreation (`SAMPLE.BNDDIR` line 4 explains why — `CRTBNDDIR` fails if it already exists)
- **Multiple build passes are required**: Tobi uses `-k` (keep going); first pass builds most objects, subsequent passes resolve circular dependencies. Run `makei build` 3 times to completion.

## File Naming Conventions (Critical)

- Display files: `XXX###D-Description.DSPF` (e.g., `ART200D-Work_with_Article.DSPF`)
- Programs: `XXX###-Description.PGM.SQLRPGLE` (e.g., `ART200-Work_with_article.PGM.SQLRPGLE`)
- Modules (no `PGM`): `ART300-Function_Article.RPGLE` — absence of `.PGM.` = module, not program
- Prototypes: `NAME-Description.RPGLEINC` — `.RPGLEINC` avoids `*NONE` object type requirement
- OPM RPG lives in `QRPGSRC/` (legacy); ILE RPGLE lives in `QRPGLESRC/`

## CCSID Configuration (Per-Directory — Not Global)

- Root `SAMCO/.ibmi.json` sets `tgtCcsid: 37` but **subdirectories override this**:
  - `QRPGLESRC/`, `QSRVSRC/`, `QPROTOSRC/`: CCSID **297** (French)
  - `QCLSRC/`, `functionsVAT/`: CCSID **500** (EBCDIC International)
- Always check the subdirectory `.ibmi.json` before compiling — wrong CCSID causes silent data issues

## Code Patterns (Project-Specific)

- Panel-step pattern: Programs use `panel` (screen number) and `step##` (`prp`/`lod`/`dsp`/`key`/`chk`/`act`) — these are named constants defined at the top of each program
- Indicator data structures: All programs declare `indds` DS mapping indicator numbers to named fields (e.g., `exit 3 3n`, `sflclr 30 30n`) — never use raw `*IN##` in logic
- `/copy` uses bare names (`/copy familly`, `/copy article`) resolved via `iproj.json` `includePath: ["includes", "QPROTOSRC"]` — no path prefix, no extension
- Exception: When copy is outside `includePath`, use explicit path: `/copy qprotosrc/Xss`
- `SAMREF.PF` in `common/` is the central field-definition reference file — all physical files `REF(SAMREF)` for shared field definitions (types, lengths, edit codes)
- `REFFLD` in DDS references `SAMREF` records: e.g., `REFFLD(FCOUN/COID *LIBL/COUNTRY)`

## Service Program Architecture (Two Parallel Systems)

- `QSRVSRC/*.BND` + `QRPGLESRC/Rules.mk` → built by Tobi/makei (standard path)
- `QILESRVSRC/*.ILESRVPGM` → alternative CL-based build scripts (legacy/ARCAD-generated)
- Both systems coexist — `FARTICLE.SRVPGM` is in both; `Rules.mk` in `QILESRVSRC/` takes precedence for those service programs
- `SAMPLE.BNDDIR` aggregates all service programs — programs bind to `bnddir('SAMPLE')` not individual srvpgms

## SQL Conventions

- `TEXT` attribute in DDS becomes `LABEL ON` in SQL (documented in `QSQLSRC/readme.md`)
- SQLRPGLE programs check `SQLCODE` only (0=success, 100=not found) — never use SQLCA DS
- REST API service programs use `PGMINFO(*PCML : *MODULE : *DCLCASE)` for IWS integration
- SQL source types use distinct extensions: `.SQLPRC` (stored procedure), `.VIEW` (view), `.SQLUDF` (UDF), `.SQLSEQ` (sequence), `.SQLTRG` (trigger), `.TABLE` (table DDL)

## Build Object Library

- Code resides in `SAMCO/` directory, synchronized with IFS — always prefer local source
- Build objects default to `SAMCOx` libraries (user-specified suffix) — never use `SAMCO` library as target unless confirmed by user
- Only fall back to IBM i connection for source not present locally

## Dependencies (Hidden)

- `SAMPLE.BNDDIR` in `QBNDSRC/Rules.mk` depends on: XML, TXT, FARTICLE, FCUSTOMER, FFAMILLY, FPARAMETER, FPROVIDER, LOG, FCOUNTRY, ORDER, XSS — build these srvpgms before programs
- `QPROTOSRC/` prototypes are shared across many programs — changes here cascade broadly
- `functionsVAT/` is a self-contained subdirectory (own `.ibmi.json`, `Rules.mk`) that builds `FVAT.SRVPGM` — not listed in `QSRVSRC/Rules.mk`
- `CUS200.PGM` depends on `CUSSEQ.DTAARA` (a SQL sequence object built from `QSQLSRC/`)

## Full Deployment Procedure (Parameterized)

Use the `samco-deploy` skill for end-to-end deployment. The key parameter is `TARGETLIB` (e.g. `SAMCO`, `SAMCO1`, `SAMCO2`).

### Variables

| Variable | Example | Description |
|----------|---------|-------------|
| `TARGETLIB` | `SAMCO1` | IBM i library to build objects into |
| `IBMI_HOST` | `158.175.161.164` | IBM i hostname or IP |
| `IBMI_USER` | `ITZUSER` | SSH username |
| `SSH_KEY` | `C:/Users/<you>/Downloads/ssh_private_key (8).pem` | Local path to PEM key |
| `IFS_BASE` | `/home/ITZUSER/IBM-i-Application-Modernization-with-Bob` | IFS project root |

### Step 1 — PASE environment (once per server)

```bash
# Deploy .bashrc
scp -i "$SSH_KEY" setup/.bashrc "${IBMI_USER}@${IBMI_HOST}:/home/ITZUSER/.bashrc"

# Symlink .profile -> .bashrc
ssh -i "$SSH_KEY" "${IBMI_USER}@${IBMI_HOST}" \
  "/QOpenSys/pkgs/bin/bash -c 'ln -sf /home/ITZUSER/.bashrc /home/ITZUSER/.profile'"

# Install packages
ssh -i "$SSH_KEY" "${IBMI_USER}@${IBMI_HOST}" \
  "/QOpenSys/pkgs/bin/yum install -y git tn5250 service-commander mapepire-server rsync ibmichroot nano tobi python39"
```

### Step 2 — Copy source to IFS

```bash
scp -i "$SSH_KEY" -r SAMCO/. "${IBMI_USER}@${IBMI_HOST}:${IFS_BASE}/SAMCO/"
scp -i "$SSH_KEY" -r setup/. "${IBMI_USER}@${IBMI_HOST}:${IFS_BASE}/setup/"
```

### Step 3 — Deploy source members to QSYS (`TARGETLIB`)

```bash
ssh -i "$SSH_KEY" "${IBMI_USER}@${IBMI_HOST}" "/QOpenSys/pkgs/bin/bash -c '
  export PATH=/QOpenSys/pkgs/bin:\$PATH
  /QOpenSys/pkgs/bin/sed -i s/\r//g ${IFS_BASE}/setup/1_deploy_samco_src_to_qsys.sh
  chmod +x ${IFS_BASE}/setup/1_deploy_samco_src_to_qsys.sh
  bash ${IFS_BASE}/setup/1_deploy_samco_src_to_qsys.sh \
    --library ${TARGETLIB} \
    --base ${IFS_BASE}/SAMCO 2>&1
'"
```

### Step 4 — Build with Tobi (run 3 times)

Write a clean LF-only build script on the IBM i, then execute it three times:

```bash
# Write the build script (via stdin pipe to avoid CRLF)
printf '%s\n' \
  '#!/QOpenSys/pkgs/bin/bash' \
  'export PATH=/QOpenSys/pkgs/bin:$PATH' \
  "export lib1=${TARGETLIB}" \
  "system QSYS/ADDLIBLE ${TARGETLIB} 2>/dev/null || true" \
  "cd ${IFS_BASE}/SAMCO" \
  '/QOpenSys/pkgs/bin/makei b' \
  | ssh -i "$SSH_KEY" "${IBMI_USER}@${IBMI_HOST}" \
    "cat > /home/ITZUSER/bld.sh && chmod +x /home/ITZUSER/bld.sh"

# Run 3 times (resolves circular dependencies across passes)
for pass in 1 2 3; do
  echo "=== Build pass $pass ==="
  ssh -i "$SSH_KEY" "${IBMI_USER}@${IBMI_HOST}" \
    "/QOpenSys/pkgs/bin/bash /home/ITZUSER/bld.sh 2>&1"
done
```

### Step 5 — Populate SQL data

```bash
ssh -i "$SSH_KEY" "${IBMI_USER}@${IBMI_HOST}" \
  "cp ${IFS_BASE}/SAMCO/POPULATE_SAMCO_TABLES.sql /home/ITZUSER/populate.sql"

# Write runner script (via stdin to avoid CRLF)
printf '%s\n' \
  '#!/QOpenSys/pkgs/bin/bash' \
  "system \"QSYS/RUNSQLSTM SRCSTMF('/home/ITZUSER/populate.sql') COMMIT(*NONE) NAMING(*SQL)\" 2>&1" \
  | ssh -i "$SSH_KEY" "${IBMI_USER}@${IBMI_HOST}" \
    "cat > /home/ITZUSER/runsql.sh && chmod +x /home/ITZUSER/runsql.sh"

ssh -i "$SSH_KEY" "${IBMI_USER}@${IBMI_HOST}" \
  "/QOpenSys/pkgs/bin/bash /home/ITZUSER/runsql.sh 2>&1"
```

> **Note:** The SQL script contains `SET SCHEMA SAMCO` — this hard-codes the schema to `SAMCO`.
> When deploying to `SAMCO1`, update the script on the IFS after copying:
> ```bash
> ssh -i "$SSH_KEY" "${IBMI_USER}@${IBMI_HOST}" \
>   "/QOpenSys/pkgs/bin/sed -i -E 's/SET SCHEMA SAMCO[A-Za-z0-9]*/SET SCHEMA ${TARGETLIB}/g' /home/ITZUSER/populate.sql"
> ```

### Step 6 — Register connection in Bob IDE

Add entries to the Bob IDE user settings file (never the plain VS Code `Code/User/settings.json`):

| OS | Path |
|----|------|
| Windows | `C:\Users\<user>\AppData\Roaming\IBM Bob\User\settings.json` |
| macOS | `~/Library/Application Support/IBM Bob/User/settings.json` |

On macOS run `chmod 600` on the PEM key first, otherwise SSH refuses it. The `samco-deploy` skill gives both PowerShell (Windows) and bash/zsh (macOS/Linux) variants of every command.

- `code-for-ibmi.connections[]` — host, port, username, privateKeyPath
- `code-for-ibmi.connectionSettings[]` — libraryList with `TARGETLIB`, customVariables `lib1=TARGETLIB`, databaseBrowserList, ifsShortcuts

Use the `samco-codeibmi-connect` skill for the full settings block template.

## Known Issues / Pitfalls

| Issue | Cause | Fix |
|-------|-------|-----|
| `CPDA08A` CCSID warnings during build | EVFEVENT file CCSID mismatch | Non-fatal — objects compile correctly; inline diagnostics still work |
| `bld.sh: $'\r': command not found` | Last line in build script has CRLF | Last line is cosmetic; build already succeeded |
| `ORDER.SRVPGM` / `XSS.SRVPGM` missing from SAMPLE.BNDDIR | No build rule defined for these in Rules.mk | Build passes 2 and 3 resolve this automatically |
| `SET SCHEMA SAMCO` in POPULATE_SAMCO_TABLES.sql | Hard-coded schema | Patch with `sed` before running when target is not `SAMCO` |
| `ssh: ...` CRLF errors in scripts sent from Windows | Windows line endings | Write scripts on IBM i via `printf '%s\n'` piped through stdin |
