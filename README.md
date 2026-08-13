# codex-methodology

A personal Codex workflow methodology (个人 Codex 使用方法论): every request is echoed back first, matching skills are searched on GitHub (created if none matches), any new skill passes a security check, requirements are refined with superpowers, and only then code is written.

## Install

```bash
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo Mosquito-when/codex-methodology --path skills/codex-methodology
```

Or clone the repo and copy the `skills/codex-methodology` folder into `~/.codex/skills/`.

## Usage

- Applied by default: Codex echoes your request as a ≤15-line card and asks at most 3 clarifying questions before coding.
- Say 「跳过流程」/ "skip the process" for urgent requests.
- Request template: [skills/codex-methodology/references/request-template.md](skills/codex-methodology/references/request-template.md) (English) or [request-template.zh-CN.md](skills/codex-methodology/references/request-template.zh-CN.md) (中文).
- Full Chinese manual: [docs/methodology.zh-CN.md](docs/methodology.zh-CN.md).

## Files

```
codex-methodology/
  README.md
  LICENSE
  docs/methodology.zh-CN.md
  skills/codex-methodology/
    SKILL.md
    agents/openai.yaml
    references/request-template.md
    references/request-template.zh-CN.md
```

## License

MIT
