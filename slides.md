---
theme: seriph
background: https://cover.sli.dev
title: "Agent Skills: від стандарту до власного скіла"
info: |
  ## Agent Skills Workshop
  Структура, валідація, екосистема, best practices, кейс home-catalog.
class: text-center
transition: slide-left
mdc: true
lineNumbers: true
fonts:
  sans: Inter
  mono: Fira Code
themeConfig:
  primary: '#D97706'
---

# Agent Skills: від стандарту до власного скіла

Структура, валідація, екосистема, best practices, кейс `home-catalog`

<div class="pt-12">
  <span class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Натисніть <kbd>Space</kbd> щоб продовжити
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <a href="https://vercel.com/kb/guide/agent-skills-creating-installing-and-sharing-reusable-agent-context" target="_blank" class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    Docs
  </a>
</div>

<!--
Вітаю на воркшопі з Agent Skills! Сьогодні розберемо стандарт, подивимось на реальні приклади від Anthropic та Vercel, і створимо власний скіл.
-->

---
layout: image-left
image: /vyacheslav-koldovskyy.png
---

# В'ячеслав Колдовський

- Ph.D, доцент
- 20+ років в IT
- SoftServe Academy Competence Manager
- Certified Google Cloud Professional Architect
- Ентузіаст Практичного AI
- Ютубер: [youtube.com/@programmingmentorua](https://www.youtube.com/@programmingmentorua)
- Блогер: [t.me/programmingmentor](https://t.me/programmingmentor)
- Лінкедін: [koldovsky](https://www.linkedin.com/in/koldovsky/)

---

# Agenda

Що ми сьогодні розглянемо

<v-clicks>

1. Стандарт і структура `SKILL.md`
2. Валідація через `skills-ref`
3. Розбір `anthropics/skills` — frontend-design, docx
4. Розбір `vercel-labs/agent-skills` — React/Next.js best practices
5. Інсталяція через `skills.sh` / `npx skills`
6. Створення свого скіла — `skills init` та skill-creator
7. Кейс `home-catalog` для nanoclaw

</v-clicks>

<!--
Ось наш план на сьогодні. Пройдемо від теорії стандарту до практики створення власного скіла, з реальними прикладами від Anthropic і Vercel.
-->

---
layout: section
---

# Частина 1: Стандарт і структура

Навіщо потрібні skills та як вони влаштовані

<!--
Починаємо з фундаменту — що таке Agent Skills і яку проблему вони вирішують.
-->

---

# "Blank slate problem"

Навіщо потрібні Agent Skills?

<div class="grid grid-cols-2 gap-8">
<div>

### Проблема

<v-clicks>

- Модель знає загальне, але **не знає твоїх правил**
- Структура репозиторію, дизайн-система, deployment pipeline, "definition of done" — все це невідоме
- Кожного разу пишеш один і той же промпт

</v-clicks>

</div>
<div>

### Рішення

<v-clicks>

- Skills перетворюють "одноразовий промпт" у **версіонований пакет контексту**
- Шерінг між проєктами та командою
- Автоматична активація за контекстом

</v-clicks>

</div>
</div>

<div v-click class="tip-box">
<strong>Ключова ідея:</strong> Skill = повторюваний контекст, запакований як артефакт, з API для агента.
</div>

<!--
Модель загальна — вона не знає вашу архітектуру, конвенції, правила code review. Skills вирішують це, перетворюючи промпти на версіоновані пакети.
-->

---

# Skill vs Skill Package

Два рівні організації

<div class="grid grid-cols-2 gap-8">
<div>

### Skill

<v-clicks>

- Папка з `SKILL.md` + опційні ресурси
- Одна конкретна задача/домен
- Приклад: `home-catalog/SKILL.md`

</v-clicks>

</div>
<div>

### Skill Package

<v-clicks>

- Репозиторій/директорія з багатьма skills
- Приклад: `anthropics/skills` містить `docx`, `frontend-design`, ...
- Інсталюється цілим пакетом або окремими skills

</v-clicks>

</div>
</div>

<v-click>

<div class="tip-box mt-4">
<strong>Active vs Passive context:</strong> Skills = <em>active context</em> (підвантажуються на вимогу) vs <code>AGENTS.md</code> = <em>passive context</em> (завжди присутній).
</div>

</v-click>

<!--
Skill — одна папка з SKILL.md. Skill package — репозиторій з кількома skills. Важливо розуміти різницю між active context (skills) та passive context (AGENTS.md).
-->

---

# Progressive Disclosure

Контекст без роздування вікна

```mermaid {scale: 0.8}
graph LR
    A["1. Metadata"] -->|"name + description"| B["Релевантний?"]
    B -->|Так| C["2. Body SKILL.md"]
    C -->|"Потрібні ресурси?"| D["3. scripts/ references/ assets/"]
    B -->|Ні| E["Пропустити"]
```

<v-clicks>

1. Завантажується **metadata** (`name`, `description`) — агент вирішує, чи релевантний skill
2. Тіло `SKILL.md` підтягується **лише при активації**
3. `scripts/`, `references/`, `assets/` — **лише якщо skill каже їх використати**

</v-clicks>

<div v-click class="tip-box">
<strong>Чому це важливо:</strong> Контекстне вікно обмежене. Progressive disclosure дозволяє мати 50+ skills без перевантаження.
</div>

<!--
Progressive disclosure — ключова архітектурна ідея. Спочатку агент бачить тільки name і description, потім тіло, і тільки потім додаткові ресурси. Це дозволяє масштабувати кількість skills.
-->

---

# Мінімальна анатомія Skill

Що потрібно як мінімум

<div class="grid grid-cols-2 gap-8">
<div>

### Структура файлів

```
my-skill/
  SKILL.md
```

Мінімум — **одна папка з одним файлом**.

</div>
<div>

### Мінімальний SKILL.md

```md
---
name: my-skill
description: >
  What it does.
  Use when ...
  Triggers: "..."
---
# My Skill

Instructions for the agent...
```

</div>
</div>

<v-click>

### Розширена структура

```
my-skill/
  SKILL.md            # Головний файл
  scripts/            # Скрипти ініціалізації, утиліти
  references/         # Додаткова документація
  assets/             # Зображення, шаблони
```

</v-click>

<!--
Мінімум для skill — одна папка з SKILL.md. У файлі обов'язковий YAML frontmatter з name і description. Все інше — опційне.
-->

---

# `description` як тригер

Найважливіше поле у SKILL.md

<v-clicks>

- `description` — **первинний механізм** автопідбору skill
- Агент читає description, щоб вирішити: "чи потрібен цей skill для поточної задачі?"
- Вказуйте **тригери**, **формулювання**, **коли НЕ використовувати**

</v-clicks>

<v-click>

### Патерн "Use when … Triggers … Do NOT use …"

```md
description: >
  Create and edit Microsoft Word (.docx) documents.
  Use when the user asks to create a Word doc, .docx file,
  report, memo, or letter with headers, footers, TOC.
  Triggers: "Word doc", ".docx", "report", "memo", "letter".
  Do NOT use for PDFs, spreadsheets, or Google Docs.
```

</v-click>

<div v-click class="tip-box">
<strong>Правило:</strong> Description = маршрутизатор. Пишіть як логіку роутінгу, не як документацію.
</div>

<!--
Description — найважливіше поле. Це не просто опис, а інструкція для агента, коли активувати skill. Патерн "Use when / Triggers / Do NOT use" — стандарт екосистеми.
-->

---

# Де Skills живуть у проєктах

Шляхи та інсталяція

<v-clicks>

### Project-level (per-project)

```
my-project/
  .cursor/skills/          # Cursor
  .claude/skills/          # Claude Code
```

### Global (per-user)

```
~/.cursor/skills/          # Cursor global
~/.claude/skills/          # Claude Code global
```

### CLI таргетинг

```bash
npx skills add some-package --agent cursor
npx skills add some-package --agent claude
```

</v-clicks>

<div v-click class="tip-box">
<strong>Порада:</strong> Project-level skills подходять для специфічних проєктних правил, global — для загальних інструментів (docx, frontend-design).
</div>

<!--
npx skills вміє ставити skills per-project або globally. Для Cursor project path — .cursor/skills/, global — ~/.cursor/skills/. CLI підтримує --agent flag для таргетингу.
-->

---
layout: section
---

# Частина 2: Валідація

`skills-ref validate` — перевірка відповідності стандарту

<!--
Переходимо до валідації. Як перевірити, що ваш skill відповідає стандарту і не має помилок.
-->

---

# Навіщо валідація?

Проблеми, які вона вирішує

<v-clicks>

- **Не той frontmatter** — відсутні обов'язкові поля `name` / `description`
- **Не та структура** — файли поза очікуваними директоріями
- **Биті посилання** — references на неіснуючі файли
- **CI/CD** — автоматична перевірка при кожному PR
- **Шерінг** — впевненість, що інші зможуть використати ваш skill

</v-clicks>

<div v-click class="warn-box">
<strong>Без валідації:</strong> "чому агент не підхоплює мій skill?" — найчастіше питання, і часто причина — банальна помилка у frontmatter.
</div>

<!--
Валідація ловить типові помилки: неправильний frontmatter, биті посилання, невірну структуру. Це критично для CI і для шерінгу skills між командою.
-->

---

# skills-ref: validate + to-prompt

Reference library для роботи зі skills

<div class="grid grid-cols-2 gap-8">
<div>

### Валідація

```bash
# Валідація окремого skill
skills-ref validate ./skills/home-catalog

# Валідація всього skill package
skills-ref validate ./skills
```

Перевіряє:
- YAML frontmatter
- Обов'язкові поля
- Структуру директорій
- Посилання на ресурси

</div>
<div>

### Prompt XML

```bash
# Збирає skill package у prompt XML
skills-ref to-prompt ./skills > skills.xml
```

Використання:
- Інтеграція skills в агент/рантайм
- Експорт для тестування
- Пакування для deploy

</div>
</div>

<!--
skills-ref — це reference library від agentskills.io. validate перевіряє відповідність стандарту, to-prompt збирає skills у prompt XML для інтеграції в агента.
-->

---

# Валідація в CI

Ідея для GitHub Actions

```yaml
name: Validate Skills
on:
  pull_request:
    paths:
      - 'skills/**'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install skills-ref
        run: npm install -g skills-ref
      - name: Validate changed skills
        run: skills-ref validate ./skills
```

<div class="tip-box">
<strong>Ідея:</strong> pre-commit hook + CI job = skills завжди валідні в main branch.
</div>

<!--
Ідея проста: ганяємо skills-ref validate на кожному PR, який змінює файли в skills/. Це гарантує, що в main branch завжди валідні skills.
-->

---
layout: section
---

# Частина 3: anthropics/skills

frontend-design та docx — патерни від Anthropic

<!--
Подивимось на реальні skills від Anthropic. Вони дуже добре ілюструють best practices побудови skills.
-->

---

# anthropics/skills — характерні риси

Що вирізняє цей skill package

<v-clicks>

- **Агресивний фокус на тригерах** у `description`
- Коротке, процедурне тіло skill
- Мінімум "коли застосовувати" в body (бо body не завантажується до активації)
- Чіткий skill-creator гайд з правилами:
  - *"В description — всі тригери"*
  - *"Не пиши When to Use в body"*

</v-clicks>

<div v-click class="tip-box">
<strong>Філософія:</strong> Description робить всю роботу з маршрутизації. Body — це чиста процедура / checklist.
</div>

<!--
Anthropic підходить дуже прагматично: description — це маршрутизатор, body — це процедура. Мінімум "есе", максимум дії.
-->

---

# frontend-design: ультра-короткий, але жорсткий

Приклад мінімалістичного skill

<div class="grid grid-cols-2 gap-8">
<div>

### Triggers (description)

- Створення UI компонентів
- Дизайн інтерфейсів
- Стилізація
- Responsive layout
- Доступність (a11y)

*Чітко визначено, під які задачі дизайну UI*

</div>
<div>

### Rules (body)

- Типографіка
- Layout / grid
- Колір / контраст
- Spacing система
- Доступність
- Responsive breakpoints
- Анти-патерни: "що НЕ робити"

*Малий body, максимум enforcement*

</div>
</div>

<div v-click class="tip-box">
<strong>Патерн:</strong> Skill як <em>checklist</em> — агент проходить по пунктах і перевіряє кожен. Не "есе", а "контрольний список".
</div>

<!--
frontend-design — це ультра-короткий skill. У description — чіткі тригери під UI задачі. В body — checklist: типографіка, layout, колір, spacing, a11y, responsive. Патерн: малий body, максимум enforcement.
-->

---

# docx: довгий description + quick reference

Приклад операційного skill

<v-clicks>

### Description (тригери)

- `"Word doc"`, `".docx"`, `"report/memo/letter"`
- Згадки про TOC, headers/footers, tracked changes
- **Явне виключення:** *"Do NOT use for PDFs, spreadsheets, Google Docs"*

### Body (процедура)

- Що таке `.docx` (zip з XML)
- Quick reference: чим редагувати / конвертити
- Покрокові інструкції для операцій

</v-clicks>

<div v-click class="tip-box">
<strong>Патерн:</strong> Це <em>операційна інструкція</em>, не "есе". Агент дістає конкретні кроки для конкретної задачі.
</div>

<!--
docx skill — протилежний приклад: довгий description з усіма тригерами і явними виключеннями. Body починається з "що таке .docx", потім quick reference. Це операційна інструкція.
-->

---

# Висновки з Anthropic

Три правила побудови skills

<v-clicks>

### 1. Description = маршрутизатор

Пишіть як логіку роутінгу: тригери, синоніми, виключення

### 2. Body = процедура + hard constraints

Чіткі кроки, checklist, заборони — не "рекомендації"

### 3. Великий контент → виноси в references/

Якщо skill росте — розбий на файли, SKILL.md залишається "table of contents"

</v-clicks>

<!--
Три ключові висновки: description — це роутер, body — це процедура з жорсткими правилами, а великий контент виноситься в окремі файли.
-->

---
layout: section
---

# Частина 4: vercel-labs/agent-skills

React best practices — skill як knowledge base

<!--
Тепер подивимось на інший підхід від Vercel: skill як індекс на великий набір правил.
-->

---

# Skill як індекс на knowledge base

vercel-react-best-practices

<v-clicks>

- **57 правил** у **8 категоріях**
- SKILL.md = "table of contents + quick reference"
- Деталі — в окремих rule файлах + `AGENTS.md`
- Це "повна компіляція" best practices для React/Next.js

</v-clicks>

<v-click>

```
react-best-practices/
  SKILL.md              # Індекс: 57 правил, 8 категорій
  AGENTS.md             # Повна компіляція всіх правил
  rules/
    async-*.md          # Правила async
    bundle-*.md         # Правила bundle size
    server-*.md         # Правила server perf
    render-*.md         # Правила re-render
    ...
```

</v-click>

<!--
Vercel react-best-practices містить 57 правил у 8 категоріях. SKILL.md служить як індекс, а деталі кожного правила — в окремих файлах.
-->

---

# Таксономія і пріоритезація

Категорії з префіксами

| Префікс | Категорія | Пріоритет |
|---------|-----------|-----------|
| `async-` | Async / Data Fetching | Високий |
| `bundle-` | Bundle Size | Високий |
| `server-` | Server Performance | Високий |
| `render-` | Re-render Prevention | Середній |
| `state-` | State Management | Середній |
| `pattern-` | Code Patterns | Середній |
| `type-` | TypeScript | Низький |
| `test-` | Testing | Низький |

<div v-click class="tip-box">
<strong>Навіщо:</strong> Це дає агенту <em>heuristics</em> — з чого починати, що найвпливовіше. Агент не читає всі 57 правил, а фокусується на високопріоритетних.
</div>

<!--
Категорії з префіксами дають агенту евристики: починай з async і bundle (високий пріоритет), потім render і state, а type і test — за потреби.
-->

---

# Приклади правил

Incorrect vs Correct

<div class="grid grid-cols-2 gap-8">
<div>

### Deduplicate requests (SWR)

```tsx
// ❌ Incorrect: кожен компонент
//    робить свій fetch
function Component() {
  const [data, setData] = useState()
  useEffect(() => {
    fetch('/api/data')
      .then(r => r.json())
      .then(setData)
  }, [])
}
```

```tsx
// ✅ Correct: SWR дедуплікує
function Component() {
  const { data } = useSWR(
    '/api/data', fetcher
  )
}
```

</div>
<div>

### Derived state during render

```tsx
// ❌ Incorrect: state + effect
function List({ items }) {
  const [sorted, setSorted]
    = useState([])
  useEffect(() => {
    setSorted([...items].sort())
  }, [items])
}
```

```tsx
// ✅ Correct: derive during render
function List({ items }) {
  const sorted = useMemo(
    () => [...items].sort(),
    [items]
  )
}
```

</div>
</div>

<!--
Два показових правила. Deduplicate requests — SWR замість ручних fetch у кожному компоненті. Derived state — useMemo замість state+useEffect. Формат "incorrect vs correct" дуже зрозумілий для агента.
-->

---

# Висновки з Vercel

Масштабований skill для великої кодової бази

<v-clicks>

- Працює як **контрольований refactor engine**: quick list + глибокі rule pages
- Структура масштабується: **50+ правил** без того, щоб `SKILL.md` став книгою
- Кожне правило — самодостатній файл з "incorrect / correct"
- `AGENTS.md` — "зкомпільований" варіант для always-on контексту

</v-clicks>

<div v-click class="tip-box">
<strong>Порівняння з Anthropic:</strong> Anthropic = маленькі, гострі skills-інструменти. Vercel = масштабований knowledge base з індексом.
</div>

<!--
Vercel показує, як масштабувати skill до 50+ правил. SKILL.md — це індекс, окремі файли — деталі. AGENTS.md — зкомпільований варіант для агентів, які не підтримують progressive disclosure.
-->

---
layout: section
---

# Частина 5: Інсталяція Skills

`npx skills` / `skills.sh` — CLI для роботи зі skills

<!--
Тепер практична частина — як встановлювати та керувати skills через CLI.
-->

---

# Команди CLI

`npx skills` — основні команди

<v-clicks>

```bash
# Встановити skill package
npx skills add <source>

# Пошук skill
npx skills find [query]

# Список встановлених
npx skills list

# Перевірка оновлень
npx skills check

# Оновити skills
npx skills update
```

</v-clicks>

<div v-click class="tip-box">
<strong>Джерело:</strong> <code>source</code> може бути GitHub repo (<code>anthropics/skills</code>), URL, або локальний шлях.
</div>

<!--
npx skills — це основний CLI для роботи зі skills. add встановлює, find шукає, list показує встановлені, check і update — для оновлень.
-->

---

# Встановлення в Cursor

Приклад повного workflow

```bash
# Встановити Vercel React best practices для Cursor
npx skills add vercel-labs/agent-skills --agent cursor
```

<v-click>

### Що відбувається

```
my-project/
  .cursor/
    skills/
      react-best-practices/
        SKILL.md
        AGENTS.md
        rules/
          async-deduplicate-requests.md
          bundle-dynamic-imports.md
          ...
```

</v-click>

<v-click>

### Global install

```bash
# Встановити глобально (для всіх проєктів)
npx skills add anthropics/skills --agent cursor --global
```

Результат: `~/.cursor/skills/docx/SKILL.md`, `~/.cursor/skills/frontend-design/SKILL.md`, ...

</v-click>

<!--
CLI вміє фільтрувати агентів через --agent і ставити skills per-project або globally. Для Cursor project-level — .cursor/skills/, global — ~/.cursor/skills/.
-->

---

# Telemetry

Щоб не було сюрпризів

<v-clicks>

- CLI збирає **anonymous telemetry** для ранжування skills
- Дані: які skills встановлюються, як часто, для якого агента
- **Не збирає:** вміст файлів, промпти, персональні дані

</v-clicks>

<v-click>

### Opt-out

```bash
# Вимкнути telemetry
DISABLE_TELEMETRY=1 npx skills add anthropics/skills

# Або через env variable
export DISABLE_TELEMETRY=1
```

</v-click>

<div v-click class="warn-box">
<strong>Знайте:</strong> Telemetry увімкнена за замовчуванням. Якщо це корпоративне середовище — обговоріть з командою.
</div>

<!--
CLI збирає anonymous telemetry для ранжування skills. Opt-out через DISABLE_TELEMETRY=1. Важливо знати для корпоративних середовищ.
-->

---
layout: section
---

# Частина 6: Створення свого скіла

Від повторюваного workflow до skill

<!--
Тепер найцікавіша частина — як створити свій власний skill.
-->

---

# Від workflow до skill

Як визначити, що варто оформити як skill

<v-clicks>

### Крок 1: Визнач повторювані сценарії

- Review PR з певними правилами
- Генерація документів (.docx, звіти)
- Deployment pipeline
- Інвентаризація / каталогізація
- Code review checklist

### Крок 2: Сформулюй чітко

| Поле | Питання |
|------|---------|
| **Inputs** | Що агент отримує? |
| **Outputs** | Що має бути результатом? |
| **Toolchain** | Які інструменти потрібні? |
| **Safety** | Які обмеження / заборони? |

</v-clicks>

<!--
Перший крок — визначити повторювані сценарії. Другий — чітко сформулювати inputs, outputs, toolchain і safety constraints. Це основа для будь-якого skill.
-->

---

# Scaffold: `npx skills init`

Найпростіший старт

```bash
# Створити SKILL.md в поточній директорії
npx skills init

# Створити папку під skill
npx skills init my-skill
```

<v-click>

### Що створюється

```
my-skill/
  SKILL.md    # Шаблон з frontmatter + базова структура
```

```md
---
name: my-skill
description: >
  TODO: Describe what this skill does and when to use it.
---
# my-skill

TODO: Add instructions here.
```

</v-click>

<div v-click class="tip-box">
<strong>Далі:</strong> Заповніть description з тригерами, напишіть процедуру в body, додайте references/ за потреби.
</div>

<!--
npx skills init — найшвидший спосіб створити skill. Створює папку з шаблонним SKILL.md. Далі — заповнюєте description з тригерами і пишете інструкції.
-->

---

# Альтернатива: skill-creator

Meta-skill для створення skills

<v-clicks>

- `skill-creator` — це skill від Anthropic, який **навчає агента створювати інші skills**
- Чіткі рекомендації:
  - *"В description — всі тригери"*
  - *"Не пиши When to Use в body"*
  - *"Body — процедура, не есе"*
- Підтримує шаблонізацію через `scripts/init_skill.py`

</v-clicks>

<v-click>

### Використання

```bash
# Встановити skill-creator
npx skills add anthropics/skills --agent cursor

# В Cursor: просто попросіть агента
# "Create a new skill for managing Docker containers"
# Агент підхопить skill-creator і створить skill за шаблоном
```

</v-click>

<!--
skill-creator — це meta-skill від Anthropic. Він навчає агента створювати інші skills за правильним шаблоном. Це альтернатива ручному npx skills init.
-->

---

# Як викликати skill в Cursor

Три режими активації

<v-clicks>

### 1. Auto (рекомендовано)

Агент сам підхоплює skill по `description` — якщо ваш запит матчиться з тригерами

### 2. Manual (slash-style)

```
/my-skill
```

Явний виклик конкретного skill

### 3. Тільки ручний режим

```yaml
# В SKILL.md frontmatter (підтримка залежить від агента)
disable-model-invocation: true
```

Skill активується лише при явному виклику

</v-clicks>

<div v-click class="tip-box">
<strong>Best practice:</strong> Пишіть хороші тригери в description — auto-режим працюватиме надійно.
</div>

<!--
Три режими: auto — агент сам вирішує по description, manual — через /my-skill, і only-manual — якщо потрібно заборонити автоактивацію.
-->

---
layout: section
---

# Частина 7: Кейс home-catalog

Домашній інвентар для nanoclaw — реальний skill

<!--
Тепер розберемо реальний skill — home-catalog для домашнього інвентаря. Це повноцінний приклад з data model, операціями та safety rules.
-->

---

# Problem Statement

Домашній інвентар як Obsidian-сумісний vault

<v-clicks>

- **Задача:** CRUD для контейнерів і предметів у домі
- **Формат:** Markdown vault, сумісний з Obsidian
- **Операції:** add / find / move / list / stock adjust / photos
- **Агент:** nanoclaw (Telegram-бот на Claude з MCP)

</v-clicks>

<v-click>

```mermaid {scale: 0.7}
graph LR
    A["Користувач"] -->|"Telegram"| B["nanoclaw"]
    B -->|"MCP tools"| C["Файлова система"]
    C -->|"Markdown"| D["Obsidian Vault"]
    B -->|"home-catalog skill"| E["Правила + процедури"]
```

</v-click>

<div v-click class="tip-box">
<strong>Сильна сторона:</strong> Проста і прозора file-based модель — кожен предмет = один .md файл.
</div>

<!--
home-catalog — це skill для домашнього інвентаря. Дані зберігаються як Markdown файли в Obsidian-сумісному vault. Агент nanoclaw працює через Telegram і використовує цей skill для всіх операцій.
-->

---

# Data Model

Container → Item → Stock Item

<div class="grid grid-cols-2 gap-8">
<div>

### Ієрархія

<v-clicks>

- **Container** = folder + `_container.md`
  - House, Room, Closet, Shelf, Box
- **Item** = `{Title}.md` у папці контейнера
  - Laptop, Jacket, Passport
- **Stock Item** = item + `quantity`/`unit`
  - AA Batteries, Zip Ties, Screws

</v-clicks>

</div>
<div>

### Дерево директорій

```
catalog/
  _container.md         # Home
  Living Room/
    _container.md       # Living Room
    Shelf A/
      _container.md     # Shelf A
      Nintendo Switch.md
      _photos/
        Nintendo Switch.jpg
  Kitchen/
    _container.md       # Kitchen
    AA Batteries.md     # stock_item
```

</div>
</div>

<!--
Data model дуже проста: контейнер — це папка з _container.md, предмет — це Markdown файл з YAML front matter. Stock item — те ж саме, але з quantity і unit.
-->

---

# Front Matter Templates

Шаблони для контейнерів та предметів

<div class="grid grid-cols-2 gap-8">
<div>

### Container

```yaml
---
type: container
id: "a1b2c3d4"
title: "Living Room"
container_kind: "room"
tags: []
created_at: "2026-02-19T12:00:00Z"
updated_at: "2026-02-19T12:00:00Z"
---
Optional notes.
```

ID генерується:
```bash
openssl rand -hex 4  # 8 hex chars
```

</div>
<div>

### Item

```yaml
---
type: item
id: "e5f6a7b8"
title: "Nintendo Switch"
tags: [gaming, electronics]
photos: ["_photos/Nintendo Switch.jpg"]
props:
  brand: "Nintendo"
  model: "Switch OLED"
  price_uah: 15000
  price_date: "2026-02-19"
created_at: "2026-02-19T12:00:00Z"
updated_at: "2026-02-19T12:00:00Z"
---
```

</div>
</div>

<div v-click class="tip-box">
<strong>Фішка:</strong> <code>props</code> — структурований блок під категорії (books / electronics / general / stock). Рекомендовані props визначені в skill.
</div>

<!--
Шаблони жорстко визначені в skill. ID генерується через openssl rand. props — це структурований блок під різні категорії предметів.
-->

---

# Operations як API для агента

Наміри → детерміновані операції

| Операція | Інструмент | Що робить |
|----------|-----------|-----------|
| **find** | `Grep` | Пошук по title / tag / props |
| **list** | `Glob` | Вміст контейнера |
| **move** | `mv` + `Edit` | Переміщення + update `updated_at` |
| **stock adjust** | `Read` → compute → `Edit` | Кількість ± delta, validate ≥ 0 |
| **add photo** | `cp` + `Edit` | `/workspace/media/` → `_photos/` → update YAML |
| **show photo** | `send_photo` MCP | Відправка фото в Telegram |

<v-click>

### Приклад: "Використав 4 батарейки"

```
1. Read → quantity: 24
2. Compute: 24 - 4 = 20
3. Validate: 20 ≥ 0 ✓
4. Edit → quantity: 20, updated_at: now
```

</v-click>

<!--
Кожна операція чітко визначена: find — це Grep, list — це Glob, move — це mv + оновлення timestamps. Skill перетворює наміри користувача в детерміновані кроки.
-->

---

# Safety Rules

Must-have обмеження для агента

<v-clicks>

1. **Stay in the vault** — ніколи не пиши файли за межами `/workspace/catalog/`
2. **Preserve IDs** — ніколи не змінюй поле `id` (ID переживають move і rename)
3. **Update timestamps** — завжди оновлюй `updated_at` при будь-якій зміні
4. **Validate parents** — перед створенням item перевір, що контейнер існує
5. **Non-negative stock** — `quantity` не може бути < 0, повідом про помилку
6. **Readable filenames** — title як filename, unsafe chars замінюються на `-`
7. **One `_container.md` per folder** — рівно один metadata-файл на контейнер

</v-clicks>

<div v-click class="warn-box">
<strong>Критично:</strong> Без safety rules агент може видалити файли поза vault, зламати ID при move, або списати більше stock ніж є.
</div>

<!--
Safety rules — обов'язковий розділ. Без них агент може зробити деструктивні речі: вийти за межі vault, зламати ID, зробити від'ємний stock. Кожне правило має конкретну причину.
-->

---

# Як зробити home-catalog сильнішим

Практичні покращення

<v-clicks>

### 1. Progressive disclosure

SKILL.md великий → винеси "довідники" в `references/`:

- `references/data-model.md`
- `references/frontmatter-templates.md`
- `references/operations.md`
- `references/photo-workflows.md`

### 2. Підсилити triggers у description

Додай синоніми: "інвентаризація", "каталог речей", "де лежить…", "коробка/шафа/полиця", "додай фото", "скільки залишилось батарейок"

### 3. Quick reference зверху body

10–12 найчастіших команд: Add, Find, Move, Stock Adjust, Attach Photo

### 4. Тест-сценарії

`references/examples.md` з 5–7 end-to-end прикладами: "додай Nintendo Switch", "перемісти в Shelf A", "використав 4 батарейки" — golden paths для агента

</v-clicks>

<!--
Чотири конкретні покращення: розбити на references для progressive disclosure, додати синоніми в triggers, quick reference на початку, і тест-сценарії як golden paths.
-->

---
layout: center
class: text-center
---

# Ресурси

<div class="grid grid-cols-2 gap-6 text-left text-sm">
<div>

### Стандарт та архітектура

- [Agent Skills architecture](https://vercel.com/kb/guide/agent-skills-creating-installing-and-sharing-reusable-agent-context)
- [skills-ref validate / to-prompt](https://agentskills.io/integrate-skills)

### CLI

- [npx skills — CLI](https://github.com/vercel-labs/skills)
- [skills.sh CLI docs](https://skills.sh/docs/cli)
- [skills find](https://skills.sh/vercel-labs/skills/find-skills)

</div>
<div>

### Приклади skills

- [anthropics/skills — frontend-design](https://raw.githubusercontent.com/anthropics/skills/main/skills/frontend-design/SKILL.md)
- [anthropics/skills — docx](https://raw.githubusercontent.com/anthropics/skills/main/skills/docx/SKILL.md)
- [vercel-labs/agent-skills — react-best-practices](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/react-best-practices/SKILL.md)

### Meta

- [skill-creator guide](https://skills.sh/anthropics/skills/skill-creator)
- [Cursor + Agent Skills](https://forum.cursor.com/t/how-to-use-agent-skills-in-cursor-ide/149860)

</div>
</div>

<!--
Всі лінки з презентації зібрані тут. Починайте з Vercel KB для розуміння архітектури, потім CLI для практики, і приклади skills для натхнення.
-->

---
layout: center
class: text-center
---

# Дякую! Питання?

<div class="pt-8">

**В'ячеслав Колдовський**

[t.me/programmingmentor](https://t.me/programmingmentor) · [youtube.com/@programmingmentorua](https://www.youtube.com/@programmingmentorua)

</div>

<div class="abs-br m-6">
  <img src="/ssa-logo-white.svg" class="h-12" alt="SSA Logo" />
</div>
