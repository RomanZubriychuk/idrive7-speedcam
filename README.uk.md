# SpeedCam — попередження про камери швидкості для BMW iDrive 7

*English: [README.md](README.md)*

Офлайн-додаток для головного блока BMW iDrive 7 (MGU: G01 X3, G20 3 серії, G30 5 серії та інші). Попереджає про
стаціонарні камери швидкості на HUD, на приладці та всередині мапи Waze / Google на приладці. Ставиться через
[MGU Store](https://github.com/robertnisipeanu/mgu-store) — магазин додатків від спільноти: блок сам завантажує звідси
вихідний код і збирає його.

> **Неофіційно, не від BMW. Потрібен root-доступ до головного блока. Усе на твій ризик.**
> Перед установкою прочитай [LEGAL.md](LEGAL.md): відмова від відповідальності, закони про попередження про камери,
> ліцензії даних.

| HUD | Приладка | У мапі Waze / Google |
|---|---|---|
| ![HUD](docs/speedcam/img/hud.png) | ![Приладка](docs/speedcam/img/cluster.png) | ![Банер у мапі](docs/speedcam/img/in_map.png) |

![Сторінка додатка](docs/speedcam/img/page_uk.png)

- Працює від GPS машини, без телефона й без інтернету в дорозі.
- Попереджає заздалегідь (відстань = швидкість × 20 с, не менше 300 м). Показує ліміт, твою швидкість (жовта понад
  ліміт, червона там, де зазвичай штрафують) і смугу, яка закінчується біля камери. За бажанням — сигнал поверх музики.
- Ділянки середньої швидкості: твоя середня, скільки лишилося і яку швидкість тримати.
- Європа (ЄС, Велика Британія, Норвегія, Швейцарія, Балкани, Молдова) і 50 штатів США — OpenStreetMap, Франція ще й з
  офіційного списку, Україна — зі списку поліції. База окремо для кожної країни / штату, база країни, де машина,
  вмикається сама.
- **За замовчуванням поважає закон:** у Німеччині, Швейцарії, Ліхтенштейні, на Кіпрі й у Північній Македонії
  попередження вимкнені (можна ввімкнути на свою відповідальність), у Франції — лише «зона контролю».
- Мови: English, Deutsch, Français, Italiano, Español, Polski, Čeština, українська.

## Встановлення

Потрібні блок з root-доступом і встановлений MGU Store ([інструкція Store](https://github.com/robertnisipeanu/mgu-store)),
а також його сервіс **cluster-render** (є в Store).

1. Store → Settings → **Add source** → `RomanZubriychuk/idrive7-speedcam`, гілка **`main`** (не «Releases»: релізи тут
   лише для індексу баз камер, Store їх не встановить) → **Check now**. Якщо джерело вже додане і Store пише
   `no catalog release and no <id>@<x.y.z>.tgz`, відкрий його в Settings → Sources → **Channel** → `main`.
2. Вибери **SpeedCam** → **Install**. Блок збере його сам (хвилина-дві).
3. Оновлення: Installed → **Update all**; що нового — у [CHANGELOG](docs/speedcam/CHANGELOG.md). Бази камер оновлюються
   самі раз на два тижні. Скільки машин приблизно ним користується — [STATS.md](docs/speedcam/STATS.md).

**У машині вже є SpeedCam з `bmw-sugar-apps`?** Спершу видали його: Store оновлює додаток лише з того джерела, звідки
його встановлено, а два додатки попереджали б двічі. Налаштування й вибрані країни доведеться задати знову.

Покроково: [інструкція](docs/speedcam/README.md).

## Структура

```
mgu-repo.json         опис для Store
apps/speedcam/        додаток; packs/ — бази камер (index.json + JSON на кожну країну / штат)
docs/speedcam/        інструкції, список змін, картинки
data/speedcam/        вихідні дані (український і французький списки)
tools/                крок збірки в машині (store_build.py), збірка баз, шрифти
test/                 тести
kit/                  MGU App Kit (cauliflowermossgrape, MIT), шрифти з європейськими літерами
```

Бази раз на два тижні перебудовує [робочий процес GitHub](.github/workflows/camera-packs.yml) і записує в `main`. Як
допомогти з камерами, мовами й кодом: [CONTRIBUTING.md](CONTRIBUTING.md).

## Походження та ліцензії

SpeedCam написав Zakhar Vityk у [bmw-sugar-apps](https://github.com/Zakh294/bmw-sugar-apps). Цей репозиторій розвиває
його далі окремо; історію коду збережено.

Код — MIT ([LICENSE](LICENSE)). `kit/` — MIT (cauliflowermossgrape). `cluster_render_client.js` — MPL-2.0 (Robert
Nisipeanu). Шрифти — Ubuntu Font Licence / SIL OFL. Дані камер: © учасники OpenStreetMap, ODbL 1.0; Ministère de
l'Intérieur, Licence Ouverte 2.0; перелік Національної поліції України (публічна інформація). Подробиці:
[LEGAL.md](LEGAL.md).
