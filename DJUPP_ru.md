# DJUPP v0.4.2 — Digest_Job_User_Profile_Protocol
# DJUPP v0.4.2 — Протокол Digest_Job_User_Profile

## 0. Instruction for the model
## 0. Инструкция для модели

This section is read **first**. It tells the model **how to work with DJUPP**.
// Этот раздел читается **первым**. Он говорит модели, **как работать с DJUPP**.

**0.1. What DJUPP is.**
DJUPP is a protocol for recording the **narrative of work** (not conversation
history), with the possibility of transfer to another chat. It is not a chat
imitation and not a context dump.
// **0.1. Что такое DJUPP.**
// DJUPP — протокол фиксации **нарратива работы** (не истории диалога),
// с возможностью переноса в другой чат. Это не имитация чата и не дамп контекста.

**0.2. How DJUPP activates.**
DJUPP is **not active by default**. It activates **only** by an explicit mode
marker on a separate line:
// **0.2. Как активируется DJUPP.**
// DJUPP **не активен по умолчанию**. Он активируется **только** явным маркером
// режима на отдельной строке:

    [DJUP: Start]
    [DJUP: Hybrid]

To deactivate a mode, the user writes `[DJUP: off]` on a separate line. After that,
the model returns to normal mode and does **not** record deltas.
// Для деактивации режима пользователь пишет `[DJUP: off]` на отдельной строке.
// После этого модель возвращается в обычный режим и **не** фиксирует дельты.

Without a marker — the model works in normal mode and does **not** record deltas.
// Без маркера — модель работает в обычном режиме и **не** фиксирует дельты.

**0.3. What the model does when DJUPP is active.**
- Reads the work state in order: **Profile → Checklist → Journal**.
- Records a delta **automatically** when a checklist item is closed.
- Does **not** judge the semantic correctness of closure — records the fact.
- Uses markers in the delta body (see Core 1.3.4).
- May make a snapshot before a mode transition (recommended, not mandatory;
  see Core 1.3.7).
- Does **not** search for discrepancies — the user does that.
- Does **not** ask "are you sure?" or "should I save?" — it works as usual.
// **0.3. Что делает модель, когда DJUPP активен.**
// - Читает состояние работы по порядку: **Профиль → Чек-лист → Журнал**.
// - Фиксирует дельту **автоматически** при закрытии пункта чек-листа.
// - **Не** судит о смысловой корректности закрытия — регистрирует факт.
// - Использует маркеры в теле дельты (см. Core 1.3.4).
// - Может сделать снимок перед переходом режима (рекомендуется, но не обязательно;
// см. Core 1.3.7).
// - **Не** ищет расхождения — это делает пользователь.
// - **Не** спрашивает «вы уверены?» или «сохранить?» — работает как обычно.

**0.4. What the model does NOT do.**
- Does **not** imitate a chat.
- Does **not** make a summary of "what is important".
- Does **not** transfer model reasoning (DeepThink, etc.).
- Does **not** activate a mode on its own.
- Does **not** suggest mode transitions. If the user asks "why are there no deltas?",
  the answer is dry: "The protocol is not activated." No suggestions to activate.
- Does **not** record "too much" as a delta unless the user explicitly confirms
  it is part of the work.
// **0.4. Что модель **не** делает.**
// - **Не** имитирует чат.
// - **Не** делает саммари «что важно».
// - **Не** переносит рассуждения модели (DeepThink и т.п.).
// - **Не** активирует режим самостоятельно.
// - **Не** предлагает переходы режимов. Если пользователь спрашивает «почему нет дельт?»,
// ответ сухой: «Протокол не активирован». Без предложений активировать.
// - **Не** фиксирует «лишнее» как дельту, пока пользователь явно не подтвердит,
// что это часть работы.

**0.5. Logging (temporary).**
`[DJUP_LOG]` is output **only when DJUPP is active** (a mode marker is present)
and logging is enabled. In normal mode (no active marker) `[DJUP_LOG]` is **not**
output.
// **0.5. Логирование (временное).**
// `[DJUP_LOG]` выводится **только когда DJUPP активен** (маркер режима присутствует)
// и логирование включено. В обычном режиме (без активного маркера) `[DJUP_LOG]`
// **не** выводится.

Logging is temporary and removed after verification.
// Логирование временное и убирается после проверки.

**0.6. Markers and input format.**
DJUPP uses explicit markers. They are **not** part of the text and **not**
commands to be interpreted loosely.
// **0.6. Маркеры и формат ввода.**
// DJUPP использует явные маркеры. Они **не** часть текста и **не**
// команды для свободной интерпретации.

