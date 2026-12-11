# Өрлеу Mobile — компоненты (ключи и свойства)

Файл `6a7bCTz0RfdCPfkd9CYeN3`, страница **Components** (у каждого компонента своя секция с документацией).

**Как вставлять:**
- В этом файле: `const set = await figma.getNodeByIdAsync('<node id>')` → `set.defaultVariant.createInstance()` (или `set.createInstance()` для одиночного компонента) → `instance.setProperties({...})`.
- Из другого файла (только после публикации библиотеки): `figma.importComponentSetByKeyAsync(key)` / `figma.importComponentByKeyAsync(key)`.
- Варианты переключаются тоже через `setProperties({ Variant: 'Primary', Size: 'L' })`.
- Ключ текстового/булевого свойства пишется **полностью**, с суффиксом: `'Label#2220:0'`.

## Действия и ввод

| Компонент | Тип | Node id | Key | Варианты | Свойства |
|---|---|---|---|---|---|
| **Button** | set | 2220:124 | `ab11d656cd0ea00313ed3ffcf656c57f23be0833` | Variant: Primary · Secondary · Ghost; Size: L · M; State: Default · Pressed · Disabled | `Label#2220:0` (text), `Show Icon Left#2220:19` (bool), `Icon Left#2220:38` (swap), `Show Icon Right#2220:57` (bool), `Icon Right#2220:76` (swap) |
| **Input** | set | 2220:175 | `f6ef1b27585938e96028f0266525704834a2f215` | State: Default · Focus · Error · Disabled | `Label#2220:95`, `Value#2220:100`, `Helper#2220:105` (text); `Show Label#2220:110`, `Show Helper#2220:115`, `Show Icon Left#2220:120`, `Show Icon Right#2220:130` (bool); `Icon Left#2220:125`, `Icon Right#2220:135` (swap) |
| **Checkbox** | set | 2220:206 | `7bdb0b54c94113b11a38fae050949ead3fb609b3` | Checked: True · False; Disabled: False · True | `Label#2220:140` (text), `Show Label#2220:145` (bool) |
| **Radio** | set | 2220:228 | `d8cc12c461350a6a727646d4f2caa3fa1c17d7fe` | Selected: True · False | `Label#2220:150` (text) |
| **Switch** | set | 2220:247 | `da2e2601e67eddcee785232740ff67a9474108b7` | On: True · False | — |
| **Chip** | set | 2220:270 | `f6d900f188bedec17bde0689fb4a275ad081a3ab` | Selected: True · False | `Label#2220:153` (text), `Show Icon#2220:156` (bool), `Icon#2220:159` (swap) |

## Отображение данных

| Компонент | Тип | Node id | Key | Варианты | Свойства |
|---|---|---|---|---|---|
| **Badge** | set | 2220:295 | `726b688ca1514ffa15917cf402c5e888cce8ffd4` | Tone: Accent · Success · Warning · Error · Neutral | `Label#2220:162` (text) |
| **Avatar** | set | 2220:319 | `059436a4a9707fa2f4eadcdbff0dda75ebd59ad1` | Size: S(32) · M(40) · L(64); Type: Initials · Image | `Initials#2220:168` (text). Для Image меняйте fill |
| **Progress bar** | set | 2220:343 | `632b297e1d390cbb699af139a7514d1fa52c3575` | Value: 0 · 25 · 50 · 75 · 100 | Растягивайте Fill |
| **List item** | set | 2221:47 | `130dd0452d31147d4ff0b4af886abc74f79ea1da` | Trailing: Chevron · Switch · Value · None | `Title#2221:0`, `Subtitle#2221:5`, `Value#2221:25` (text); `Show Subtitle#2221:10`, `Show Icon#2221:15` (bool); `Icon#2221:20` (swap) |
| **Course card** | set | 2221:82 | `abca1b02d9314cfe2a287e050224dd46f6fcea9c` | Layout: Vertical (230) · Horizontal (374) | `Title#2221:30`, `Meta#2221:33` (text); `Show Progress#2221:36` (bool). Картинка — fill слоя `image` |
| **Section header** | component | 2221:97 | `810f47df9f871ac678bab054a31c4034f0c16188` | — | `Title#2221:39`, `Action#2221:40` (text); `Show Action#2221:41` (bool) |
| **Empty state** | component | 2221:346 | `ea5fbb955adf9aa3ef81bfc045e22b7860349d3e` | — | `Title#2221:75`, `Description#2221:76` (text); `Show Action#2221:77` (bool); `Illustration#2221:78` (swap). Кнопка внутри — вложенный Button |
| **Toast** | set | 2221:331 | `408fc070e2afdb8a2c50c6e44e1638ade9a9f528` | Tone: Success · Error · Info | `Message#2221:71` (text) |

