<div align="center">

<br>

# FaceAC

### ИИ-античит нового поколения для Minecraft

*Детектирует читы поведенческой моделью вместо статичных правил*

<br>

[![Paper](https://img.shields.io/badge/Paper-1.21+-0097A7?style=flat-square&logo=minecraft&logoColor=white)](https://papermc.io/)
[![Folia](https://img.shields.io/badge/Folia-ready-00C853?style=flat-square)](https://papermc.io/software/folia)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.3-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Website](https://img.shields.io/badge/faceac.ru-online-E91E63?style=flat-square&logo=firefox&logoColor=white)](https://faceac.ru)

<br>

**[Сайт](https://faceac.ru)** · **[Релизы](../../releases)** · **[Issues](../../issues)** · **[Star](../../stargazers)**

<br>

</div>

---

## О проекте

> **FaceAC** — серверный античит для **Paper / Folia**, где решения о читерстве принимает нейронная сеть на удалённом inference-сервере.

Плагин собирает поведенческие данные игрока — повороты, ускорения, рывки камеры — сериализует их через **FlatBuffers** и отправляет на AI-бэкенд, который возвращает **вероятность** использования чита. Это даёт качественно другую детекцию по сравнению с классическими пороговыми правилами.

<br>

<table>
<tr>
<td width="50%" align="center">

**AI-детект Killaura**

Поведенческая модель анализирует **40 тиков** движения вместо пороговых правил.

</td>
<td width="50%" align="center">

**Damage Reduction**

Автоматический срез урона пропорционально вероятности чита.

</td>
</tr>
<tr>
<td align="center">

**WorldGuard интеграция**

Отключение проверок в указанных регионах (spawn, lobby).

</td>
<td align="center">

**История нарушений**

SQLite / MySQL / MariaDB с миграциями Flyway.

</td>
</tr>
<tr>
<td align="center">

**Live-алерты**

MiniMessage-форматирование, фильтрация подозрительных игроков.

</td>
<td align="center">

**Client Brand детектор**

Ловит запрещённые моды (Forge с Reach) по regex.

</td>
</tr>
<tr>
<td align="center">

**Мониторинг**

Живые probability значения, голограммы над головой.

</td>
<td align="center">

**Гибкие наказания**

`punishments.yml` с цепочками действий по VL.

</td>
</tr>
</table>

---

## Установка

### Требования

| | |
|---|---|
| **Java** | `21+` |
| **Сервер** | Paper `1.21+` / Folia |
| **Soft-depend** | PlaceholderAPI · WorldGuard · DecentHolograms *(опционально)* |

### Быстрый старт

```
1.  Скачай FaceAC-1.0.jar из Releases
2.  Перенеси в plugins/
3.  Запусти сервер — создадутся конфиги
4.  Открой plugins/FaceAC/config.yml
5.  Пропиши ai.api-key
6.  /face reload
```

> **Готово.** Плагин сразу начнёт собирать данные и отправлять на AI-сервер.

---

## Конфигурация

<details open>
<summary><b>config.yml — ключевые параметры</b></summary>

<br>

```yaml
ai:
  enabled: true
  api-key: "ВАШ-КЛЮЧ"
  sequence: 40           # тиков собирать перед отправкой
  step: 10               # шаг между отправками

  buffer:
    flag: 50.0            # VL, при котором срабатывает флаг
    reset-on-flag: 25.0   # буфер после флага
    multiplier: 100.0     # рост буфера при prob > 0.9
    decrease: 0.25        # падение при prob < 0.1

  damage-reduction:
    enabled: true
    prob: 0.9             # с какой prob режется урон
    multiplier: 1.0       # 1.0 = при prob=1.0 урон режется на 100%

  worldguard:
    enabled: true
    disabled-regions:
      world:
        - "spawn"

  backoff:
    initial-duration: 5   # сек паузы после ошибки
    max-duration: 60
    multiplier: 2.0       # экспоненциальный backoff

database:
  type: sqlite            # sqlite | mysql | mariadb
  sqlite:
    file: "violations.db"
```

</details>

<details>
<summary><b>punishments.yml — действия при флагах</b></summary>

<br>

```yaml
Punishments:
  AI:
    checks: ["AI (Aim)"]
    actions:
      1:  ["[alert]", "[log]"]
      5:  ["[alert]", "[log]"]
      15: ["[alert]", "[log]", "[reset]"]
```

**Плейсхолдеры:** `<player>` · `<check_name>` · `<vl>` · `<verbose>`

**Специальные команды:**

| Команда | Действие |
|---|---|
| `[alert]` | Отправить алерт в чат |
| `[broadcast] msg` | Бродкаст всем игрокам |
| `[reset]` | Сбросить VL чека |
| `[log]` | Записать в историю |
| `[wait] 10s` | Задержка перед следующим действием |

</details>

---

## Команды

Главная команда — **`/face`** (алиасы: `/facecheat`, `/fac`).

<table>
<tr><th align="left">Команда</th><th align="left">Назначение</th><th align="left">Permission</th></tr>
<tr><td><code>/face help</code></td><td>Список команд</td><td><code>faceac.help</code></td></tr>
<tr><td><code>/face alerts</code></td><td>Вкл/выкл алерты</td><td><code>faceac.alerts</code></td></tr>
<tr><td><code>/face reload</code></td><td>Перезагрузить конфиги</td><td><code>faceac.reload</code></td></tr>
<tr><td><code>/face history &lt;player&gt;</code></td><td>История нарушений</td><td><code>faceac.history</code></td></tr>
<tr><td><code>/face logs</code></td><td>Последние нарушения сервера</td><td><code>faceac.logs</code></td></tr>
<tr><td><code>/face stats</code></td><td>Статистика сервера</td><td><code>faceac.stats</code></td></tr>
<tr><td><code>/face profile &lt;player&gt;</code></td><td>Профиль игрока (brand, ping, пробы)</td><td><code>faceac.profile</code></td></tr>
<tr><td><code>/face monitor &lt;player&gt;</code></td><td>Живой мониторинг probability</td><td><code>faceac.prob</code></td></tr>
<tr><td><code>/face holo &lt;player&gt;</code></td><td>Голограмма с probability над игроком</td><td><code>faceac.prob</code></td></tr>
<tr><td><code>/face brand</code></td><td>Уведомления о клиент-бренде</td><td><code>faceac.brand</code></td></tr>
<tr><td><code>/face exempt &lt;player&gt;</code></td><td>Исключить игрока из проверок</td><td><code>faceac.exempt.manage</code></td></tr>
<tr><td><code>/face punish &lt;player&gt;</code></td><td>Ручное наказание</td><td><code>faceac.punish.manage</code></td></tr>
<tr><td><code>/face suspicious list/top</code></td><td>Подозрительные игроки</td><td><code>faceac.suspicious</code></td></tr>
<tr><td><code>/face menu</code></td><td>GUI-меню</td><td><code>faceac.help</code></td></tr>
<tr><td><code>/face datacollect</code></td><td>Сбор данных для обучения</td><td><code>faceac.datacollect</code></td></tr>
</table>

---

## Permissions

<table>
<tr><th align="left">Node</th><th align="center">Default</th><th align="left">Описание</th></tr>
<tr><td><code>faceac.alerts</code></td><td align="center">OP</td><td>Получать алерты нарушений</td></tr>
<tr><td><code>faceac.alerts.enable-on-join</code></td><td align="center">OP</td><td>Автовключение алертов при заходе</td></tr>
<tr><td><code>faceac.exempt</code></td><td align="center">FALSE</td><td>Освобождение от проверок</td></tr>
<tr><td><code>faceac.exempt.manage</code></td><td align="center">OP</td><td>Управлять исключениями</td></tr>
<tr><td><code>faceac.punish.manage</code></td><td align="center">OP</td><td>Управлять наказаниями</td></tr>
<tr><td><code>faceac.reload</code></td><td align="center">OP</td><td>Перезагрузка конфига</td></tr>
<tr><td><code>faceac.brand</code></td><td align="center">OP</td><td>Клиент-бренды игроков</td></tr>
<tr><td><code>faceac.prob</code></td><td align="center">OP</td><td>Смотреть probability</td></tr>
<tr><td><code>faceac.profile</code></td><td align="center">OP</td><td>Профиль игрока</td></tr>
<tr><td><code>faceac.history</code></td><td align="center">OP</td><td>История нарушений</td></tr>
<tr><td><code>faceac.logs</code></td><td align="center">OP</td><td>Последние нарушения</td></tr>
<tr><td><code>faceac.stats</code></td><td align="center">OP</td><td>Статистика сервера</td></tr>
<tr><td><code>faceac.suspicious.*</code></td><td align="center">OP</td><td>Команды подозрительных игроков</td></tr>
<tr><td><code>faceac.datacollect</code></td><td align="center">OP</td><td>Сбор обучающих данных</td></tr>
</table>

---

<br>

<div align="center">

## Команда

<br>

| | |
|:---:|:---:|
| **AsoiX** | **Anon** |
| *Developer* | *Developer* |

<br>

### [**faceac.ru**](https://faceac.ru)

<br>

---

<br>

Понравился FaceAC? Поставь звезду репозиторию.

<sub>© 2026 FaceAC · Proprietary License</sub>

</div>
