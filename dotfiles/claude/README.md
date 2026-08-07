# Claude Code 個人設定の同期

`~/.claude/` 配下にある個人用グローバル設定のミラー。別PCでも同じ設定を使うために、このリポジトリで管理・同期する。

このディレクトリ自体は `.claude` という名前ではないため、この `todo` リポジトリを開いたときに Claude Code がプロジェクト設定として自動読み込みすることはない。

## 対応関係

| このリポジトリ | 反映先(各PCのホームディレクトリ) |
| --- | --- |
| `dotfiles/claude/CLAUDE.md` | `~/.claude/CLAUDE.md` |
| `dotfiles/claude/skills/workflow/SKILL.md` | `~/.claude/skills/workflow/SKILL.md` |

## 別PCへの反映方法

このリポジトリを clone した上で、上記の対応関係にしたがって `~/.claude/` 配下にコピー(またはシンボリックリンク)する。

```sh
mkdir -p ~/.claude/skills/workflow
cp dotfiles/claude/CLAUDE.md ~/.claude/CLAUDE.md
cp dotfiles/claude/skills/workflow/SKILL.md ~/.claude/skills/workflow/SKILL.md
```
