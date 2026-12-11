# Өрлеу Mobile — иконки

Страница **Foundations**, секция **Icons**. 50 компонентов.

- Стиль: **outline, stroke 1.5**, скругления round. Рамка 24×24, живая зона 20×20.
- Один векторный слой `vector` (flatten), stroke привязан к `icon/default`. Цвет меняйте переопределением stroke на роль `icon/*` (`icon/secondary`, `icon/accent`, `icon/on-accent`) или `status/*`, `rating/star`.
- Имя: `Категория / Название`. Категории: Arrows, Actions, Media, Status, Navigation, Objects.
- Размеры экземпляров: 24 (по умолчанию), 20 (внутри Button/Input), 16 (chip, мета, check в checkbox), 40 (Empty state).
- В компонентах иконка подставляется через **Instance swap** (`Icon Left`, `Icon`, `Action 1`…). Не рисуйте иконки сами и не берите из других наборов. Нет нужной иконки — скажите об этом и предложите ближайшую.

| Иконка | Node id | Key |
|---|---|---|
| Arrows / Arrow Left | 2219:350 | `a1b80e582280e8efbe5e3f20fe488646d3c7ee9e` |
| Arrows / Arrow Right | 2219:358 | `b795e9dbd7bda3441630f1cd6f08d39342227442` |
| Arrows / Chevron Right | 2219:366 | `335ae10f759e73ba9fbf5172140f74665bc3f914` |
| Arrows / Chevron Left | 2219:374 | `5d5823290dcd30685b352198933af139c58ab74f` |
| Arrows / Chevron Down | 2219:382 | `84a8b3a698e69474290130aed0776fb777ccd40c` |
| Arrows / Chevron Up | 2219:390 | `9952593845ae70a62b650f26188b3e747b71d202` |
| Actions / Search | 2219:399 | `bb2770e77e9871591c6b3744431ec346335e4fbf` |
| Actions / Filter | 2219:407 | `7d4e7cca470dcee0842ce34acced2cc105e5e996` |
| Actions / Close | 2219:415 | `072ea99893bda81372a7c54841bed0166e4489af` |
| Actions / Plus | 2219:423 | `7b1a2d2ff924ff5d620fa17a826dea0f9cc87aa0` |
| Actions / Download | 2219:431 | `0a25f22694a3fd259bf36c86c4d3e7fe2021e813` |
| Actions / Upload | 2219:439 | `744be69f8d0febb2fe129cf165e9968e9efff870` |
| Actions / Send | 2219:448 | `714690888543e451631e7c26f914317a25837cec` |
| Actions / Share | 2219:459 | `5b75cc435b6aadee716e75553f7ce53927015add` |
| Actions / Edit | 2219:468 | `fed5fb90ddb43c155170699a7d9c7682fde36bcc` |
| Actions / Bookmark | 2219:476 | `09f20a0b02d3b39c03190e66ad0c5087c7b7ae5a` |
| Actions / Heart | 2219:484 | `093bb2385240134f66d3b472e6f3ca47d789dcb4` |
| Actions / Copy | 2219:493 | `f43172e7b045f1e65f3ccf69e0b335bd9b5728f4` |
| Actions / Logout | 2219:501 | `c536f4bd9c93841114208c9c567c6b24494118a9` |
| Media / Play Circle | 2219:510 | `34c8b3b30adb05a0d3ed98fb4d08ab8d52b511c1` |
| Media / Pause | 2219:518 | `8d6304094fc6e120e730c5d73d1755affe8593f0` |
| Media / Camera | 2219:527 | `0ac5f94bcaeab40ae3d542d6ff63070e0cf78080` |
| Status / Check | 2219:535 | `d78132f3d60bb902dcf01cf40d36330a46b10676` |
| Status / Check Circle | 2219:544 | `913a3e92c2e25a01d6d6d09cd071a6cc5199a073` |
| Status / Info | 2219:553 | `07e2e5689932ae0a168080b260683ca873eb3867` |
| Status / Alert | 2219:562 | `ba50c3f3e3d296cf0ab1a13cf33eea3b7b8151c7` |
| Status / Star | 2219:570 | `67d3d977a68105dd7f71942edf2459e324a7b5e6` |
| Navigation / Home | 2219:578 | `5f0b0c60988e274fd41d852f5640fb06a6fff55b` |
| Navigation / Courses | 2219:587 | `cb99866e2738e103c7cf640da3bac3c14fdd8580` |
| Navigation / Blog | 2219:595 | `827de04eb59714e9efcc3f0268788d0a433ccb0a` |
| Navigation / Profile | 2219:604 | `dfb242f2767ed852e122a545d5d09e2eee4b6d42` |
| Objects / Bell | 2219:612 | `4fe7343dd8ce2205a191ab82999be2ad71a74a25` |
| Objects / Lock | 2219:621 | `58197aeee204ce48179c52b348ecc89d3d09be68` |
| Objects / Mail | 2219:630 | `002e928665d50b40ce0c20e258f972100bde4d83` |
| Objects / Eye | 2219:639 | `fd3dd503a3f53883c5355e4cde72fd45291a81fc` |
| Objects / File | 2219:648 | `bb4ec53597ece846f84be554d1d77a181eb6bf07` |
| Objects / Award | 2219:657 | `a55bef96990ff7d2870cfb538226e80ee11aa7de` |
| Objects / Settings | 2219:666 | `633dddbcdb6daa24fffa1869336f4ebdd47d6c9f` |
| Objects / Help | 2219:675 | `26d3d86bb137754bd1e00ff5d568d1bbedcad342` |
| Objects / Clock | 2219:684 | `d22a981cb525ac0ab808e107a17ce5657f77b9b2` |
| Objects / Calendar | 2219:693 | `b6b224055d3a79840017c87696815e497d76fe7a` |
| Objects / Message | 2219:701 | `1d3e150513c30d52593c90f1211728e6b07dab5c` |
| Objects / Chart | 2219:709 | `ad4474c3a2ee4068a641c38a162253328c66cad4` |
| Objects / Trophy | 2219:717 | `6df38a9d7c47711ddf722b637593855137cf4995` |
| Objects / Fire | 2219:725 | `ab048a42c1e827ccaa4235eba87d723a8a478cde` |
| Objects / Gift | 2219:734 | `ed4c8b6de52f04af90b49080041f28d3e822f76d` |
| Objects / Globe | 2219:743 | `aa2005c81fb286f7b318631b73912a55fbbd1da2` |
| Objects / Sparkle | 2219:751 | `7e915335aae0879e4a6ba97b478f99bfaae7e3fc` |
| Objects / Shield | 2219:759 | `9097a085b47b17b1799ae5145460f900e10592af` |
| Objects / Wifi Off | 2219:767 | `84f2f5dd43d4ff69b4ec98aec7022775cd411668` |
