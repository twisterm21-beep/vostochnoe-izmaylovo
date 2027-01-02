# Модели и городские данные

- Улицы и здания опираются на [геоданные OpenStreetMap](city/README.md). См. условия [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Расположение ориентиров привязано к карте, часть их геометрии описана в `src/city-landmarks.js` и связанных модулях.
- Для голов персонажей использованы части базовой сетки [MakeHuman](https://github.com/makehumancommunity/makehuman/tree/a8bc2d54ff0ac92e78ff71431b1023eda42bf482/makehuman/data) и параметры двух лиц из системных ресурсов [CC0](https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html). Сетка адаптирована для игры. Файлы `3dobjs/base.obj` и `targets/macrodetails/caucasian-{male,female}-young.target` обрабатывает `bake-faces.mjs`. В игру входит подготовленная геометрия из `src/face-data.js`.
- [Three.js](https://threejs.org/) распространяется по лицензии MIT. Текст лицензии включён в HTML игры.

## Визуальные ориентиры

Для сверки пропорций использованы фотографии и описания [Спасской башни](https://www.wga.hu/html_m/s/solari/pietro/index.html), [собора Василия Блаженного](https://putidorogi-nn.ru/100-chudes-sveta/283-sobor-vasiliya-blazhennogo), [Красной площади](https://commons.wikimedia.org/wiki/File%3A0170_-_Moskau_2015_-_Roter_Platz_%2825795533733%29.jpg), [храма Христа Спасителя](https://24smi.org/facts/316003-khram-khrista-spasitelia-fakty-o-glavnom-sobore-ro.html), [ВДНХ](https://vdnh.ru/places/fontan-druzhba-narodov/) и [моста «Багратион»](https://transport.mos.ru/mostrans/all_news/124361). Материалы и детали ориентиров строятся в игре. Фотографии этих объектов в состав игры не входят.

# Звуки игры

## Звуки улицы

В файл уличных эффектов вошли фрагменты записей с Freesound, опубликованных под [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Записи нарезаны и сведены для игры.

- Rudmer_Rotteveel — [застёжка](https://freesound.org/people/Rudmer_Rotteveel/sounds/536235/) и [вода](https://freesound.org/people/Rudmer_Rotteveel/sounds/699581/).
- loganzsound — [стекло](https://freesound.org/people/loganzsound/sounds/774250/) и [бетон](https://freesound.org/people/loganzsound/sounds/843339/).

## Оружие в песочнице и вылазке

Оба режима берут 37 звуков из общего файла. Записи оружия начинаются с 9,71 с. Для них использованы перечисленные ниже материалы Freesound под [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Из записей вырезаны отдельные выстрелы, щелчки и удары. Часть фрагментов совмещена, у них изменены скорость, частотный баланс и громкость. Все фрагменты сведены в моно с частотой 32 кГц. Игровой микшер задаёт направление и затухание звука. Если браузер не смог прочитать MP3, остаются резервные эффекты игры.

| Эффект в игре | Автор | Исходная запись |
|---|---|---|
| Пистолет | michorvath | [Выстрел из пистолета 9 мм](https://freesound.org/people/michorvath/sounds/427592/) |
| Пистолет | johanwestling | [Выстрел 9 мм с расстояния 15 м](https://freesound.org/people/johanwestling/sounds/377789/) |
| Автомат и пулемёт | felix.blume | [АК-47 на открытом стрельбище](https://freesound.org/people/felix.blume/sounds/136399/) |
| Автомат и турель | ninebilly | [Очередь из АК-47](https://freesound.org/people/ninebilly/sounds/520935/) |
| Эхо автомата и турели | michorvath | [Выстрел AR-15 с расстояния 50 ярдов](https://freesound.org/people/michorvath/sounds/427597/) |
| Пулемёт | Franki-01234 | [Холостая очередь на улице](https://freesound.org/people/Franki-01234/sounds/201670/) |
| Гранатомёт | klangfabrik | [Три выстрела из РПГ](https://freesound.org/people/klangfabrik/sounds/249298/) |
| Взрыв гранаты и ракеты | SamsterBirdies | [Large explosion](https://freesound.org/people/SamsterBirdies/sounds/592000/) |
| Взрыв машины | SamsterBirdies | [Huge explosion](https://freesound.org/people/SamsterBirdies/sounds/591998/) |
| Гул после взрыва | felix.blume | [Взрыв динамита в горах](https://freesound.org/people/felix.blume/sounds/251401/) |
| Стекло при взрыве машины | LPHypeR | [Разбитое стекло](https://freesound.org/people/LPHypeR/sounds/660214/) |
| Магазин, затвор и шорохи при перезарядке | NoonerBear | [Механика Taurus G2c](https://freesound.org/people/NoonerBear/sounds/589844/) |
| Перезарядка, работа затвора | qubodup | [Assault Rifle Reload](https://freesound.org/people/qubodup/sounds/815879/), монтаж записей serøutōnin--deprivəd [со сменой магазина](https://freesound.org/people/ser%C3%B8ut%C5%8Dnin--depriv%C9%99d/sounds/725403/) и [с перезарядкой Ruger 10/22](https://freesound.org/people/ser%C3%B8ut%C5%8Dnin--depriv%C9%99d/sounds/674748/) |
| Укладка пулемётной ленты | har2h | [Звенья металлической цепи](https://freesound.org/people/har2h/sounds/561756/) |
| Защёлки гранатомёта и крышки пулемёта | barryshamir | [Взведение гранатомёта](https://freesound.org/people/barryshamir/sounds/834246/) |
| Чека, бросок и отскок гранаты | loganzsound | [Макет гранаты с чекой](https://freesound.org/people/loganzsound/sounds/876008/) |
| Падение гильзы | GrayJoy | [Латунная гильза на бетоне](https://freesound.org/people/GrayJoy/sounds/210102/) |
| Взмах ножа, удар прикладом и бросок | Sadiquecat | [Взмахи металлической шумовкой](https://freesound.org/people/Sadiquecat/sounds/742877/) |
| Удары и мягкие попадания | Rodzuz | [Удары по телу](https://freesound.org/people/Rodzuz/sounds/393904/) |
| Пролёт пули и попадания по поверхностям | modusmogulus | [Свист и удар хлыста по земле](https://freesound.org/people/modusmogulus/sounds/789388/) |
| Попадание в металл | harrisonlace | [Удары по кузову машины](https://freesound.org/people/harrisonlace/sounds/798843/) |
| Попадание в дерево, отскоки и падение магазина | Sheyvan | [Удары деревянных брусков](https://freesound.org/people/Sheyvan/sounds/521010/) |

В реплике гаишника сохранены оба крика из предоставленного файла. Мини-босс сначала произносит их подряд. Дальше они чередуются. Движения головы и челюсти учитывают паузу между криками.

## Эвакуация и бой с гигантом

За 30 секунд до первой волны звучит приветствие пилота из предоставленной записи. В игре используется монофоническая копия длительностью 18,7 секунды. Реплика идёт по общему таймеру команды и подчиняется общей громкости. При позднем входе слышно только оставшуюся часть.

У открытой двери вертолёта пилот прикрывает группу. Его пять реплик взяты из предоставленной записи. Они привязаны к стрельбе и попаданиям. Расстояние и дверь автодома влияют на слышимость. При посадке последнего участника реплика затихает, а пилот возвращается в кабину.

В v1.6.1 на GitHub Pages и в игровом ZIP для вылазки используется предоставленная запись Джона Мёрфи из фильма «28 недель спустя». Музыка включается за 10 секунд до первой волны. На взлёте музыка начинается с 2:05. Через 32 секунды управление возвращается игроку на отметке 2:37. Музыка плавно усиливается за первые три секунды боя. В последние три секунды финального отлёта она затихает до тишины. При долгом бое запись может закончиться раньше. Повтора нет.

В записи финала собраны 14 фрагментов. Для вертолёта и толпы подготовлены незаметно повторяющиеся отрезки. Три рыка во время взлёта смонтированы из разных голосовых дублей. У каждого свой тембр и длительность. Фразы гиганта показаны в субтитрах.

Для монтажа использованы материалы Freesound под [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Часть звуков замедлена, сведена в несколько слоёв и обработана эквалайзером.

| Эффект в игре | Автор | Исходная запись |
|---|---|---|
| Ротор на площадке и при отрыве от земли | Fission9 | [Взлёт вертолёта](https://freesound.org/people/Fission9/sounds/693865/) |
| Лопасти в полёте | qubodup | [Зависание UH-60 Black Hawk](https://freesound.org/people/qubodup/sounds/854493/) |
| Замок, сдвижная дверь и её закрытие | Robo9418 | [Двери фургона](https://freesound.org/people/Robo9418/sounds/873238/) |
| Толпа у площадки | GaryQ | [Группа зомби](https://freesound.org/people/GaryQ/sounds/111043/) |
| Низкий рык | uagadugu | [Deep Monster Growl](https://freesound.org/people/uagadugu/sounds/222523/) |
| Голос гиганта | AugustSandberg | [Studio roar](https://freesound.org/people/AugustSandberg/sounds/265554/) |
| Выдох, рычание и рёв | A_Dragon_Speaks | [Dragon Noises](https://freesound.org/people/A_Dragon_Speaks/sounds/728412/) |
| Гортанный рёв | TheVoiceJournals | [Devil Beast](https://freesound.org/people/TheVoiceJournals/sounds/815464/) |
| Высокий призвук крика | NaturesTemper | [High Quality Monster Screech](https://freesound.org/people/NaturesTemper/sounds/518297/) |
| Рык при атаке и падении | NachtmahrTV | [Zombie Monster Growl and Scream](https://freesound.org/people/NachtmahrTV/sounds/618115/) |
| Взмах руки | Sadiquecat | [Взмах тяжёлой палкой](https://freesound.org/people/Sadiquecat/sounds/855704/) и [взмах шумовкой](https://freesound.org/people/Sadiquecat/sounds/742877/) |
| Удар по металлу | harrisonlace | [Удары по кузову](https://freesound.org/people/harrisonlace/sounds/798843/) |
| Низкий гул при падении | felix.blume | [Взрыв динамита в горах](https://freesound.org/people/felix.blume/sounds/251401/) |
| Обломки после удара | AlanCat | [Камнепад](https://freesound.org/people/AlanCat/sounds/389303/) |

## Знакомство с персонажем

В звуке действия «Сделать глоток» совмещены четыре записи с Freesound под [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Движения руки и звук синхронизированы при монтаже.

| Эффект в игре | Автор | Исходная запись |
|---|---|---|
| Подъём стакана и касание стола | SpliceSound | [Стакан на деревянном столе](https://freesound.org/people/SpliceSound/sounds/218333/) |
| Звон рюмок | rsellick | [Рюмки во время тоста](https://freesound.org/people/rsellick/sounds/545567/) |
| Плеск при наклоне бутылки | RealSquink | [Вода в стеклянной бутылке](https://freesound.org/people/RealSquink/sounds/787832/) |
| Один глоток | Nickisawsome74 | [Питьё воды](https://freesound.org/people/Nickisawsome74/sounds/667132/) |
