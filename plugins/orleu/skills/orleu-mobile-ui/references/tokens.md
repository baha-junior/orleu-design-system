# Өрлеу Mobile — токены (переменные и стили)

Источник: Figma-файл `6a7bCTz0RfdCPfkd9CYeN3` («Mobile Application»), страница **Foundations**.
Ключи нужны для `figma.variables.importVariableByKeyAsync(key)` / `figma.importStyleByKeyAsync(key)` — работают из других файлов **только после публикации библиотеки**. Внутри этого файла ищите переменные по имени (`getLocalVariablesAsync()`).

## Коллекции

| Коллекция | Режимы | Публикуется | Назначение |
|---|---|---|---|
| `Primitives` | Value | нет (hidden) | Палитра. В макетах напрямую **не** применять |
| `Theme` | Light (Dark — см. ниже) | да | Цветовые роли — единственное, что применяется к слоям |
| `Dimensions` | Mobile | да | Отступы, радиусы, размеры |
| `_legacy / Өрлеу Foundations` | — | нет (hidden) | Старые переменные до системы. Не использовать |

## Theme — цветовые роли

| Переменная | Light → примитив | Dark (план) | Scopes | Когда | Key |
|---|---|---|---|---|---|
| `text/primary` | gray/700 #3F3F3F | gray/50 | Text | Основной текст, заголовки | `08109d0fea25fa8af348d2fb5d92599e39608ec9` |
| `text/secondary` | gray/500 #6B6B75 | gray/300 | Text | Подписи, мета (4.5:1) | `5da6caca2e7db0c54ed238d2c88e9a046bbb9a67` |
| `text/disabled` | gray/400 #9A9AA5 | gray/600 | Text | Неактивный текст | `14127f65d2b8f387637a0873d05f6ac9047b2a1f` |
| `text/on-accent` | gray/0 #FFFFFF | gray/0 | Text | Текст на accent/default | `1b4c3b10652b0e3f6cc768e1a35b09afe8b3fb87` |
| `text/accent` | indigo/600 #1E0094 | indigo/300 | Text | Ссылки, активные табы | `d71f4b6632a470f3f149629c01614d1d8d4586d7` |
| `icon/default` | gray/700 | gray/100 | Stroke, Shape fill | Иконки по умолчанию | `3db2f805a50db7d84e40b7eef1f1b9405a3d04cc` |
| `icon/secondary` | gray/500 | gray/400 | Stroke, Shape fill | Chevron, вспомогательные | `decf5f0dff0cbbc907523d53dd71e9200b5522e1` |
| `icon/accent` | indigo/600 | indigo/300 | Stroke, Shape fill | Активная иконка | `2c92c060efe26eb8a6ebb513a3f764fea4d33637` |
| `icon/on-accent` | gray/0 | gray/0 | Stroke, Shape fill | Иконка на акценте | `f1aed039bf108a68ebadbe66b01f68e6fe94bbab` |
| `surface/page` | gray/0 | gray/950 | Frame fill | Фон экрана | `5e8699b6840adca23e17c73576586833080c6c56` |
| `surface/card` | gray/0 | gray/900 | Frame/Shape fill | Карточки, поля, листы | `7508db9b75f974092411d245b16a225741d3d5e4` |
| `surface/subtle` | gray/50 #F7F7FA | gray/800 | Frame/Shape fill | Плашки, второстепенный фон | `2d3b26f2e2b39a081658c2423357b6bd28a35659` |
| `surface/accent-subtle` | indigo/50 #F2F0FF | indigo/900 | Frame/Shape fill | Выбранное, мягкий акцент | `c3126669da5aeb235332a3f709099fe5aa4c44d1` |
| `border/default` | gray/200 #E4E4EA | gray/700 | Stroke | Поля, разделители | `c92dffe868a99ecc51fe1c64c899932e195f6ad5` |
| `border/strong` | gray/300 #D0D0D8 | gray/600 | Stroke | Checkbox, radio, switch off | `5392e7239d28e2eea127a09f1c8dc38b364e856f` |
| `accent/default` | indigo/600 #1E0094 | indigo/400 | Fill, Stroke | Primary, focus, прогресс | `00e698363be4278798180797f08c4cd0e63048eb` |
| `accent/pressed` | indigo/700 #170073 | indigo/500 | Fill, Stroke | Нажатое состояние | `b6ebc505731099bf97f14ee43f4879518fcdd267` |
| `accent/disabled` | gray/200 | gray/800 | Fill | Фон неактивной Primary | `6b32511b37447dac8a7d790a20d7fe5706edd72a` |
| `status/success` | green/600 #169A4C | green/400 | Text, Fill, Stroke | Успех, верный ответ | `46f6e155f8ffff933be63cda67fd10bbf82e1a4a` |
| `status/success-surface` | green/50 | green/900 | Fill | Фон успеха | `754f700e086fef8bc33a6c61ffc7b5f066ae8f22` |
| `status/error` | red/600 #B91C1C | red/400 | Text, Fill, Stroke | Ошибка | `9d9c5631d14db723300123195af694c8af9eca94` |
| `status/error-surface` | red/50 | red/900 | Fill | Фон ошибки | `0719015df56b988c219b86175de6acff63dcdf0c` |
| `status/warning` | amber/700 #854D0E | amber/400 | Text, Stroke, Shape | Дедлайн, предупреждение | `2b60e835fcf27b2f330d55432c5f4e97241de2a4` |
| `status/warning-surface` | amber/50 | amber/900 | Fill | Фон предупреждения | `53fe60f20404e6c7c8a902bf2f58bdffcb8d9d83` |
| `rating/star` | amber/500 #F5A30A | amber/500 | Shape, Text | Звёзды рейтинга | `eb90f90bc072551c885937f26f50f89fdd952f6f` |
| `overlay/scrim` | black 50% | black 50% | Fill | Под bottom sheet / modal | `1e3a5cb58d65064955c145276126af1c779c724f` |

