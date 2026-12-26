# Search Prior Work

A Codex skill for finding existing projects and papers before choosing an approach. It repeats the check when a task takes a new direction and reuses earlier findings where they still apply.

**[Read the skill](skills/search-prior-work/SKILL.md) · [Automatic trigger rule](AGENTS.md) · [中文使用说明](#中文使用说明)**

## What counts as a new branch?

Imagine asking Codex to design a local photo library.

| Decision | What Codex should check |
| --- | --- |
| Find copies that have been resized or recompressed | Existing photo managers, image fingerprints, independent evaluations and false matches on similar shots |
| Let people recover accidentally deleted photos | Trash specifications, retention policies, original paths and restore conflicts |
| Rename a button in the recovery dialog | Reuse the existing decision and make the edit directly |

The first search can inform the matching algorithm. It says little about recovering files. The second decision deserves its own search even if both arrive in one request.

## Install in Codex

1. [Download the repository](https://github.com/ilovemiku520/search-prior-work/archive/refs/heads/main.zip) and extract it, or clone it with `git clone https://github.com/ilovemiku520/search-prior-work.git`.
2. Copy the entire [skills/search-prior-work](skills/search-prior-work) folder into `~/.codex/skills/`. On Windows the resulting file should be `%USERPROFILE%\.codex\skills\search-prior-work\SKILL.md`.
3. For automatic checks, **append** the [AGENTS.md section](AGENTS.md) once to `~/.codex/AGENTS.md` for all projects or to the project's `AGENTS.md` for one project. Preserve existing instructions. If you installed the skill elsewhere, update the path in that section.
4. Start a fresh Codex session. Ask normally, or invoke `$search-prior-work` explicitly.

## Try it

> Design a photo library that groups resized copies and lets users undo an accidental deletion. Give me a short plan only.

Inspect the tool history. Look for separate coverage of matching and recovery, primary sources opened before recommendations, and a plan that respects the requested scope. For a negative control, ask for a literal translation of a supplied sentence. That alone should need no search.

## How it works

- Search by the underlying problem, then try alternate terminology and adjacent fields. Check local work, code, registries, standards, and research literature. Follow citations and links between papers and implementations.
- Compare the strongest match with another approach. Check assumptions, failure cases, and what has actually been demonstrated. Explain the gap that changes the decision, then continue the task.
- Respect offline requests and keep sensitive material out of public queries. When public search is unavailable, use permitted evidence and identify consequential gaps.

This is an instruction-based skill. Coverage depends on the model, available tools, and source access. A search with no close match cannot establish novelty.

## 中文使用说明

将 [技能目录](skills/search-prior-work) 整体复制到 `~/.codex/skills/`，把 [AGENTS.md 中的规则](AGENTS.md) 追加到用户级或项目级的 `AGENTS.md`，保留已有内容。新开会话后，用中文、英文或其他语言正常提问即可。

例如，直接说“帮我设计一个本地相册，既要识别压缩过的重复照片，也要支持误删恢复”。可以在工具记录里检查 Codex 是否分别查了图片识别与文件恢复的已有方案。中途出现新问题时补查，已有结论能用就复用。

## License

Original contributions are licensed under [MIT + NO CLAUDE (MITNC-1.0)](LICENSE).