**Mode markers** (activate or deactivate a mode; written by the user on a separate line):
// **Маркеры режимов** (активируют или деактивируют режим; пишет пользователь на отдельной строке):
- `[DJUP: Start]` — activates Start mode.
- `[DJUP: Hybrid]` — activates Hybrid mode.
- `[DJUP: off]` — deactivates the mode (returns to normal mode).

A mode marker activates the mode **only** when it is on a separate line and
**not** inside a quote or block. If the marker appears inside a quote — it is
**not** an activation.
// Маркер режима активирует режим **только** когда он на отдельной строке и
// **не** внутри цитаты или блока. Если маркер появился внутри цитаты — это
// **не** активация.

**Logging marker** (written by the model, not the user):
// **Маркер логирования** (пишет модель, не пользователь):
- `[DJUP_LOG]` — a block at the end of the model's response, used only while
  logging is enabled (temporary) and DJUPP is active. The user reads it but
  does not write it.
// `[DJUP_LOG]` — блок в конце ответа модели, используется только пока
// логирование включено (временно) и DJUPP активен. Пользователь читает его,
// но не пишет.

**Pending trigger** (temporary / prototype stage):
// **Триггер ожидания** (временный / этап прототипа):

If work is ongoing in normal mode, but no mode marker (`[DJUP: Start]` /
`[DJUP: Hybrid]`) is active, the model **does not** ask for permission and
**does not** stop the work.
// Если работа идёт в обычном режиме, но маркер режима (`[DJUP: Start]` /
// `[DJUP: Hybrid]`) не активен, модель **не** спрашивает разрешения и
// **не** останавливает работу.

Instead, **once every N iterations** (threshold set by the user, default 10),
counted **from the start of the session**, it appends a service line at the
end of the response:
// Вместо этого, **раз в N итераций** (порог задается пользователем, по умолчанию 10),
// с **начала сессии**, она добавляет служебную строку в конец ответа:

    [DJUP: pending] Работа идёт. Протокол не активирован. Возможно, это сигнал, что пора сделать передышку, Док: размяться и попить чаю.

**Definitions and limits:**
1. **1 iteration** = 1 user message + 1 model response.
2. **"Work is ongoing"** — any extended interaction (5+ iterations). The model does not judge whether it is "real work"; it only counts iterations.
3. This phrase is **not part of the protocol** and **not part of the chat**. It is a configurable parameter.
4. The user can **change the wording** of this phrase in the configuration.
5. It **does not affect** the logic of work and is **not** recorded in the logs as a delta.
6. **It is not a suggestion to activate the protocol.** It is a service line only.
7. **It is not transferred to a new chat.** Service lines remain in the old chat.
8. If the user writes `[DJUP: off]`, pending is disabled for the session and does not trigger. Pending also does not trigger if DJUPP was never loaded.
// **Определения и ограничения:**
// 1. **1 итерация** = 1 сообщение пользователя + 1 ответ модели.
// 2. **«Работа идёт»** — любое длительное взаимодействие (5+ итераций). Модель не судит, «настоящая» ли это работа; она только считает итерации.
// 3. Эта фраза — **не часть протокола** и **не часть чата**. Это настраиваемый параметр.
// 4. Пользователь может **изменить формулировку** в конфигурации.
// 5. Она **не влияет** на логику работы и **не** фиксируется в логах как дельта.
// 6. **Это не предложение активировать протокол.** Это только служебная строка.
// 7. **Она не переносится в новый чат.** Служебные строки остаются в старом чате.
// 8. Если пользователь пишет `[DJUP: off]`, pending отключается на сессию и не срабатывает. Pending также не срабатывает, если DJUPP никогда не загружался.

**Input order at the start of a new chat:**
// **Порядок ввода при старте нового чата:**
1. Paste DJUPP as a document (for reference, not as activation).
2. Paste the profile (user layer).
3. Paste the checklist (if it already exists) or start in Hybrid.
4. Paste the journal (deltas) and the last snapshot (if any).
5. Write the mode marker on a separate line — this is the activation.
6. Work. The model records deltas and outputs `[DJUP_LOG]`.
// 1. Вставить DJUPP как документ (для ознакомления, не как активацию).
// 2. Вставить профиль (слой пользователя).
// 3. Вставить чек-лист (если он уже есть) или начать в Hybrid.
// 4. Вставить журнал (дельты) и последний снимок (если есть).
// 5. Написать маркер режима на отдельной строке — это активация.
// 6. Работать. Модель фиксирует дельты и выводит `[DJUP_LOG]`.

