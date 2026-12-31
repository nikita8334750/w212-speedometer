![Спидометр W212](docs/cover.svg)

# Спидометр W212

Консольный симулятор приборной панели с расчётом скорости, пробега и расхода топлива по телеметрии.

[Исходный код](w212_speedometer.py) · [Скачать ZIP](https://github.com/nikita8334750/w212-speedometer/archive/refs/heads/main.zip) · [Каталог проектов](https://github.com/nikita8334750/project-lab)

## Два источника данных

| Режим | Когда использовать |
| --- | --- |
| `simulator` | Для демонстрации показаний без входного файла |
| `csv` | Для повторного воспроизведения [примера поездки](data/sample_w212_telemetry.csv) |

Скорость вычисляется по оборотам колеса и сглаживается экспоненциальным фильтром. На панели также видны время поездки, передача и наружная температура. Подключение к CAN автомобиля в проект не входит.

## Запуск

```bash
python3 w212_speedometer.py --mode simulator --duration 12 --hz 4
```

### Запуск по CSV

```bash
python3 w212_speedometer.py --mode csv --csv-path data/sample_w212_telemetry.csv
```

## Формат CSV

```csv
timestamp,wheel_rpm,fuel_lph,gear,outside_temp_c
0.0,0,0.8,P,6.0
0.1,15,1.2,D,6.0
```

## Тесты

```bash
python3 -m unittest discover -s tests -v
```
