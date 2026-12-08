# Moving a Calculated Insight between Data 360 orgs with Source Tracking

A worked, end-to-end example: one Calculated Insight (`Ci_Neww`) moved from a **source** org to a **target** org with the `sf` CLI, with the same `sf` commands customers use for Apex or Flows. Every command is listed, with the reason for it and what it changed.

> Run date: 2026-12-08. API 68.0. Org ids, hostnames and users are left out on purpose; `<sourceOrgId>` and `<targetOrgId>` stand in for them.

**Where to find your question**

| Question | Where |
|---|---|
| 1 What is not local vs in the source org | Q1 |
| 2 How to get specific things locally | Q2 |
| 3 Why commit | Q3 |
| 4 How git was set up | Q4 |
| 5, 6 Where files are saved, where they are committed | Q5, Q6 |
| 7 What the diff compares | Q7 |
| 8, 9 What is in the target; is there no diff with it | Q8, Q9 |
| 10, 11 Deploy preview; choosing what to deploy | Q10, Q11 |
| 12, 13 Already in the target / changed in the source | Section 7 (not run, what to expect) |
| 14 Status check | Q14 |

---

## 1. The idea in one picture

```mermaid
flowchart LR
    SRC[("SOURCE org<br/>Ci_Neww exists<br/>SourceMember = the org's change log (see section 3)")]
    LOCAL["LOCAL project<br/>files + git<br/>(the working copy)"]
    TGT[("TARGET org<br/>no Ci_Neww yet")]

    SRC -- "1. preview  (look)" --> LOCAL
    SRC -- "2. retrieve  (copy down)" --> LOCAL
    LOCAL -- "3. commit  (record)" --> LOCAL
    LOCAL -- "4. diff  (review)" --> LOCAL
    LOCAL -- "5. deploy preview  (check)" --> TGT
    LOCAL -- "6. deploy  (create)" --> TGT
```

**Three rules to remember**

1. In this flow, **retrieve** writes the component files, **commit** writes git history, and **deploy** writes the target org.
2. This flow never writes the source org. Moving a component leaves the source unchanged.
3. Each org counts its own changes (its SourceMember counter, defined in section 3). A number from one org means nothing in the other.

---

## 2. What we are moving, and from where to where

| | |
|---|---|
| **Component** | Calculated Insight `Ci_Neww` (dataspace `default`) |
| **Source org** | alias `st-dec2` |
| **Target org** | alias `st-tgt` |
| **Local project** | `proj/` (a normal Salesforce DX project with git) |
| **Deploy list** | `delta.xml`: names the one component to send |

What the CI does (from `Ci_Neww.json`): counts records per data source from the `IndividualGDPRState` data model object.

```sql
SELECT IndividualGDPRState__dlm.DataSource__c  AS DataSourceGroup__c,
       COUNT(IndividualGDPRState__dlm.Id__c)   AS RecordCount__c
FROM   IndividualGDPRState__dlm
GROUP  BY IndividualGDPRState__dlm.DataSource__c
```

---

## 3. The four places we watch

Every step is explained by what it changes in these four places.

| | Place | How we look at it | Who writes it |
|---|---|---|---|
| **A** | Source org **SourceMember** table | Tooling API query | The org itself, on every create/edit/delete |
| **B** | CLI **pointer file** `.sf/orgs/<orgId>/maxRevision.json` | open the file or `jq` | The CLI, after preview and retrieve. (After deploy it printed "Updating Source Tracking: Skipped" and the target pointer got no Ci_Neww entry.) |
| **C** | **Local project**: files and git | `find`, `git` | You, and retrieve |
| **D** | **Target org**: CI list and SourceMember table | `sf org list metadata`, query | The target org (deploy) |

### What is SourceMember?
The org's own change log. One row per component, each with a `RevisionCounter`. The counter is org-wide and only goes up. Edit a component and its row gets a higher number. Delete one and its row stays, marked `IsNameObsolete = true`.

### What is a conflict?
A component changed **both** locally and in the org since the last sync (for deploy: changed in the target since the CLI last recorded it). The CLI stops and asks you to decide instead of overwriting silently.