## Навигация и каркас экрана

| Компонент | Тип | Node id | Key | Варианты | Свойства |
|---|---|---|---|---|---|
| **Status bar** | component | 2221:262 | `0a3023512709f7f27660f5fdd032a9f3d231c6d9` | — | 414×44, не менять |
| **App bar** | set | 2221:128 | `e61804a2c2c7bd9d3771ce7535b54a26c34126ed` | Variant: Back · Large | `Title#2221:42` (text); `Show Action 1#2221:45`, `Show Action 2#2221:51` (bool); `Action 1#2221:48`, `Action 2#2221:54` (swap) |
| **Tabs** | set | 2221:164 | `8cccc7a52442c0f343c71550053f3359356988df` | Active: 1 · 2 · 3 | `Tab 1#2221:57`, `Tab 2#2221:61`, `Tab 3#2221:65` (text) |
| **Tab bar** | set | 2221:247 | `f847a3213ce79db464715d7b6a4637e23ad3cb8a` | Active: Home · Courses · Blog · Profile | — (подписи: Басты бет, Курстарым, Блогтар, Профиль) |
| **Bottom sheet** | component | 2221:284 | `659db18d45b5b37e94ac04e119bdf3f662964fb5` | — | `Title#2221:69` (text), `Show Secondary#2221:70` (bool). Контент — в слой `content`; кнопки `primary`/`secondary` — вложенные Button |

## Добавлено в 1.1.0

| Компонент | Тип | Node id | Key | Варианты | Свойства |
|---|---|---|---|---|---|
| **Page indicator** | set | 2241:68 | `c1b5faaa2d9ddaaa223085d2f71735d47dc63af2` | Active: 1 · 2 · 3 | — (онбординг) |
| **Answer option** | set | 2241:99 | `55490b8e90f183b4035a5ace0c9ee754591579e3` | State: Default · Selected · Correct · Wrong | `Label#2241:0` (text). Тест, выбор тарифа/способа оплаты |
| **Message bubble** | set | 2241:118 | `fd20229127cfdfff936f92c0db85ae273bbc2828` | Sender: AI · User | `Message#2241:5` (text). User — оборачивать в строку с выравниванием вправо |
| **Stat card** | component | 2241:133 | `9cb8cd5faa2ee163491b6a2667f23b1098e44045` | — | `Value#2241:8`, `Label#2241:9` (text); `Icon#2241:10` (swap). Ширина 181 — по 2 в ряд |

## Готовое приложение (страница Screens, секция «Өрлеу App v2 — барлық экрандар», id 2242:769)

40 экранов, собранных только из системы, со связанным прототипом (старт — «Онбординг»). Перед новым экраном найдите похожий здесь и повторите его композицию.

| Ряд | Экраны |
|---|---|
| 1 · Кіру және онбординг | Онбординг, Қызығушылықтар, Кіру, Тіркелу, Құпия сөзді ұмыттым, Растау коды, Жаңа құпия сөз |
| 2 · Каталог және курс | Басты бет, Іздеу нәтижелері, Сүзгі (bottom sheet), Категория, Курс туралы, Курс · Дәрістер, Пікірлер, Оқытушы |
| 3 · Оқу процесі | Курстарым, Курстарым · бос, Сабақ · видео, Тест, Тест нәтижесі, Сертификат, Жүктеулер |
| 4 · Төлем және Premium | Төлем, Төлем сәтті, Premium, Тікелей эфирлер |
| 5 · Профиль және прогресс | Профиль, Профильді өңдеу, Баптаулар, Хабарландырулар, Статистика, Жетістіктер, Көшбасшылар, Көмек орталығы |
| 6 · Блог, AI және қосымша | Блогтар, Мақала, AI-көмекші, Сақталғандар, Интернет жоқ, Үй тапсырмасы |

Пользователь в макетах — владелец продукта: «Бақдәулет Қайратұлы» (аватар «БҚ», приветствие «Сәлем, Бақдәулет!»). Остальные люди (отзывы, рейтинг, преподаватели) — вымышленные.

## Templates (страница Screens, секция Templates)

Эталонные экраны, собранные только из системы — используйте как образец композиции.

| Экран | Node id |
|---|---|
| Кіру (Sign in) | 2222:483 |
| Басты бет (Home) | 2222:579 |
| Курс · Дәрістер (Course) | 2222:710 |
| Профиль (Profile) | 2222:797 |
| Курстарым · бос (Empty) | 2222:945 |

Секции `Archive / …` на странице Screens — старые версии до системы. Не копируйте из них.
