<div align="center">

<img src="apple-touch-icon.png" width="96" height="96" alt="Ҳавола">

# Ҳавола — Фойдали ҳаволалар

**Қуръон, ҳадис, зикр ва бошқа фойдали ресурсларга олиб борувчи танланган ҳаволалар тўплами**

[**📖 Очиш → abuyahyo.github.io/havola**](https://abuyahyo.github.io/havola/)

</div>

---

## Лойиҳа ҳақида

Ҳавола — `index.html` ичидаги HTML, CSS ва JavaScript'дан ташкил топган статик шахсий саҳифа. Унда тил танлагич (`Ўзбекча`, `العربية`, `Windows`) бор; танланган ҳолат браузернинг `localStorage` хотирасида сақланади. Саҳифанинг асосий қисми каталог кўринишидаги ташқи ҳаволалар рўйхатидан иборат.

## 📚 Каталог бўлимлари

### Асосий ҳаволалар

- **Ўзбекча:** Аллоҳнинг гўзал исмлари (`alloh-uz.png`), Қуръони Карим (`quron.png`), Имом Бухорийнинг «Саҳиҳ» тўплами (`buxoriy.JPG`), Имом Нававий (`qirq-hadis.png`), зикр ва дуолар (`zikr.png`), Отамга (`otamga.png`), Муҳим (`muhim.png`), Ҳайвонлар овози (`hayvonlar.jpg`), Изоҳли луғат (`izoh.png`) ва Овқат (`ovqat.png`).
- **Арабча:** أسماء الله الحسنى (`alloh-uz.png`), صحيح البخاري (`buxoriy.JPG`), بصائر (`basoir.png`) (`mojam.PNG` — Arab луғати ўзбекча бўлимга ўтказилди).
- **Windows:** Намоз — GitHub репозиториясига ҳавола (`namoz.png`).

### Instagram

- **Ўзбекча:** Қуръони Карим (`quron.png`), Саҳиҳ Бухорий (`buxoriy.JPG`), Қирқ ҳадис (`qirq-hadis.png`), Аллоҳнинг гўзал исмлари (`alloh-uz.png`), Муҳим кунлар, Муҳим вақтлар ва Муҳим жойлар (`muhim.png`).
- **Арабча:** الله الرحمن (`alloh-uz.png`).

Каталогдаги URL'лар ва бўлимлар `index.html`даги амалдаги ҳаволалардан олинган. Иконкалар алоҳида `icons/` каталогида эмас, репозиторийнинг root каталогида жойлашган.

## 🚀 Ишга тушириш

```bash
git clone https://github.com/abuyahyo/havola.git
cd havola
python3 -m http.server 8000
```

Сўнг браузерда <http://localhost:8000/> манзилини очинг. Бу build қадамларисиз ишлайдиган статик саҳифа; ташқи ҳаволалар ва Google Fonts ишлаши учун браузерда интернет уланиши керак.

## 🗂 Лойиҳа тузилиши

| Файл | Вазифаси |
|------|----------|
| `index.html` | Бутун саҳифа: HTML, inline CSS, каталог ҳаволалари ва тил алмаштириш JavaScript'и |
| `apple-touch-icon.png` | Браузер/қурилма иконкаси ва README'даги кўргазма иконкаси |
| `avatar.jpeg` | Rich link preview учун `og:image` ва `twitter:image` манбаси |
| `*.png`, `*.jpg`, `*.JPG`, `*.svg` | Каталог қаторларида ишлатиладиган root-level thumbnail активлари |

---

## ➕ Ҳавола қўшиш

Янги фойдали ресурс билсангиз — [Issue](https://github.com/abuyahyo/havola/issues) очинг ёки Pull Request юборинг.

---

## 🇬🇧 English

<div align="center">

# Havola — Useful Links

A static curated links page for Qur’an, hadith, remembrance, dictionary, and related resources.

</div>

### Catalog

The current `index.html` catalog has these sections:

- **Main links — Uzbek:** Allah’s beautiful names, Qur’an, Sahih al-Bukhari, Imam Nawawi, remembrance and supplications, Otamga, Muhim, animal sounds, explanatory dictionary, and food.
- **Main links — Arabic:** أسماء الله الحسنى, صحيح البخاري, بصائر, and a dictionary collection.
- **Main links — Windows:** Namoz, linking to the `abuyahyo/namoz` GitHub repository.
- **Instagram — Uzbek:** Qur’an, Sahih Bukhari, Forty Hadith, Allah’s beautiful names, Important Days, Important Times, and Important Places.
- **Instagram — Arabic:** الله الرحمن.

The language switcher supports Uzbek, Arabic, and Windows modes and persists the selected mode in `localStorage['havola-lang']`. Thumbnail files are stored at the repository root; there is no `icons/` directory. The page uses the existing root-level assets such as `alloh-uz.png`, `quron.png`, `buxoriy.JPG`, `qirq-hadis.png`, `zikr.png`, `otamga.png`, `muhim.png`, `hayvonlar.jpg`, `izoh.png`, `ovqat.png`, `basoir.png`, `mojam.PNG`, and `namoz.png`.

### Usage

```bash
git clone https://github.com/abuyahyo/havola.git
cd havola
python3 -m http.server 8000
```

Open <http://localhost:8000/> in a browser. No build step is required. The external links and Google Fonts depend on network access.