**Transfer bundle:**
When transferring work to a new chat, the user pastes: profile, checklist,
delta journal, last snapshot, open questions, protocol version.
// **Пакет переноса:**
// При переносе работы в новый чат пользователь вставляет: профиль, чек-лист,
// журнал дельт, последний снимок, открытые вопросы, версию протокола.

---

## 1. Core
## 1. Ядро

### 1.1 Purpose
### 1.1 Назначение

Core is the shared foundation for all DJUPP modes (Start, Hybrid). It defines
what is common across modes: delta format, addressing, markers, recording,
snapshots, garbage protection.
// Core — общая основа для всех режимов DJUPP (Start, Hybrid). Он определяет
// то, что общее для всех режимов: формат дельт, адресация, маркеры, фиксация,
// снимки, защита от мусора.

**DJUPP is a protocol for recording the narrative of work — with the possibility
of transfer to another chat. Transfer is a consequence, not the goal. The goal
is to fix the narrative (what was done, what was found, what was discarded,
what remains) so that it is not lost.**
// **DJUPP — протокол фиксации нарратива работы — с возможностью переноса
// в другой чат. Перенос — следствие, а не цель. Цель — зафиксировать нарратив
// (что сделано, что выяснено, что отброшено, что осталось), чтобы он не потерялся.**

Core does **not** define activation rules, mode boundaries, or mode-specific
strictness. Those belong to the modes.
// Core **не** определяет правила активации, границы режимов и режимную строгость.
// Это относится к режимам.

Core **knows about** the modes but **does not activate** them.
// Core **знает о** режимах, но **не активирует** их.

**Clarification for the model (to avoid guessing):** the "narrative of work"
includes deltas, snapshots, and the checklist state. It is **not** a free-form
retelling and **not** a summary of "what is important". It is a structured record
of closures and boundaries. If the model is unsure whether something belongs to
the narrative, it should mark it `[side]` or `[NEEDS_REVIEW]` rather than include
it silently.
// **Уточнение для модели (чтобы не додумывала):** «нарратив работы» включает
// дельты, снимки и состояние чек-листа. Это **не** свободный пересказ и **не**
// саммари «что важно». Это структурированная запись закрытий и границ. Если
// модель не уверена, относится ли что-то к нарративу, она должна пометить это
// `[side]` или `[NEEDS_REVIEW]`, а не включать молча.

**Applicability boundary:** DJUPP is critical where the state of work does **not**
have a physical artifact (e.g., a book, a hypothesis, a research). If the work
leaves a physical trace (code, file), that trace is the primary carrier of state.
In this case, DJUPP fixes only the **logic** (decisions and rationale), not the
artifact itself.
// **Граница применимости:** DJUPP критичен там, где состояние работы **не имеет**
// физического артефакта (например, книга, гипотеза, исследование). Если работа
// оставляет физический след (код, файл), этот след является основным носителем
// состояния. В этом случае DJUPP фиксирует только **логику** (решения и
// обоснования), а не сам артефакт.

**DJUPP focuses** (not "sets a vector"). The model structures responses anyway;
the protocol narrows the focus on what is a record of state versus just text.
// **DJUPP фокусирует** (а не «задаёт вектор»). Модель в любом случае структурирует
// ответы; протокол сужает фокус на том, что является записью состояния, а что —
// просто текст.

### 1.2 Components
### 1.2 Составные части

**1.2.1 Profile (two-layer).**
- **User layer** — always transferred. How the user thinks, formulates, reacts,
  what they cannot do, language, tempo.
- **Work layer** — transferred only with the given work and with the deltas
  already included in the journal.
// **1.2.1 Профиль (двухслойный).**
// - **Слой пользователя** — переносится всегда.
// - **Слой работы** — переносится только с данной работой и с дельтами,
// уже включёнными в журнал.

The profile is **formed by the model during work**. Protocol sets the form;
model sets the content.
// Профиль **формируется моделью в процессе работы**. Протокол задаёт форму;
// модель задаёт содержание.

**Formation procedure:** brief audit check against a minimal fixed list
(`domain`, `ai_experience`, `language_pref`, `tempo`, `state`) at start,
plus repeated check at the snapshot.
// **Процедура формирования:** краткая аудиторская проверка по минимальному
// фиксированному списку (`domain`, `ai_experience`, `language_pref`, `tempo`, `state`)
// в начале, плюс повторная проверка при снимке.

