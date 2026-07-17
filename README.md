# JSON Templates for Math Problems

Шаблоны математических задач в JSON-формате для генератора тестов.

## Структура

```
templates/
├── index.json              # Оглавление всех категорий
├── arifmetika.json         # 🔢 Арифметика (5 шаблонов)
├── drobi.json              # 🔣 Дроби (2)
├── protsenty.json          # 💯 Проценты (2)
├── uravneniya.json         # 📐 Уравнения (5)
├── geometriya.json         # 📏 Геометрия (4)
├── dvizhenie.json          # 🚗 Движение (2)
├── rabota.json             # 🔧 Работа (1)
├── logika.json             # 🧩 Логика (2)
├── trigonometriya.json     # 📐 Тригонометрия (2)
├── logarifmy.json          # 📊 Логарифмы (2)
├── proizvodnaya.json       # ∫ Производная (2)
├── veroyatnost.json        # 🎲 Вероятность (2)
├── prochee.json            # 📦 Прочее (1)
├── complex_functions.py    # Сложные шаблоны (Python)
└── template_loader.py      # Загрузчик
```

## Формат шаблона

```json
{
  "name": "Название шаблона",
  "desc": "Описание",
  "category": "Арифметика",
  "grades": ["5", "6"],
  "difficulties": ["Easy", "Medium", "Hard"],
  "q_template": "{a} + {b} =",
  "answer_expr": "a + b",
  "vars": ["a", "b"]
}
```

Поля `q_template`, `answer_expr`, `vars` — для простых шаблонов.
Поле `func_name` — для сложных (функция в complex_functions.py).

## Использование

```python
from templates.template_loader import load_all_templates
templates = load_all_templates()
# templates["Сложение"]["func"](x, y, difficulty) → (question, answer)
```