### What is the pointer file?
The CLI's memory of an org, kept per project and per org, at `proj/.sf/orgs/<orgId>/maxRevision.json`. For each component it records two numbers (annotated excerpt, state after Step 2, so not valid JSON; the real file also has a top-level `serverMaxRevisionCounter`):

```
"sourceMembers": {
  "CalculatedInsight__default.Ci_Neww": {
    "memberType": "CalculatedInsight",
    "serverRevisionCounter": 178,       // what the ORG says (written by preview)
    "lastRetrievedFromServer": null,    // what we PULLED (written by retrieve)
    "isNameObsolete": false
  }
}
```

> **Rule:** `serverRevisionCounter` ≠ `lastRetrievedFromServer` → the org has a change you have not pulled. (Later diagrams call these `inOrg` and `pulled`.)
>
> The CLI also keeps a hidden copy of your project's files under `.sf/orgs/<orgId>/localSourceTracking` to detect local edits; you never touch it.

---

## 4. The run, step by step

### Setup: create the project and turn tracking on

```bash
sf project generate -n proj && cd proj
git init -b main
git add -A && git commit -m "empty project"      # commit f330d5a (the baseline)
git checkout -b feature/ci_neww                  # our working branch
sf org enable tracking -o st-dec2                # source org
```

- Tracking was enabled on the **source** org only; we did not enable it on the target. That is a likely reason the deploy printed "Updating Source Tracking: Skipped", though we did not test it the other way. The move does not need it: the target's SourceMember rows are the proof.
- `sf project generate` creates the project folders and a `.gitignore` that already ignores `.sf/`.
- The "empty project" commit is the baseline the diff is later taken against.
- **`sf org enable tracking` must come before the first retrieve.** On our orgs we had to enable it: on an earlier attempt with tracking off, `lastRetrievedFromServer` stayed `null` after a retrieve. This run was done with tracking on. The setting is stored locally on the machine, not in the org.

### Step 1. Look at the source org's SourceMember table

A **Calculated Insight** is a saved SQL query in Data 360 whose result is stored as an object; `default.Ci_Neww` means "in dataspace `default`, named `Ci_Neww`".

**Why.** It is the CLI's source of truth for "what changed in this org". Everything later compares against it. (`--use-tooling-api` is needed because SourceMember is a Tooling API object, not a normal data object.)

```bash
sf data query --use-tooling-api -o st-dec2 -q \
 "SELECT RevisionCounter, MemberName, IsNewMember, IsNameObsolete FROM SourceMember WHERE MemberName LIKE '%Ci_Neww%'"
```

| RevisionCounter | MemberName | What it is |
|---|---|---|
| 171 | `Ci_Neww` | the object the CI writes its results to |
| 173 | `Ci_Neww.DataSourceGroup__c` | dimension field |
| 175 | `Ci_Neww.RecordCount__c` | measure field |
| 178 | `default.Ci_Neww` | **the Calculated Insight** |
| 179 | `Ci_Neww_DataSourceGroup_map_…` | field mapping |

The org-wide maximum was 181 (read from the pointer file after the preview in Step 2). Counters have gaps because other components also take numbers. **Changes: nothing** (read-only).

Check the target at the same time, so there is a "before":

```bash
sf org list metadata -m CalculatedInsight -o st-tgt           # no default.Ci_Neww
sf data query --use-tooling-api -o st-tgt -q "SELECT RevisionCounter, MemberName FROM SourceMember WHERE MemberName LIKE '%Ci_Neww%'"   # 0 rows
sf data query --use-tooling-api -o st-tgt -q "SELECT RevisionCounter, MemberName FROM SourceMember ORDER BY RevisionCounter DESC LIMIT 1"  # max 220
```

### Step 2. Preview the retrieve

**Why.** It shows what the CLI believes is new in the org and whether a local file would conflict (defined in section 3), without writing any project file.

```bash
sf project retrieve preview -o st-dec2
```