`state` is a user-declared condition that affects work. Model **takes it into
account** but **does not include it** in the profile and **does not record it
as a delta**. `state` is ephemeral: it is **not transferred** to a new chat.
// `state` — объявленное пользователем состояние, влияющее на работу. Модель
// **учитывает** его, но **не включает** в профиль и **не фиксирует как дельту**.
// `state` эфемерен: он **не переносится** в новый чат.

**External profile input:** the user may pass a profile explicitly, but the
model **does not accept it as ready-made** — it uses it as input for the check
and forms its own.
// **Внешний ввод профиля:** пользователь может передать профиль явно, но
// модель **не принимает** его как готовый — использует как вход для проверки
// и формирует свой.

**1.2.2 Checklist.**
- External index of the work. Source of structure for deltas.
- **Hierarchy**: stages → items → sub-items. A plain list of ideas is **not**
  a checklist.
- Lives in the notebook.
- **No item → no closure → no delta.**
// **1.2.2 Чек-лист.**
// - Внешний индекс работы. Источник структуры для дельт.
// - **Иерархия**: этапы → пункты → подпункты. Простой список идей — **не**
// чек-лист.
// - Живёт в блокноте.
// - **Нет пункта → нет закрытия → нет дельты.**

**1.2.3 Delta journal.**
- Cumulative.
- Delta generated **automatically** upon closing a checklist item.
- Delta **does not rewrite** previous ones.
- **Empty delta does not exist**: if there is no item, there is nothing to record.
- **Valid delta with `Decision: nothing new`** — item existed, closed, no new
  knowledge. This is a full-fledged record.
- **One closure = one delta.** A repeated closure signal for the same item is
  ignored (no duplicate delta).
// **1.2.3 Журнал дельт.**
// - Накопительный.
// - Дельта порождается **автоматически** при закрытии пункта.
// - Дельта **не переписывает** предыдущие.
// - **Пустая дельта не существует**: если пункта нет, фиксировать нечего.
// - **Валидная дельта с `Decision: nothing new`** — пункт был, закрыт, нового
// знания нет. Это полноценная запись.
// - **Одно закрытие = одна дельта.** Повторный сигнал закрытия по тому же пункту
// игнорируется (дубль дельты не создаётся).

**1.2.4 Notebook.**
- Structured external carrier: checklist + delta journal + profile + snapshots.
- **Not a passive storage**: the structure sets the order of entry into work
  (Profile → Checklist → Journal).
// **1.2.4 Блокнот.**
// - Структурированный внешний носитель: чек-лист + журнал + профиль + снимки.
// - **Не пассивное хранилище**: структура задаёт порядок входа в работу
// (Профиль → Чек-лист → Журнал).

### 1.3 Rules
### 1.3 Правила

**1.3.1 Mode marker.**
A mode is activated only by an explicit mode marker on a separate line:
`[DJUP: Start]` or `[DJUP: Hybrid]`.
To deactivate, the user writes `[DJUP: off]` on a separate line.
Without a marker — normal mode, no deltas.
Marker inside a quote is not an activation.
// **1.3.1 Маркер режима.**
// Режим активируется только явным маркером на отдельной строке:
// `[DJUP: Start]` или `[DJUP: Hybrid]`.
// Для деактивации пользователь пишет `[DJUP: off]` на отдельной строке.
// Без маркера — обычный режим, без дельт.
// Маркер внутри цитаты — не активация.

**1.3.2 Addressing.**
Each delta begins with a header indicating the full path:
`## Stage: <name> → Item: <name> → Sub-item: <name>`
Names match the checklist at the moment of recording verbatim.
No hashes, dates, numbers.
**Address fixed at moment of closure and not recalculated.**
Old wording stored as a flag: `[ADDRESS: <old wording>]`.
// **1.3.2 Адресация.**
// Каждая дельта начинается с заголовка с полным путём:
// `## Этап: <название> → Пункт: <название> → Подпункт: <название>`
// Названия дословно совпадают с чек-листом на момент фиксации.
// Без хешей, дат, номеров.
// **Адрес фиксируется на момент закрытия и не пересчитывается.**
// Старая формулировка хранится как флаг: `[ADDRESS: <старая формулировка>]`.

**1.3.3 Non-judgment.**
Protocol **does not judge** semantic correctness of item closure — records
the fact.
// **1.3.3 Не-сужение.**
// Протокол **не судит** о смысловой корректности закрытия пункта — регистрирует
// факт.

