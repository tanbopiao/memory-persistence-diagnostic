# Memory Persistence Diagnostic

[中文](README.md) | English

Run a **read-only health check** on your AI working environment: which directories die with the sandbox, which survive a restart, where memory files live, whether outbound network works, and what quotas you got.

**Read-only and offline by default.** The report contains only paths, types, counts, and recommendations — never file contents — so it is safe to share.

## What problem it solves

The "cloud computer" of office AI platforms is essentially a temporary sandbox inside their ecosystem: no independent public IP, lifetime decided by the platform. What feels like "using a computer" is really renting a desk that can be wiped at any moment — the chat forgets mid-conversation and memory is lost when the sandbox is destroyed. That is not user error; it is structural.

This tool turns "can your environment actually hold on to your memory" into a report you can read.

## What it checks

- **Persistence map**: classifies every mount point as "lost on restart / likely destroyed with the instance / usually persistent / shared volume"
- **Memory directory inventory**: which volumes common agent memory directories (`~/.memory`, `~/memories`, `~/.claude`, etc.) live on, and how many files they hold
- **Instance signals**: uptime (too fresh usually means recently rebuilt) and container detection
- **Quotas**: memory cap and free disk — agents writing memory fail silently when space runs low
- **Outbound network** (optional `--net`): reachability of pypi / github / huggingface / npm / openai
- **Cross-restart probe** (`--plant` / `--check`): plant random markers, then after a restart measure which directories actually survived
- **Before/after comparison** (`--compare old-report.json`): compare two checkups by stable finding IDs — new / resolved / persistent

## Quick start (2 steps)

Requires Python 3.8+. **Zero dependencies** — pure standard library.

1. Point it at your project directory (defaults to the current directory):

   ```bash
   python memory_persistence_diag.py
   ```

2. Open the report `memory_diag_reports/memory_persistence_report.md` and address the high-severity items first.

Optional:

```bash
python memory_persistence_diag.py --net      # include outbound network checks
python memory_persistence_diag.py --plant    # plant probe markers before a restart
python memory_persistence_diag.py --check    # after restart, harvest and measure survival
python memory_persistence_diag.py --compare memory_diag_reports/memory_persistence_report.json
                                             # re-run after fixes: new / resolved / persistent
```

## Fix acceptance: finding IDs and before/after comparison

Every finding carries a stable ID (e.g. `HOME-EPHEMERAL`, `CWD-EPHEMERAL`, `MEMDIR-VOLATILE:<path>`, `DISK-LOW`) plus an estimated self-fix effort in person-hours. After fixing, re-run with `--compare previous-report.json` and the report lists:

- ✅ **Resolved** — present last time, gone now
- 🆕 **New** — appeared only in this run
- 🔁 **Severity change** — same issue, better or worse
- Everything else is **persistent** — keep working through the recommendations

Use "high-severity N→0" as the acceptance bar instead of a gut feeling that things "should be fixed now".

## Probe disaster-recovery design

Besides writing a planting record into the report directory, `--plant` also snapshots the registry into every planted directory (hidden file `.memory_probe_registry.json`). Even if the report directory dies with the sandbox, `--check` can recover the record from any surviving planted directory and complete the acceptance check.

## Not comfortable with the command line? Paste this to your AI

Paste this directly into your AI chat:

> Please check this environment's memory persistence: 1) list the current mount points and identify tmpfs or overlay types that are lost on restart; 2) check which mount point your memory directories (e.g. ~/.memory, ~/memories, or wherever you actually keep memory) live on; 3) report uptime and free disk space; 4) finish with a table of what is lost on restart vs. what survives, and where you recommend migrating long-term memory.

Running those steps gives your AI the core conclusions of this tool's report.

## Design rules

1. **Read-only and offline by default** — only reads the mount table, system quotas, and existing file locations.
2. **Probes write random markers only** — `--plant` tokens are random and contain no user data; `--check` deletes them after verification.
3. **The report is the deliverable** — Markdown + JSON dual format, containing only paths, types, counts, and recommendations.

## Field sample

Real output from a containerized sandbox (overlay root + virtiofs shared volume):

- High severity 1: working directory on overlay, lost when the instance is destroyed
- Info 5: home and memory directories on shared volume, 4 GB memory quota, 23 GB free disk, instance up 6.7 hours
- Probe round trip: 5 markers planted, all 5 harvested intact

## Reading the report

Findings are sorted 🔴 high → 🟡 medium → 🔵 low → ⚪ info, each with concrete recommendations. Typical conclusions:

- **Home/working directory on overlay or tmpfs** (high) — memory will not survive instance rebuilds; migrate first
- **Memory directory on shared volume / real disk** (info) — relatively safe; confirm with the probe
- **Free disk below 10%** (info) — agents writing memory will fail silently; clean up promptly

## Sharing the report

Send `memory_persistence_report.md` (or the JSON) back to us and we will provide a targeted persistence plan: rescue high-severity directories first, then add scheduled backups, then connect an external memory layer.

## License

MIT — see [LICENSE](LICENSE).

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">Huodou Cloud AIOS · Official site</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">More works · Portal</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by YUANSHU</sub></p>
<!-- PORTAL:END -->
