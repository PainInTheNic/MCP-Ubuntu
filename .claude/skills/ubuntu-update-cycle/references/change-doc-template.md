# Change Management documentation

## Where it lives

Google Drive, via the Drive MCP tools (`search_files`, `create_file`, etc.). The
`change-management` skill (`~/.claude/skills/change-management`) is the source of truth for
folders, numbering and naming; this file keeps the patch-cycle specifics.

- **View** (Plex, Portal, PostgreSQL): **Home Lab > Change Management > 2026** — folder ID
  `1YcAyiuJxiTKkr_uLY6sfTn0WuOPY52o5`, titles `CHG-YYYY.MM.DD-NNN …`.
- **Rex** (Rex-PostgreSQL): **Home Lab > Change Management > Rex > 2026** — folder ID
  `11pRN6VSPrqvz6vSTLaJd59V1_KWdMdJq`, titles `CHG-REX-YYYY.MM.DD-NNN …`, own sequence.

All records sit directly in the year folders; there are no month subfolders.

**The Drive connector available here is read/create only** — no edit, update, delete,
or trash tool. Get a doc right before creating it; if you need to fix one after the
fact, you have to file a corrected record that says what it replaces. **Nic does not
trash documents** (2026-11-23), so the superseded one stays in the folder for good: never
ask Nic to trash it. That's why the sequence-number check below and the proofing in the
`change-management` skill are not optional. Every mistake becomes a permanent extra
record.

## Find the next sequence number — always, before creating anything

Other automated processes file docs in this folder too, and so does Nic himself. **Do
not assume you are the first thing writing to today's date.** Query by creation time,
not by title:

```
parentId = '1YcAyiuJxiTKkr_uLY6sfTn0WuOPY52o5' and createdTime > 'YYYY-MM-DDT00:00:00-04:00'
```

Take the highest `-NNN` found for today's date and use the next one. If this comes
back empty and you're not confident that's real (Drive's `title contains '2026.08.20'`
style dotted-date search is known to be unreliable and can miss real siblings), widen
the `createdTime` window by a few days to sanity-check the pattern, and lean on
whatever Nic tells you directly if he states a number — he's looking at the actual
folder UI, which is more trustworthy than an API search here.

## Filename convention

```
CHG-YYYY.MM.DD-NNN Title In Title Case        (View)
CHG-REX-YYYY.MM.DD-NNN Title In Title Case    (Rex)
```

- Dots in the date, not dashes.
- `NNN` is a 3-digit sequence, reset per day, starting at `001`.
- **Filenames now carry the prefix** (`CHG-` for View, `CHG-REX-` for Rex), matching the
  H1, per the `change-management` skill (2026-10-11). Older patch records without it stay
  as they are.
- Title is a short, plain-English description of what changed.

## Document structure

Create via `create_file` with `contentMimeType: text/markdown` — Drive auto-converts
it to a Google Doc. Note: Google's markdown importer flattens fenced code blocks into
plain lines with escaped `#`/backslashes, and tables render with a blank header row
above the bold labels. This matches the existing house style in the folder; don't
fight it.

**One exception that does need handling:** the importer treats `:Lock:` as an emoji
shortcode, so `DPkg::Lock::Timeout=120` comes out garbled as `DPkg:ð:Timeout=120`
(seen in CHG-2026.09.23-001; Nic fixed it by hand). Other `::` options like
`Dpkg::Options::` survive fine. **Only write `DPkg::Lock::Timeout=120` inside a fenced
code block** (the section 3 command listing). That came through intact in
CHG-2026.09.24-001. Never put it in prose, a table cell or inline backticks. The
inline-backtick version has never been tested.

**Underscores in table cells get mangled.** In CHG-2026.09.24-001, a table cell
containing `/plex_unas` came out as `/plex\_unas`, with a visible backslash. In
prose, bullets and fenced code blocks, underscores display fine. So keep table cells
free of anything with `_` in it (paths like `/plex_unas`, `pg_isready`,
`DEBIAN_FRONTEND`, tool names). Write the cell without it (e.g. "2/2 CIFS mounts")
and put the exact name in a bullet or sentence under the table.

**This is a one-shot write.** Nic does not want to hand-fix docs after the fact. Before
creating, re-scan the markdown for the two hazards above. After creating, read the
doc back with `read_file_content` and search for `ð`, other mojibake, or stray `\_`
outside code. If anything still slipped through, add the pattern to this section so
the next run avoids it. Mention it in the report, but don't ask Nic to fix it.

The `create_file` `content` parameter must be **base64-encoded**. Plain markdown is
rejected with "The file content is not a valid base64 string." Write the markdown to a
scratchpad file and encode it with `base64 -i <file> | tr -d '\n'`.

Use this exact skeleton:

```markdown
# CHG-YYYY.MM.DD-NNN: <Title>

**Date:** YYYY-MM-DD
**Category:** Infrastructure (or Infrastructure / Security, Infrastructure / Database, etc.)
**Risk Level:** Low | Low-Medium | Medium (see guidance below)
**Status:** Completed
**Performed By:** Claude Code (AI Agent) via ubuntu-mcp-server
**Approved By:** Nic

## 1️⃣ Description & Background

What was pending and why, in plain terms. Note anything unusual: phasing overrides,
a kept-back package you had to dist-upgrade around, an execution-strategy change
(e.g. full-parallel instead of the default canary-then-parallel) and why.

## 2️⃣ Changes Made

A per-server table: packages, before/after versions, result, reboot required y/n.
List the actual package set and version deltas. Note any service restarts
(`needrestart`'s output tells you exactly what it bounced) and any config files
touched.

## 3️⃣ Commands Executed (CLI-Style)

The actual commands run, generalized slightly (drop nonce/marker noise) so a human
could follow along and re-run them if needed.

## 4️⃣ Verification & Validation

The concrete evidence each host came back healthy: reboot flag cleared, kernel
version, `systemctl is-system-running`, `--failed` output, and the per-host service
check from `references/servers.md` (Plex media mounts, Portal Apache, PostgreSQL
`pg_isready` + table count, and the same `postgresql@18-main` / `pg_isready` / table
count on Rex-PostgreSQL). Show actual output, not just "verified". If Rex was stopped
before finishing, say exactly where it was left; the "Stop and report" rule in
`SKILL.md` lists the cases.

## 5️⃣ Regression Risk & Rollback Plan

Name the real risks for *this specific change* (a glibc bump carries different risk
than a MOTD config package) and how they were mitigated or ruled out. Include an
actual rollback command using the old version numbers — `apt-get install
pkg=<old-version>`, plus `sudo reboot` if glibc/kernel was involved. When Rex took
part, cover its link too: any outage or Tailscale toggles during the run, and the fact
that Plex isn't a canary for Rex (Rex runs a different Ubuntu release).

---

*Document generated by Claude Code — YYYY-MM-DD HH:MM TZ*
```

Get the timestamp for the footer from an actual server (`date '+%Y-%m-%d %H:%M %Z'`)
rather than guessing — session clocks and server clocks can disagree, and dating
correctly matters for the sequence-number check on any future doc filed the same day.

## Risk level guidance

- **Low:** routine library/tooling patches, no kernel, no reboot, or a reboot that's
  purely a formality (e.g. firmware blobs with no service impact).
- **Low-Medium:** a kernel or glibc update requiring a real reboot on one or more
  hosts, run with the default canary-then-parallel staging.
- **Medium:** the same, but run fully in parallel across the three home hosts at once (the
  staged safety margin was intentionally skipped) — say so explicitly in both the
  background section and the risk section, don't just pick "Medium" without
  explaining why.