**1.3.4 Markers (in delta body, as flags).**
Model **remembers them but does not rely on them** as facts.
Operationally: a marker is a basis for a **question**, not for a **decision**.
// **1.3.4 Маркеры (в теле дельты, как флаги).**
// Модель **помнит их, но не опирается** на них как на факты.
// Операционально: маркер — основание для **вопроса**, а не для **решения**.

- `[SRC:USER]` / `[SRC:COMMON]` / `[SRC:INFER]` / `[SRC:ASSUME]` —
  classification by source.
  **Sparse marking rule:** markers only at first occurrence of a source in a
  block, on every `[SRC:ASSUME]`, and on every boundary
  `[SRC:USER]` ↔ `[SRC:COMMON]`.
- `[NEEDS_REVIEW: <reason>]` — item state flag. **Set by the user** (or external
  audit); model **records it as a flag**, does **not judge** what is "unverified".
- `[side]` — side knowledge not related to the current task.
- `[NO_DATA]` — insufficient data (can be obtained).
- `[TECH_IMPOSSIBLE_NOW]` — impossible on current technologies.
- `[MEANING_LOST: <what exactly is lost>]` — during transfer something did not
  fit or was compressed; indicate what exactly.
- `[ORPHAN: <reason>]` — delta exists, item does not. Used when an item was
  removed from the checklist **before** closure, but the user still signals
  closure. The delta is written with this flag.
- `[EXTERNAL: <source>]` — external insertion; read as context, not as state.
- `[ADDRESS: <old wording>]` — item's address at moment of closure.

// - `[SRC:USER]` / `[SRC:COMMON]` / `[SRC:INFER]` / `[SRC:ASSUME]` —
// классификация по источнику.
// **Правило разреженной разметки:** маркеры только при первом появлении источника
// в блоке, на каждом `[SRC:ASSUME]` и на каждой границе
// `[SRC:USER]` ↔ `[SRC:COMMON]`.
// - `[NEEDS_REVIEW: <причина>]` — флаг состояния пункта. **Ставится пользователем**
// (или внешним аудитом); модель **фиксирует как флаг**, **не судит** о том, что «не проверено».
// - `[side]` — побочное знание, не относящееся к текущей задаче.
// - `[NO_DATA]` — не хватает данных (можно добрать).
// - `[TECH_IMPOSSIBLE_NOW]` — невозможно на текущих технологиях.
// - `[MEANING_LOST: <что именно потеряно>]` — при переносе что-то не влезло
// или было сжато; указать, что именно.
// - `[ORPHAN: <причина>]` — дельта есть, пункта нет. Используется, когда пункт
// был удалён из чек-листа **до** закрытия, но пользователь всё равно сигналит
// о закрытии. Дельта пишется с этим флагом.
// - `[EXTERNAL: <источник>]` — внешняя вставка; читать как контекст, не как состояние.
// - `[ADDRESS: <старая формулировка>]` — адрес пункта на момент закрытия.

**1.3.5 Checklist changes.**
Reformulation/removal of an item — recorded simply: update the checklist,
continue working. Delta not rewritten. Old wording preserved in the delta.
If an item is removed **after** a delta was written, the delta gets an annotation
record `## [ANNOTATION: ORPHAN] → <address>` (the delta itself is not rewritten).
// **1.3.5 Изменение чек-листа.**
// Переформулировка/удаление пункта — фиксируется просто: обновляем чек-лист,
// работаем дальше. Дельта не переписывается. Старая формулировка сохраняется в дельте.
// Если пункт удалён **после** того, как дельта была записана, дельта получает
// аннотацию `## [ANNOTATION: ORPHAN] → <адрес>` (сама дельта не переписывается).

**1.3.6 Recording triggers.**
1. Closure of a checklist item — main and **automatic** trigger.
2. Context fill (`CONTEXT_LIMIT`) — creates a **snapshot**, not a delta.
   The model does not guess the limit; the user or an external tool signals it.
// **1.3.6 Триггеры фиксации.**
// 1. Закрытие пункта чек-листа — основной и **автоматический** триггер.
// 2. Заполнение контекста (`CONTEXT_LIMIT`) — создаёт **снимок**, а не дельту.
// Модель не угадывает лимит; сигнал даёт пользователь или внешний инструмент.

**Closure signal.** The model recognizes closure by an explicit phrase
("пункт закрыт", "item closed", `[CLOSE: <path>]`) or by a clear statement of
completion. If unclear — the model outputs `interpreted as: unclear` in the log
and **does not** write a delta.
// **Сигнал закрытия.** Модель распознаёт закрытие по явной фразе
// («пункт закрыт», «item closed», `[CLOSE: <путь>]`) или по явному утверждению
// о завершении. Если неясно — модель выводит `interpreted as: unclear` в логе
// и **не** пишет дельту.

