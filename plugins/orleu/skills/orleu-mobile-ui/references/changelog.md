# Changelog

## 1.1.0 — 2026-12-12
- 4 новых компонента: Page indicator, Answer option, Message bubble, Stat card (итого 23).
- Секция «Өрлеу App v2 — барлық экрандар»: 40 экранов полного приложения из системы + прототип.
- Правила по итогам сборки 40 экранов:
  - шкала отступов только `space/0·4·8·12·16·24·32·48` — `space/20` не существует (боковой отступ экрана = `size/screen-gutter`);
  - сложный bottom sheet (фильтр) собирается локально из токенов: handle + заголовок + экземпляры Chip/Radio/Checkbox + Button; компонент Bottom sheet — для простых подтверждений;
  - нижняя панель с ценой: горизонтальный auto layout, `surface/card` + `Elevation/Sheet`, padding-bottom 34;
  - статьи блога — локальная строка (миниатюра 80 + Label/L + Caption), не Course card;
  - ссылка Tab bar на текущий экран не нужна (прототип её отклоняет).

## 1.0.0 — 2026-12-11
- Первая версия скилла.
- Figma: страницы Foundations / Components / Screens (Starter-план — максимум 3 страницы, разделы гайда оформлены секциями).
- Токены: Primitives (36), Theme (26 ролей, режим Light), Dimensions (17). 8 текстовых стилей Roboto, 2 стиля теней.
- 50 иконок (outline 1.5, 24×24).
- 19 компонентов: Button, Input, Checkbox, Radio, Switch, Chip, Badge, Avatar, Progress bar, List item, Course card, Section header, App bar, Tabs, Tab bar, Status bar, Bottom sheet, Toast, Empty state.
- 5 эталонных экранов в Templates (Sign in, Home, Course, Profile, Empty).
- Правила по итогам теста: в вертикальном auto layout после `resize()` возвращать высоте Hug (иначе слои сжимаются до 10 px); Tab bar ставить по низу экрана после изменения размеров.
