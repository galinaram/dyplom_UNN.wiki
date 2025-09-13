
# 📐 Математическая модель

## Основные уравнения системы

### Приведенная электродинамическая сила

```python
def calculate_sigma(params):
    mu0 = get_param_value(params, 'mu0')
    I1 = get_param_value(params, 'I')
    alfa3 = get_param_value(params, 'alfa')
    betta3 = get_param_value(params, 'betta')
    # ... расчет sigma
```

### Формула:
```text
σ = (μ₀ * I₁ * ((α₃ + β₃ * l_g) + I₁ * R) * β₃ * l * (l²/2 + l₁ * l)) / 
   (2 * π * r₁₃ * (I₁ * (R² + X²) + R * (α₃ + β₃ * l_g)))
```

## Комплексная функция W(ω)
```python
def calculate_w(omega, params):
    c = get_param_value(params, 'c')
    J = get_param_value(params, 'J')
    b = get_param_value(params, 'b')
    tau = get_param_value(params, 't')
    sigma = calculate_sigma(params)
    
    p = complex(0, omega)
    P1 = J * p**2 + b * p + c
    P2 = J * p**2 + b * p + c
    
    # Расчет комплексной функции
    term1 = 8 * sigma**3 * cmath.exp(-3 * p * tau)
    term2 = (40 * c + 8 * P1 + P2) * sigma**2 * cmath.exp(-2 * p * tau)
    term3 = (64 * c**2 + 32 * P1 + 2 * P2) * c * sigma * cmath.exp(-p * tau)
    term4 = 32 * c**3 + (32 * P1 + P2) * c**2
    
    w = (term1 - term2 + term3 - term4) / (P1**2 * P2)
    return w
```

## Параметры системы
- J - момент инерции
- b - коэффициент демпфирования
- c - жесткость
- τ (tau) - время запаздывания
- σ (sigma) - приведенная электродинамическая сила
- α, β - коэффициенты электродинамической силы

## Критерий устойчивости

Устойчивость определяется положением точки (-1, 0) относительно кривой D-разбиения:
- Точка (-1, 0) вне кривой → система устойчива
- Точка (-1, 0) внутри кривой → система неустойчива

[⬅️ Назад](Getting-Started) | [Далее 💻](Application-Architecture)