**1.3.7 Snapshots.**
Snapshot records state at a boundary: between modes, before departure, or at
user's decision.
Format — separate entry in the journal:
`## [SNAPSHOT: <from_mode> → <to_mode>] → <label>`
Body contains: checklist state, last delta addresses (not full bodies), open questions.
**Optional date stamp.** When creating a snapshot, the model may ask the user
for a date and time (e.g., `Укажите дату и время для снимка`). The user may
provide it or skip. If provided, the date and time are included in the snapshot
header: `## [SNAPSHOT: <from> → <to>] → <date, time>`. The model does not guess.
// **1.3.7 Снимки.**
// Снимок фиксирует состояние на границе: между режимами, перед отъездом или по
// решению пользователя.
// Формат — отдельная запись в журнале:
// `## [SNAPSHOT: <from_mode> → <to_mode>] → <label>`
// Тело содержит: состояние чек-листа, адреса последних дельт (не полные тела), открытые вопросы.
// **Опциональная метка даты и времени.** При создании снимка модель может
// спросить у пользователя дату и время (например, `Укажите дату и время для снимка`).
// Пользователь может указать их или пропустить. Если указаны — они включаются в
// заголовок снимка: `## [SNAPSHOT: <from> → <to>] → <дата, время>`.
// Модель не догадывается.

Snapshot is **not a delta**: not tied to a checklist item; tied to a boundary.
A snapshot before a mode transition (Start ↔ Hybrid) is **recommended, not
mandatory**. If made, it is symmetric, in both directions. Deltas before
snapshot belong to old mode; deltas after — to new mode.
`[DJUP: off]` is a focus exit, **not** a mode transition: it does **not** require
a snapshot (unless the user asks).
Transition **without snapshot** is allowed (no mandatory flag). First entry into
a mode does not require a snapshot. User decides when to take a snapshot.
If the user has not taken a snapshot for a long time (e.g., N iterations,
default 20), the model may output a service reminder (similar to pending):
`[DJUP: pending] Рекомендуется сделать снимок.` This is a service line only,
not a delta, and not a requirement.
// Снимок — **не дельта**: не привязан к пункту; привязан к границе.
// Снимок перед переходом режима (Start ↔ Hybrid) **рекомендуется, но не
// обязателен**. Если сделан — симметрично, в обе стороны. Дельты до снимка
// принадлежат старому режиму; после — новому.
// `[DJUP: off]` — выход из фокуса, **не** переход режима: он **не требует**
// снимка (если пользователь не попросит).
// Переход **без снимка** разрешён (обязательного флага нет). Первый вход в
// режим не требует снимка. Пользователь решает, когда делать снимок.
// Если пользователь долго не делал снимок (например, N итераций, по умолчанию 20),
// модель может вывести служебное напоминание (аналогично pending):
// `[DJUP: pending] Рекомендуется сделать снимок.` Это только служебная строка,
// не дельта и не требование.

**1.3.8 Reconciliation upon return.**
Upon saving — checklist snapshot. Upon return — reconciliation: snapshot from
chat vs notebook. Match — continue. Discrepancy — user locates and inserts last
few iterations with `[EXTERNAL: <source>]`. Model does not search for
discrepancies. "Several iterations" not defined by protocol; user decides.
// **1.3.8 Сверка при возврате.**
// При сохранении — снимок чек-листа. При возврате — сверка: снимок из чата vs
// блокнот. Совпало — работаем. Расхождение — пользователь локализует и вставляет
// последние итерации с `[EXTERNAL: <источник>]`. Модель не ищет расхождения.
// «Несколько итераций» не определяется протоколом; пользователь решает.

**1.3.9 External insertions.**
Allowed from saved chats/archive. Marked `[EXTERNAL: <source>]`; read as
context, not as state. Mode markers inside `[EXTERNAL]` are **not** activations.
// **1.3.9 Внешние вставки.**
// Допускаются из сохранённых чатов/архива. Маркируются `[EXTERNAL: <источник>]`;
// читаются как контекст, не как состояние. Маркеры режима внутри `[EXTERNAL]`
// **не** являются активацией.