Result: `No conflicts found. Will Retrieve [61] files.` The 61 are everything in the org the project does not have yet. The last five rows are Ci_Neww's (object, two fields, mapping, CI).

| Place | Change |
|---|---|
| A source org | none |
| **B pointer** | **file created.** Max = 181. Every Ci_Neww key has `serverRevisionCounter` set and `lastRetrievedFromServer = null`. |
| C project | none |
| D target | none |

So preview reads the org but writes the CLI's own state. It lists only components the org's change log knows about, not every piece of metadata; `sf org list metadata -m <Type>` lists everything of one type.

### Step 3. Retrieve the Calculated Insight

**Why.** Copy the component from the org into the project as files, so it can be reviewed, versioned and deployed. The CLI also records that we now hold this revision.

```bash
sf project retrieve start -o st-dec2 -m "CalculatedInsight:default.Ci_Neww"
```

```
State    Name             Type               Path
Created  default.Ci_Neww  CalculatedInsight  force-app/main/default/d360/dataspace/default/calculatedInsights/Ci_Neww.json
```

| Place | Change |
|---|---|
| A source org | none |
| **B pointer** | `lastRetrievedFromServer`: **null → 178** |
| **C project** | **two files created** (below), untracked in git |
| D target | none |

The four sibling keys (object, two fields, mapping) stay `null`, because we did not retrieve them as separate files. They would keep appearing as remote changes in later previews; that is expected.

### Step 4. Commit

**Why.** The commit is a named record of exactly what we are about to ship: reviewable and revertible. It is also what lets `git diff` see the new files at all: a brand-new file is invisible to `git diff` until it is staged or committed. (We did not test deploying without a commit.)

```bash
git add force-app
git commit -m "Ci_Neww from dec2"        # commit 05bad6a on feature/ci_neww
```

```
2 files changed, 27 insertions(+)
 create mode 100644 .../calculatedInsights/Ci_Neww.json
 create mode 100644 .../calculatedInsights/Ci_Neww.meta.json
```

| Place | Change |
|---|---|
| A, B, D | **none**. Git knows nothing about orgs or the pointer. |
| **C git** | one new commit; the two files go from untracked to tracked |

### Step 5. Diff

**Why.** The review gate: exactly which files and lines go out.

```bash
git diff --name-status main..feature/ci_neww
git diff main..feature/ci_neww
```

```
A   force-app/main/default/d360/dataspace/default/calculatedInsights/Ci_Neww.json
A   force-app/main/default/d360/dataspace/default/calculatedInsights/Ci_Neww.meta.json
```

