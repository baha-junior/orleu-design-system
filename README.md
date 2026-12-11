# Өрлеу Mobile — design system skill for Claude

Скилл учит Claude собирать мобильные экраны приложения **Өрлеу** (онлайн-курсы) в Figma только из компонентов, токенов и иконок дизайн-системы.

- Figma: файл «Mobile Application» (`6a7bCTz0RfdCPfkd9CYeN3`) — страницы Foundations / Components / Screens.
- Скилл: `plugins/orleu/skills/orleu-mobile-ui/SKILL.md` + `references/` (keys, tokens, icons, changelog).

## Установка

```
/plugin marketplace add baha-junior/orleu-design-system
/plugin install orleu@orleu-design-system
```

Перезапустите Claude Code. Скилл появится в `/plugin`.

Для работы с Figma подключите Figma MCP (официальный плагин Figma для Claude Code или `claude mcp add --transport http figma https://mcp.figma.com/mcp`).

## Обновление

```
/plugin marketplace update orleu-design-system
/plugin update orleu@orleu-design-system
```

## Как выпускать новую версию

1. Изменить `SKILL.md` / `references/`.
2. Поднять версию в `plugins/orleu/.claude-plugin/plugin.json` и в начале `description` в `SKILL.md` (1.0.0 → 1.0.1 мелкая правка, 1.1.0 новый раздел, 2.0.0 крупное изменение).
3. Добавить запись в `references/changelog.md`.
4. `git commit -m "Өрлеу Mobile 1.0.1: …"` и `git push`.
