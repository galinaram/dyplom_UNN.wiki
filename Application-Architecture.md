
## 💻 **Application-Architecture** - Архитектура приложения

```markdown
# 💻 Архитектура приложения

## Структура проекта
```text
src/
├── calculations/
│ └── compute.py # Математический аппарат
├── gui/
│ └── interface.py # Управление интерфейсом
├── plot/
│ └── plotter.py # Визуализация графиков
└── tabs/ # Вкладки GUI
├── login.py # Стартовая страница
├── main_tab.py # Главная вкладка
├── params_tab.py # Ввод параметров
├── plot_tab.py # Построение графиков
└── help_tab.py # Справка
```


## Основные модули

### 1. compute.py - Математические расчеты
```python
# Расчет электродинамической силы
def calculate_sigma(params)

# Расчет комплексной функции
def calculate_w(omega, params)

# Вычисление границы устойчивости
def compute_stability_boundary(params, omega_min, omega_range, step)
```

### 2. interface.py - Управление интерфейсом
```python
# Создание и управление GUI
def run_interface()
```
### 3. plotter.py - Визуализация
```python
# Построение графика устойчивости
def plot_stability_boundary(real_values, imag_values)
```

## Взаимодействие компонентов
```text
graph TB
    A[Пользователь] --> B[Tkinter GUI]
    B --> C[ParamsTab - Ввод параметров]
    B --> D[PlotTab - Построение графиков]
    C --> E[Compute Module]
    D --> E
    E --> F[Расчет sigma]
    E --> G[Расчет W(ω)]
    E --> H[Построение D-разбиения]
    H --> I[Matplotlib Visualization]
    I --> J[Анализ устойчивости]
```

## Классы данных

### Модель параметров

Параметры хранятся в структуре:
```python
{
    'mu0': {'value': 1.25e-6, 'description': 'Магнитная постоянная'},
    'I': {'value': 1000, 'description': 'Ток дуги'},
    # ... другие параметры
}
```
[⬅️ Назад](Mathematical-Model) | [Далее ⚙️](User-Guide)