**Dark:** Starter-план Figma разрешает 1 режим. Колонка «Dark (план)» — готовые алиасы: после Figma for Education добавьте режим `Dark` в `Theme` и проставьте их.

## Primitives (палитра, hidden)

| Семейство | Шаги |
|---|---|
| indigo | 50 #F2F0FF · 100 #E6E1FF · 200 #C9BFFF · 300 #A08CFF · 400 #6E52F0 · 500 #3F1FCC · **600 #1E0094 (бренд)** · 700 #170073 · 800 #100052 · 900 #0A0033 |
| gray | 0 #FFFFFF · 50 #F7F7FA · 100 #F0F0F4 · 200 #E4E4EA · 300 #D0D0D8 · 400 #9A9AA5 · 500 #6B6B75 · 600 #55555E · 700 #3F3F3F · 800 #2A2A33 · 900 #1A1A22 · 950 #0F0F14 |
| green | 50 #F0FDF4 · 400 #4ADE80 · 600 #169A4C · 900 #0B3B20 |
| red | 50 #FEF2F2 · 400 #F87171 · 600 #B91C1C · 900 #450A0A |
| amber | 50 #FEFCE8 · 400 #FBBF24 · 500 #F5A30A · 700 #854D0E · 900 #422006 |
| alpha | black-50 = rgba(0,0,0,.5) |

## Dimensions (режим Mobile)