`A` means added. **Nothing changes anywhere**; it only reads git. The diff is a human review gate; it does **not** drive the deploy. The deploy list in the next step is written by hand (it is not generated from the diff). See [Question 7](#q7) for what is being compared.

### Step 6. Choose what to deploy: `delta.xml`

**Why.** The deploy needs an explicit list. Only the named component goes.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
  <types><members>default.Ci_Neww</members><name>CalculatedInsight</name></types>
  <version>68.0</version>
</Package>
```

### Step 7. Deploy preview

**Why.** Ask the target what the deploy would do, before anything is written.

```bash
sf project deploy preview -x delta.xml -o st-tgt
```

```
No conflicts found.
No files will be deleted.
Will Deploy [1] files.   CalculatedInsight  default.Ci_Neww
```

It compares your files with the CLI's tracking data for the target; it does not run a validation inside the org. It writes nothing to the target. Afterwards a local pointer file for the target existed (max 220, no Ci_Neww entry); we did not isolate which command created it.

### Step 8. Deploy

**Why.** This is the one step that creates the component in the target.

```bash
sf project deploy start -x delta.xml -o st-tgt
```

```
Status: Succeeded     Components: 2/2     Deploy ID: 0Afxx0000004DLECA2
Deploy Extensions:    DevOpsPostDeployFlow   InProgress
Updating Source Tracking - Skipped
```

The deploy is only really **done** when the post-deploy flow shows `Succeeded` (Step 9).

Two things to know:
- The Metadata API part returns first. Data 360 then runs a **post-deploy flow** (`DevOpsPostDeployFlow`) which goes InProgress → Succeeded.
- The preview said 1 file, the deploy said 2/2 components, and the org returned two more items, `D360, default` and `DevOpsD360, default`, with a "not found in the local project" warning. We did not verify what these are. They appeared on our earlier Data 360 deploys too.

### Step 9. Check the status

```bash
sf project deploy report -o st-tgt --job-id 0Afxx0000004DLECA2
```

Succeeded, 0 component errors, 2 components deployed, `DevOpsPostDeployFlow: Succeeded`. A failed deploy shows `Failed` with the error text per component in the same report.

> Use `--job-id`. `--use-most-recent` shows the last deploy the CLI remembers, which may be an old one.

### Step 10. Verify in both orgs

```bash
sf org list metadata -m CalculatedInsight -o st-tgt
sf data query --use-tooling-api -o st-tgt -q "SELECT RevisionCounter, MemberName, IsNewMember, IsNameObsolete FROM SourceMember WHERE MemberName LIKE '%Ci_Neww%'"
sf data query --use-tooling-api -o st-dec2 -q "SELECT RevisionCounter, MemberName FROM SourceMember WHERE MemberName LIKE '%Ci_Neww%'"
```

**Target now has the component** (list grew from 7 to 8 CIs), and these SourceMember rows, all above the earlier max of 220:

| Counter | MemberName |
|---|---|
| 224 | `Ci_Neww` |
| 226 | `Ci_Neww.DataSourceGroup__c` |
| 228 | `Ci_Neww.RecordCount__c` |
| **231** | **`default.Ci_Neww`** |
| 232 | `Ci_Neww_DataSourceGroup_map_…` |

**Source is unchanged**: 171, 173, 175, 178, 179, exactly as at Step 1.

---

## 5. What changed where: the whole run in one table

| Step | A: Source SourceMember | B: Pointer file | C: Local files / git | D: Target org |
|---|---|---|---|---|
| 1 Query | CI = 178 (max 181, seen after Step 2) | n/a | none | no CI; max 220 |
| 2 Retrieve preview | same | **created**: CI inOrg 178, pulled `null` | none | same |
| 3 Retrieve | same | CI pulled **null → 178** | **2 files created** | same |
| 4 Commit | same | same | **commit 05bad6a** | same |
| 5 Diff | same | same | same | same |
| 7 Deploy preview | same | same (source) | same | same (no conflicts); a target pointer file exists afterwards |
| 8 Deploy | **unchanged** | **unchanged** | unchanged | **CI created; rows 224–232** |

```mermaid
sequenceDiagram
    autonumber
    participant S as Source org
    participant C as sf CLI
    participant P as Pointer file (.sf)
    participant L as Local project (files + git)
    participant T as Target org

    Note over S: SourceMember: CI = 178
    L->>S: retrieve preview
    C->>S: read SourceMember
    C-->>P: record inOrg=178, pulled=null
    L->>S: retrieve start -m CI
    S-->>L: Ci_Neww.json + Ci_Neww.meta.json
    C-->>P: set pulled = 178
    L->>L: git commit (05bad6a)
    L->>L: git diff main..feature/ci_neww
    L->>T: deploy preview (check)
    T-->>L: no conflicts, 1 file
    L->>T: deploy start
    T-->>T: CI created, SourceMember rows 224-232
    Note over S: unchanged
```

---

## 6. The questions, answered

### Q1. What is not in my local project, and what is in the source org?

Locally you have only what is committed in `proj/force-app`. At the start that was nothing. The org's contents are listed by the preview:

```bash
sf project retrieve preview -o st-dec2
```

It listed **61 items** the project did not have. The last five were the Ci_Neww rows (CustomObject, 2 CustomFields, FieldSrcTrgtRelationship, CalculatedInsight); we did not review the other 56. The preview lists tracked changes only; for a full list of one type use `sf org list metadata -m <Type>`. The "remote change" test the CLI applies is simple: a component is a change you have not pulled if the pointer's `serverRevisionCounter` differs from `lastRetrievedFromServer`.

### Q2. How do I get things onto local? Can I pick specific ones?

Yes, by naming them. Only the first row was run here; the others are standard `sf` options, untested for Data 360 types:

| Want | Command |
|---|---|
| One component (**what we ran**) | `sf project retrieve start -o st-dec2 -m "CalculatedInsight:default.Ci_Neww"` |
| Several | repeat `-m` for each |
| Everything the preview listed | `sf project retrieve start -o st-dec2` (no `-m`) |
| A list from a file | `sf project retrieve start -o st-dec2 -x delta.xml` |

We used `-m` for one CI. The retrieve printed **one** component, `default.Ci_Neww`, and produced two files (the CI's definition and its metadata sidecar). The object, fields and mapping listed by the preview were not retrieved as separate files. After the deploy the target had rows for them (224–232); we did not verify which process created them.

### Q3. Why do we need a commit step?

- It turns "files that happen to be on disk" into **one named change set**: `Ci_Neww from dec2`.
- New files are untracked, so `git diff` shows nothing for them until they are committed (or staged). The commit gives the diff its "after" side.
- It is reviewable (a colleague can read it) and **revertible** (`git revert` undoes it).
- It is the history you can point at later: what went to production, from which org.

Honest note: as far as we know the `sf` CLI does not require a commit, since `deploy` reads the files on disk, but we did not test deploying without one. We commit because it makes review, rollback and audit possible.

### Q4. How was the git repository set up?

```bash
sf project generate -n proj      # creates the project, including .gitignore
cd proj
git init -b main                 # creates the .git folder, branch "main"
git add -A
git commit -m "empty project"    # f330d5a, the baseline
git checkout -b feature/ci_neww  # all work happens on this branch
```

`.gitignore` already lists `.sf/` and `.sfdx/`, so the **pointer file is never committed**. That is intentional: it describes one machine's view of one org.

### Q5. Where are the retrieved files saved?

```
proj/
└── force-app/                                   <- packageDirectories in sfdx-project.json
    └── main/default/
        └── d360/dataspace/default/              <- Data 360, dataspace "default"
            └── calculatedInsights/
                ├── Ci_Neww.json                 <- the definition (name, SQL expression, schedule)
                └── Ci_Neww.meta.json            <- dependencies and outputs
```

Where `force-app` comes from: `sfdx-project.json` declares it as the default package directory. The `d360/dataspace/<dataspace>/<type>/` layout is how the Data 360 plugin lays out its components.

### Q6. Where are the files committed?

In the **local git repository**, the hidden `proj/.git` folder, on branch `feature/ci_neww`, as commit **`05bad6a`**. The two files stay at the path above; the commit stores a snapshot of them inside `.git`. Nothing goes to any org or to any remote; `git commit` is local only.

```mermaid
gitGraph
    commit id: "f330d5a empty project"
    branch feature-ci_neww
    commit id: "05bad6a Ci_Neww from dec2"
```

(The branch is `feature/ci_neww`; the diagram uses a hyphen so every renderer accepts it.)

### <a id="q7"></a>Q7. Between which things is the diff taken? How is the command used?

```bash
git diff --name-status main..feature/ci_neww
```

It compares two **commits in your local git history**, not any org:

| Side | What it is | Contents |
|---|---|---|
| `main` (`f330d5a`) | before | empty project |
| `feature/ci_neww` (`05bad6a`) | after | + `Ci_Neww.json`, `Ci_Neww.meta.json` |

Why not plain `git diff`? Without `main..feature/ci_neww` it only shows edits to files git already tracks, and these files were new. Reading it: `A` = added, `M` = modified, `D` = deleted. The second form, `git diff main..feature/ci_neww`, prints the full lines. To limit it to one file: `-- '*Ci_Neww.json'`. In a pager, press `q` to quit.

### Q8. How do we know what is present in the target org?

Three ways. None writes to the org (the preview may write local CLI state):

```bash
sf org list metadata -m CalculatedInsight -o st-tgt         # is it there? (by name)
sf data query --use-tooling-api -o st-tgt -q "SELECT RevisionCounter, MemberName, IsNameObsolete FROM SourceMember WHERE MemberName LIKE '%Ci_Neww%'"   # does the target have a change-log row for it?
sf project deploy preview -x delta.xml -o st-tgt            # what would a deploy do?
```

For Ci_Neww: not in the list, 0 SourceMember rows, so a brand-new component for the target.

### Q9. Are we not taking the difference with the target org?

**No, not in the diff.** The diff (Q7) only compares two local commits. What we did against the target was an **existence and conflict check**:

- `org list metadata` and the SourceMember query tell you whether the component exists there.
- `deploy preview` tells you whether the target has changed it since the CLI last looked (a conflict).

None of these shows a line-by-line comparison of the source definition against the target's. If you need that (for a component that already exists in both), retrieve the target's copy into a scratch folder and compare the files, for example `sf project retrieve start -o st-tgt -m "CalculatedInsight:default.Ci_Neww" --output-dir /tmp/tgt` then `git diff --no-index /tmp/tgt/<path> force-app/<path>`. We did not do this because the component was new.

### Q10. What does deploy preview do?

It works out what a deploy of your list would do, using the CLI's tracking data for the target and what it reads from the org. It writes nothing to the target. It reports:

- the **files that would be sent** (here: 1);
- **conflicts**: a component changed in the target since the CLI last recorded it (for a brand-new component like ours it reported none; behaviour on existing components is by design, not observed here);
- **deletes**: anything that would be removed (none).

It does **not** prove the deploy will succeed. Dependencies and validation are only exercised by a real deploy (a `--dry-run` option exists; we did not run it). 

### Q11. How do we choose what goes to the target?

By what we list. We used a manifest, `delta.xml`, naming one component. Alternatives:

| Choice | Command |
|---|---|
| One component (not run for Data 360 types) | `sf project deploy start -m "CalculatedInsight:default.Ci_Neww" -o st-tgt` |
| A manifest | `sf project deploy start -x delta.xml -o st-tgt` (**what we ran**) |
| A folder (not run for Data 360 types) | `sf project deploy start -d force-app/... -o st-tgt` |

The list is what you ask to send; the deploy list is separate from the diff, and retrieving more later does not widen it. Data 360 also adds items of its own (2 components, 7 files for our 1-item list, not broken down). We ran only the manifest form.

### Q14. How do we check the deploy status?

| What | How | We saw |
|---|---|---|
| Immediate result | output of `deploy start` | `Status: Succeeded`, 2/2 components |
| Full report | `sf project deploy report -o st-tgt --job-id <id>` | Succeeded, 0 errors |
| Data 360 post-deploy step | `Deploy Extensions` block | `DevOpsPostDeployFlow`: InProgress, then **Succeeded** |
| Is it really there? | `org list metadata` + SourceMember query | in the list; rows 224–232 |

Always use `--job-id` with the id printed by `deploy start`.

---

## 7. Not run in this demo: what to expect next

Two situations we did **not** run. What follows is how the tooling is designed to behave, not something we observed. Run it before presenting it as fact.

**A. The component already exists in the target.**
- A deploy makes the target's component match your files; it does not skip an existing component.
- `deploy preview` is where a **conflict** appears: the target's copy changed since the CLI last recorded it. A conflict stops the deploy until you resolve it or pass `--ignore-conflicts`. (Because our target pointer was not updated by the deploy, a second deploy may report a conflict that is really our own first deploy.)
- After a successful deploy, the target's SourceMember row for the component should move to a higher counter.

**B. It exists in the target, and the source has since changed.** The same loop repeats, and the pointer tells you when:

```mermaid
flowchart TD
    A["Edit the CI in the source org"] --> B["Source SourceMember row goes up<br/>(178 to a higher number)"]
    B --> C["retrieve preview:<br/>serverRevisionCounter is above lastRetrievedFromServer (178),<br/>so it is a remote change"]
    C --> D["retrieve start -m ...<br/>local files are overwritten, lastRetrievedFromServer = new number"]
    D --> E["git diff (before commit) shows the edited lines as M"]
    E --> F["git commit, then deploy preview and deploy start"]
```

- If you edited the local files too, retrieve reports a conflict.
- After committing, use `git diff HEAD~1` to see just this edit. `git diff main..feature/ci_neww` would still show the whole file as added, because we never merged the branch into `main`.

## 8. Things that went wrong, and why

| Symptom | Cause | Fix |
|---|---|---|
| `lastRetrievedFromServer` stays `null` after retrieve | tracking is off for that org | `sf org enable tracking -o <alias>` **before** the first retrieve |
| `405 Only POST allowed` on `org list metadata` | the org was added with its **UI** hostname (`lightning.force-com`) | log in again with the API hostname (`my.salesforce-com`) |
| `503 upstream connection refused` | seen on earlier runs, a transient proxy error (not hit in this run) | wait a few minutes, rerun |
| Pointer file not found | nothing has synced yet | for the source org the first `retrieve preview` created it |
| `deploy report --use-most-recent` shows an old deploy | seen on an earlier run: it reports the CLI's last remembered job | pass `--job-id` |
| "Updating Source Tracking: Skipped" after deploy | observed; tracking was not enabled on the target | the target SourceMember rows are the proof |

---

## 9. Appendix

### All commands, in order

```bash
# setup
sf project generate -n proj && cd proj
git init -b main && git add -A && git commit -m "empty project"
git checkout -b feature/ci_neww
sf org enable tracking -o st-dec2

# 1  look
sf data query --use-tooling-api -o st-dec2 -q "SELECT RevisionCounter, MemberName, IsNewMember, IsNameObsolete FROM SourceMember WHERE MemberName LIKE '%Ci_Neww%'"
sf org list metadata -m CalculatedInsight -o st-tgt
sf data query --use-tooling-api -o st-tgt  -q "SELECT RevisionCounter, MemberName FROM SourceMember ORDER BY RevisionCounter DESC LIMIT 1"

# 2  preview  3  retrieve
sf project retrieve preview -o st-dec2
sf project retrieve start   -o st-dec2 -m "CalculatedInsight:default.Ci_Neww"

# 4  commit  5  diff
git add force-app && git commit -m "Ci_Neww from dec2"
git diff --name-status main..feature/ci_neww

# 6  deploy list  7  preview  8  deploy  9  status
cat > delta.xml  # (contents in section 4, step 6)
sf project deploy preview -x delta.xml -o st-tgt
sf project deploy start   -x delta.xml -o st-tgt
sf project deploy report  -o st-tgt --job-id <id>

# 10 verify
sf org list metadata -m CalculatedInsight -o st-tgt
sf data query --use-tooling-api -o st-tgt  -q "SELECT RevisionCounter, MemberName, IsNewMember, IsNameObsolete FROM SourceMember WHERE MemberName LIKE '%Ci_Neww%'"
sf data query --use-tooling-api -o st-dec2 -q "SELECT RevisionCounter, MemberName FROM SourceMember WHERE MemberName LIKE '%Ci_Neww%'"
```

### Project layout after the run

```
proj/
├── .git/                      local git history (commit 05bad6a)
├── .gitignore                 ignores .sf/, .sfdx/
├── .sf/orgs/<orgId>/          CLI memory, one folder per org
│   ├── maxRevision.json       the pointer file
│   └── localSourceTracking/   hidden shadow git used for conflict detection
├── sfdx-project.json          declares force-app as the package directory
├── delta.xml                  the deploy list
└── force-app/main/default/d360/dataspace/default/calculatedInsights/
    ├── Ci_Neww.json
    └── Ci_Neww.meta.json
```

### Honest limits of this example

- One component, created fresh in the target. The update path (section 7) was **not** run.
- The target's pointer file has no Ci_Neww entry after the deploy; the SourceMember rows are the evidence.
- Counter values are specific to these orgs; the behaviour (up-only, per-org) is the point.
