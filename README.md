# Hurtos a personas en Colombia (2003–2026)

Análisis exploratorio de las víctimas de hurto a personas en Colombia para responder: **¿dónde y cuándo ocurren más hurtos?**

> Estado: exploración terminada. En progreso: limpieza de datos y análisis por habitante.

![Víctimas de hurto por departamento](reports/figures/mapa_departamentos.png)

## Hallazgos principales

- **Bogotá concentra el 36,3 % de las víctimas del país**, seguida de Antioquia (11,0 %) y Valle del Cauca (9,6 %).
- **Las víctimas se concentran en las grandes ciudades:** los 9 municipios con más víctimas son capitales, y los 10 primeros registros suman el 66 % del total.
- **Las víctimas crecieron unas 12 veces entre 2003 y 2023**, año del máximo (391.005). En 2020 cayeron un 32 %, en coincidencia con la pandemia.
- **Octubre es el mes con más víctimas por día** (457,8), y febrero, aunque parece bajo en el total, es el cuarto más alto al comparar por día.
- **El viernes tiene un 47 % más víctimas que el domingo**, el día más tranquilo de la semana.

![Víctimas por año](reports/figures/victimas_por_anio.png)

![Víctimas por día de la semana](reports/figures/victimas_dia_semana.png)

## Datos

- **Fuente:** [Hurto a personas – datos.gov.co](https://www.datos.gov.co/Seguridad-y-Defensa/HURTO-PERSONAS/4rxi-8m8d), Ministerio de Defensa Nacional. Datos de enero de 2003 a octubre de 2026.
- **Mapa:** [GeoJSON de los departamentos de Colombia](https://gist.github.com/john-guerra/43c7656821069d00dcbc), de John Guerra.
- Cada registro es el total de víctimas reportadas en un municipio en una fecha (657.354 registros).

## Limitaciones

- Los datos cuentan víctimas **reportadas**: los cambios pueden reflejar más hurtos o cambios en la forma de denunciar.
- No incluyen población, así que más víctimas no significa necesariamente más peligro.
- 2026 está incompleto.

## Estructura del proyecto

```
├── data/
│   ├── raw.csv                  # Datos originales
│   └── external/                # GeoJSON de departamentos
├── notebooks/
│   └── 01_exploracion.ipynb     # Análisis exploratorio
├── reports/figures/             # Gráficas usadas en este README
└── requirements.txt
```

## Cómo ejecutarlo

```bash
git clone https://github.com/AlexxSotelo/colombia-theft-analysis.git
cd colombia-theft-analysis
python -m venv .venv
.venv\Scripts\activate        # En Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Luego abre `notebooks/01_exploracion.ipynb` y ejecuta todas las celdas.

## Herramientas

Python · pandas · matplotlib · geopandas · Jupyter

## Autor

José Alexander Sotelo · [LinkedIn](https://www.linkedin.com/in/jose-alexander-sotelo-opayome/) · [GitHub](https://github.com/AlexxSotelo)