| Переменная | Значение | Scope | Когда | Key |
|---|---|---|---|---|
| `space/0` | 0 | Gap | — | `2d6182a32c7934bb52cc4bed8c9446b79146a3d3` |
| `space/4` | 4 | Gap | Иконка ↔ текст в мете | `99d80efc699641f451851d54bc4745acaa2678d3` |
| `space/8` | 8 | Gap | Внутри групп, label ↔ field | `4d7bfdc2b503801bfe46818de0601f08b4e54810` |
| `space/12` | 12 | Gap | Карточки, list item | `7cec3dcb7265cec8f08d3e403cbc17dfb99f7a47` |
| `space/16` | 16 | Gap | Между полями, секции на Home | `369be15ddc9362bf12bb3d5ee2f98eb810addead` |
| `space/24` | 24 | Gap | Между блоками экрана, padding Button L | `320efd6c04ce647969b22257c6b6e705e4885994` |
| `space/32` | 32 | Gap | Крупные разрывы | `f7d7fcc9d4f891b563a6b8caa4838f086257f8c1` |
| `space/48` | 48 | Gap | Отступ над заголовком экрана | `a516d1fc780496ae943418af8be42fde392552f2` |
| `radius/8` | 8 | Corner radius | Chip-иконки, badge, thumbnail, checkbox | `cdce72ba8e140180d4e3795cb7a6071dc3369766` |
| `radius/12` | 12 | Corner radius | Кнопки, поля, карточки, toast | `fbce1dd8d0d2ce692ac6078b0651e319309cf410` |
| `radius/16` | 16 | Corner radius | Bottom sheet, баннеры, обложки | `dd86c23cef23de99e1bdbf13fb7027b04d7aaec4` |
| `radius/full` | 999 | Corner radius | Аватар, chip, switch | `3fe041d159d301db175838a12f599d763109b49d` |
| `size/control-m` | 40 | Width/Height | Button M | `af50ca1253e111b802751b1af3a4adf4fcc7da56` |
| `size/control-l` | 48 | Width/Height | Button L, Input (основной на мобиле) | `3228c0af0732074f173ae2b2202c09c8dc0de63f` |
| `size/touch-min` | 44 | Width/Height | Мин. зона нажатия | `ab6760b8c2d485eb3f55250199f527bebf868562` |
| `size/icon` | 24 | Width/Height | Иконка | `2b58007aa8773c7338126a8cbee42471d5cea72b` |
| `size/screen-gutter` | 20 | Gap | Боковой отступ экрана | `5fba4c92174ca587576fdf6057a1946f30189114` |

## Текстовые стили (Roboto)

| Стиль | Размер/строка | Начертание | Когда | Key |
|---|---|---|---|---|
| `Heading/H1` | 28/32 | Bold | Заголовок экрана (вход, онбординг, результат) | `2c749ac345e4523c31333f73942607454ef80053` |
| `Heading/H2` | 22/28 | Bold | Заголовок раздела, App bar Large, баннер | `389394f483d5c02269ea0dcc1aa640e53feaa551` |
| `Heading/H3` | 18/24 | Medium | Заголовок секции/карточки, App bar Back | `e65f1739d7e6071524f51147fb250b46fcb92d38` |
| `Body/M` | 16/24 | Regular | Основной текст, значения полей | `349be7713ed562622a1b1fcfcadd4021547d79b3` |
| `Body/S` | 14/20 | Regular | Описания, подзаголовки | `fa1c7ba3b0690ffc407b5e9954ca672a6e8df8b2` |
| `Label/L` | 16/24 | Medium | Button L, Tabs, заголовок карточки | `49536b73ce2679884a1c77bcb91840afb13a3404` |
| `Label/M` | 14/20 | Medium | Button M, chip, подписи полей | `a6620574583c97b311ce6f0fe2488f5d5c940bdf` |
| `Caption` | 12/16 | Regular | Мета, время, счётчики, tab bar | `526cd7273cef4a3929566a321b6f26e150074e79` |

Старые стили Inter переименованы в `_legacy/*` — не использовать.

## Эффекты

| Стиль | Значение | Когда | Key |
|---|---|---|---|
| `Elevation/Card` | drop shadow 0/2, blur 16, 8% | Карточки курсов | `f48a94c65ac21390e11dd4bacb35c8a60601f1f9` |
| `Elevation/Sheet` | drop shadow 0/−4, blur 24, 12% | Bottom sheet, Tab bar | `e28351f7c1223b8693c60a81320a1a0f50c299d4` |
