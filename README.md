# QJL Game Center — прототипы

Стартовая страница игрового центра QJ League и три экрана фэнтези
Freedom QJ League в одном репозитории.

| Файл | Что это |
| --- | --- |
| `index.html` | **QJL Game Center** — стартовая страница: один профиль, все игры лиги. Ведёт на Фэнтези, Predict Battle и QJL Арену |
| `predict-battle.html` | **Predict Battle** — «Мои прогнозы»: этап 75 (22-й тур) Freedom QJ League 2026, 6 матчей, очки за исход/разницу/счёт, место в лиге |
| `fantasy.html` | «Моя команда»: поле с футболками, перетаскивание по позициям, схемы 4-3-3 / 4-4-2 / 3-5-2, бустеры, поиск, карточка игрока |
| `rating.html` | Рейтинг менеджеров: подиум топ-3, дивизионы, движение за тур, своя строка |
| `arena.html` | QJL Arena 6×6: собери шестёрку, тактика, матч с 2D-анимацией и отчётом |

Каждая страница самодостаточна: CSS, шрифты и картинки вшиты внутрь,
работает офлайн. В шапке каждой игры — переключатель «десктоп / планшет /
телефон» (iframe с настоящей шириной вьюпорта).

## Ссылки

- Стартовая страница → `fantasy.html`, `arena.html`, `predict-battle.html`
  (Predict Battle).
- `arena.html` ↔ `fantasy.html` / `rating.html` — перелинкованы в шапке.

## Сборка

- `index.html` собирается из `qjl-start/`: `python3 qjl-start/build.py`
  (локальная версия — `qjl-start/index.html`, публичная — этот файл).
- `arena.html` — копия `qjl-arena/index-bundle.html` после
  `python3 qjl-arena/bundle.py`.
- `predict-battle.html` — копия `qjl-predict/index.html` после
  `python3 qjl-predict/build.py`.
- `fantasy.html` / `rating.html` — копии `qjl-fantasy/QJL-Fantasy-3.1*.html`.

Данные демонстрационные. Портреты игроков в QJL Arena сгенерированы нейросетью,
реальных людей не изображают.
