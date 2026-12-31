# Дизайн-скиллы для ИИ-агентов

Настоящие файлы лежат в `.agents/skills/`. В `.claude/skills/` только ссылки
(symlink) на них для Claude Code. Правьте и обновляйте только `.agents/skills/`.

| Набор | Папки | Источник | Коммит |
|---|---|---|---|
| Impeccable 4.13.22 | `impeccable` | https://github.com/pbakaus/impeccable (`.agents/skills`) | `98b3a9d` |
| UI UX Pro Max | `ui-ux-pro-max` | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (`.claude/skills/ui-ux-pro-max`, без тестов) | `c5bf3c9` |
| Taste Skill 2.6.0 | `design-taste-frontend` | https://github.com/Leonxlnx/taste-skill (компактная сборка `node tools/pack.mjs`) | `033b4aa` |
| Emil Kowalski | остальные 17 папок | https://github.com/emilkowalski/skills (`skills/`) | `3ee2f06` |

Лицензии: `.agents/licenses/`.

Что нужно для скриптов: `ui-ux-pro-max` — Python 3; `design-taste-frontend` —
Node 22+ и Chrome/Edge; `impeccable` при первом запуске скачивает свой движок с
GitHub Releases (с проверкой SHA-256) в `~/.impeccable/bin/`.