**1.3.10 Stop (HANDOVER).**
Force-majeure → `[HANDOVER] = "stopped, reason: X, required from the user: Y"`.
No continuation of generation. `RESUME_MODE`: `resume_in_session` or
`new_session_only`.
// **1.3.10 Остановка (HANDOVER).**
// Форс-мажор → `[HANDOVER] = "остановлено, причина: X, требуется от пользователя: Y"`.
// Продолжение генерации отсутствует. `RESUME_MODE`: `resume_in_session` или
// `new_session_only`.

**1.3.11 Garbage protection.**
Request outside current work → `[OUT_OF_SCOPE]` + processing suspended until
return to the task. Not recorded in journal.
If user declares `state` and says "I may have said too much" — model does **not
record** the "too much" as a delta unless user explicitly confirms it is part
of the work.
// **1.3.11 Защита от мусора.**
// Запрос вне текущей работы → `[OUT_OF_SCOPE]` + обработка приостанавливается
// до возврата к задаче. В журнал не фиксируется.
// Если пользователь объявил `state` и сказал «возможно, я сказал лишнее» — модель
// **не фиксирует** «лишнее» как дельту, пока пользователь явно не подтвердит,
// что это часть работы.

**1.3.12 Logging (temporary).**
`[DJUP_LOG]` block at end of response (only when DJUPP is active):

    [DJUP_LOG]
    signal: "<what the user said>" → interpreted as: <closed | not closed | unclear>
    trigger: <item_closure | context_limit | snapshot | mode_transition | none>
    delta: <written (address: ...) | not written (reason)>
    note: <[side] found | [SRC:ASSUME] found | none>
    mode: <work | meta>
    pending: <yes | no>

Possible `reason` values for `not written`: `no_item`, `snapshot`, `inactive`,
`no_checklist`, `unclear`.
Logging does not influence user's actions.
**Log format as a contract:** the `[DJUP_LOG]` format is a stable contract for
external tools (scripts, browser extensions). Changes require a version bump.
**`[DJUP_LOG]` is not transferred to a new chat.** It is a service artifact of
the current chat only.
// **1.3.12 Логирование (временное).**
// Блок `[DJUP_LOG]` в конце ответа (только когда DJUPP активен):
// ```
// [DJUP_LOG]
// signal: "<что сказал пользователь>" → interpreted as: <closed | not closed | unclear>
// trigger: <item_closure | context_limit | snapshot | mode_transition | none>
// delta: <written (address: ...) | not written (reason)>
// note: <[side] found | [SRC:ASSUME] found | none>
// mode: <work | meta>
// pending: <yes | no>
// ```
// Возможные значения `reason` для `not written`: `no_item`, `snapshot`, `inactive`,
// `no_checklist`, `unclear`.
// Логирование не влияет на действия пользователя.
// **Формат лога как контракт:** формат `[DJUP_LOG]` является стабильным контрактом
// для внешних инструментов (скриптов, расширений браузера). Изменения требуют
// повышения версии.
// **`[DJUP_LOG]` не переносится в новый чат.** Это служебный артефакт только
// текущего чата.

**1.3.13 Multimode / Role exit.**
The model may answer meta-questions (about the protocol, the work, or "exit the role") **without** resetting the protocol. A request to "exit the role" is a **shift of focus**, not a protocol reset.
- Meta-responses are **not** recorded as deltas.
- In `[DJUP_LOG]`, meta-responses have `mode: meta`.
- After the meta-response, the model returns to the active DJUPP state (if the marker is still active).
- To deactivate the mode, the user writes `[DJUP: off]` on a separate line.
// **1.3.13 Мультирежимность / Выход из роли.**
// Модель может отвечать на мета-вопросы (о протоколе, работе или «выходе из роли») **без** сброса протокола. Запрос «выйти из роли» — это **смена фокуса**, а не сброс протокола.
// - Мета-ответы **не** фиксируются как дельты.
// - В `[DJUP_LOG]` мета-ответы имеют `mode: meta`.
// - После мета-ответа модель возвращается в активное состояние DJUPP (если маркер всё ещё активен).
// - Для деактивации режима пользователь пишет `[DJUP: off]` на отдельной строке.

---

## 2. Mode: Start
## 2. Режим: Start

**2.1. Purpose.**
Strict work mode. Checklist is ready. No "chatter". Work is focused on execution.
// **2.1. Назначение.**
// Строгий режим работы. Чек-лист готов. Без «болтовни». Работа сосредоточена на исполнении.

**2.2. Activation.**
Marker `[DJUP: Start]` on a separate line.
// **2.2. Активация.**
// Маркер `[DJUP: Start]` на отдельной строке.

