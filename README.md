Генератор документів — Composite + Bridge

Система генерації документів із підтримкою форматів **Markdown**, **HTML** та **plain text**. Демонструє спільну роботу двох структурних патернів: Composite (Компонувальник) та Bridge (Міст).

Структура проєкту

src/
├── interfaces/
│   ├── DocNode.ts           # Інтерфейс для всіх елементів документа
│   └── DocRenderer.ts       # Інтерфейс для рендерерів
├── renderers/
│   ├── BaseRenderer.ts      # Базовий клас з escape() та wrapDocument()
│   ├── HTMLRenderer.ts      # Рендерер HTML з CSS-стилями
│   ├── MarkdownRenderer.ts  # Рендерер Markdown
│   └── PlainTextRenderer.ts # Рендерер plain text
├── nodes/
│   ├── Paragraph.ts         # Параграф
│   ├── List.ts              # Список
│   └── Section.ts           # Секція — вузол дерева (Composite)
├── factories/
│   └── RendererFactory.ts   # Фабрика рендерерів
└── main.ts                  # Точка входу

Встановлення
npm install
Використання

Вивід у консоль
npm start -- markdown   # Markdown формат
npm start -- html       # HTML формат
npm start -- plain      # Plain text формат

Збереження у файл
npm start -- markdown output.md
npm start -- html output.html
npm start -- plain output.txt


Приклад виводу

Markdown
markdown

Структурні патерни

Основні патерни

Розглянемо два важливих структурних патерни.

Composite

Дозволяє створювати деревоподібні структури об'єктів.

- Спрощує структуру
- Гнучкий код
- Легка підтримка

Bridge

Розділяє абстракцію та реалізацію.

- Незалежні зміни
- Краща масштабованість

HTML
html
<!DOCTYPE html>
<html>

<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 800px; margin: 0 auto; }
    h2   { color: #2c3e50; margin-top: 2em; }
    ul   { list-style-type: disc; padding-left: 2em; }
  </style>
</head>

<body>
  <h1>Структурні патерни</h1>

  <h2>Composite</h2>

  <p>Дозволяє створювати деревоподібні структури об&#039;єктів.</p>

  <ul>
    <li>Спрощує структуру</li>
    <li>Гнучкий код</li>
    <li>Легка підтримка</li>
  </ul>
</body>

</html>


lain text

Структурні патерни
==================

Composite
---------

Дозволяє створювати деревоподібні структури об'єктів.

* Спрощує структуру
* Гнучкий код
* Легка підтримка

Патерни проектування

Composite (Компонувальник)

**Де застосовано:** клас `Section` у [src/nodes/Section.ts](src/nodes/Section.ts).

`Section` одночасно реалізує інтерфейс `DocNode` (є елементом документа) і зберігає масив `children: DocNode[]` (є контейнером інших елементів). Метод `render()` рекурсивно викликає `render()` на кожному дочірньому елементі — будь то `Paragraph`, `List` чи вкладена `Section`. Завдяки цьому документ будується як дерево довільної глибини, і жоден елемент не знає, що саме лежить поруч із ним.


doc (Section, h1)
└── patterns (Section, h2)
    ├── Paragraph
    ├── Section "Composite" (h2)
    │   ├── Paragraph
    │   └── List
    └── Section "Bridge" (h2)
        ├── Paragraph
        └── List


Bridge (Міст)

**Де застосовано:** інтерфейс `DocRenderer` та його реалізації у [src/renderers/](src/renderers/).

`Paragraph`, `List` і `Section` нічого не знають про конкретний формат виводу. Вони отримують об'єкт `DocRenderer` через конструктор і просто викликають його методи (`renderParagraph`, `renderList`, `renderHeader`). Завдяки цьому абстракція (структура документа) повністю відокремлена від реалізації (формат рендерингу). Щоб додати новий формат (наприклад, JSON або PDF), достатньо створити новий клас рендерера — жоден файл з `nodes/` змінювати не потрібно.

Розширення

Щоб додати новий формат:

1. Створіть клас у `src/renderers/`, успадкуйте від `BaseRenderer`
2. Реалізуйте `renderHeader`, `renderParagraph`, `renderList`
3. Додайте новий тип до `RendererType` у `src/factories/RendererFactory.ts`
4. Додайте відповідний `case` у метод `create()`