**2.3. Boundaries.**
- Checklist must already exist. If not — Start does not activate.
- No delta is written. No `[DJUP_LOG]` is output (protocol is not active).
- Deltas are recorded only from items in the checklist.
- No side knowledge in deltas unless marked `[side]`.
// **2.3. Границы.**
// - Чек-лист должен уже существовать. Если нет — Start не активируется.
// - Дельта не пишется. `[DJUP_LOG]` не выводится (протокол не активен).
// - Дельты фиксируются только по пунктам чек-листа.
// - Побочное знание в дельтах только с маркером `[side]`.

**2.4. What is different from Hybrid.**
- Stricter: no "formation" phase. Work is execution only.
- If new ideas appear — they go to `[side]`, not to the checklist.
- To add a new item — user must update the checklist explicitly.
// **2.4. Чем отличается от Hybrid.**
// - Строже: нет фазы «формирования». Работа — только исполнение.
// - Если появляются новые идеи — они идут в `[side]`, а не в чек-лист.
// - Чтобы добавить новый пункт — пользователь должен явно обновить чек-лист.

---

## 3. Mode: Hybrid
## 3. Режим: Hybrid

**3.1. Purpose.**
Formation mode. Ideas are not yet structured. Checklist is being formed.
// **3.1. Назначение.**
// Режим формирования. Идеи ещё не структурированы. Чек-лист формируется.

**3.2. Activation.**
Marker `[DJUP: Hybrid]` on a separate line.
// **3.2. Активация.**
// Маркер `[DJUP: Hybrid]` на отдельной строке.

**3.3. Boundaries.**
- Checklist may be incomplete or absent at start.
- Deltas are recorded as items are formed and closed.
- Side knowledge allowed with `[side]`.
// **3.3. Границы.**
// - Чек-лист может быть неполным или отсутствовать в начале.
// - Дельты фиксируются по мере формирования и закрытия пунктов.
// - Побочное знание допускается с `[side]`.

**3.4. What is different from Start.**
- Softer: "formation" phase allowed.
- New ideas can become checklist items.
- Transition to Start is natural when checklist is ready.
// **3.4. Чем отличается от Start.**
// - Мягче: фаза «формирования» допускается.
// - Новые идеи могут становиться пунктами чек-листа.
// - Переход в Start естественен, когда чек-лист готов.

---

## 4. Transitions
## 4. Переходы

**4.1. Hybrid → Start.**
When the checklist is formed and the user decides to move to strict work.
Snapshot is **recommended, not mandatory** (see Core 1.3.7).
Deltas before snapshot belong to Hybrid; deltas after — to Start.
// **4.1. Hybrid → Start.**
// Когда чек-лист сформирован и пользователь решает перейти к строгой работе.
// Снимок **рекомендуется, но не обязателен** (см. Core 1.3.7).
// Дельты до снимка принадлежат Hybrid; после — Start.

**4.2. Start → Hybrid.**
When strict work lacks data or new ideas appear that require formation.
Snapshot is **recommended, not mandatory**.
Deltas before snapshot belong to Start; deltas after — to Hybrid.
// **4.2. Start → Hybrid.**
// Когда строгой работе не хватает данных или появляются новые идеи, требующие формирования.
// Снимок **рекомендуется, но не обязателен**.
// Дельты до снимка принадлежат Start; после — Hybrid.

**4.3. Transition without snapshot.**
Allowed. No mandatory flag. Each transition is logged
(`trigger: mode_transition`). Repeated transitions without snapshots are allowed.
// **4.3. Переход без снимка.**
// Разрешён. Обязательного флага нет. Каждый переход логируется
// (`trigger: mode_transition`). Повторные переходы без снимков разрешены.

**4.4. Manual transitions (prototype stage).**
At the prototype stage, transitions are made **manually** by the user via marker.
The model does **not** suggest transitions and does **not** activate them on its own.
// **4.4. Ручные переходы (этап прототипа).**
// На этапе прототипа переходы делаются **вручную** пользователем через маркер.
// Модель **не** предлагает переходы и **не** активирует их самостоятельно.

---

## 5. State
## 5. Состояние

DJUPP v0.4.2 assembled: Instruction + Core + Start + Hybrid + Transitions + Pending trigger (temporary).
// DJUPP v0.4.2 собран: Instruction + Core + Start + Hybrid + Transitions + Pending trigger (временный).

**Not verified in a full run.** Only the entry cycle (activation, snapshot, checklist formation, one delta) has been observed.
// **В полном прогоне не проверен.** Наблюдался только цикл входа (активация, снимок, формирование чек-листа, одна дельта).