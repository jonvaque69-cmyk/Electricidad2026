# Electricidad 2026
Análisis de Demanda, Generación y Clima Eléctrico en España (2023–2026)

# La electricidad en Data

Proyecto de análisis de datos realizado para la Prueba individual · Sesión 03 (Career Tech Hub), combinando Python (pandas) y SQL (sqlite3) sobre datos de demanda eléctrica, generación por tecnología y meteorología en España entre enero de 2023 y noviembre de 2026.

## · LOS DATOS

De dónde salen: Conjunto de datos de la sesión que incluye el libro Excel electricidad_para_panel.xlsx (hojas dias y generacion) y la base de datos relacional SQLite electricidad.db (tablas ciudades, demanda, festivos, generacion, predicciones y tiempo, además de las vistas tabla_dias y temperatura_nacional).

## · Cuántos son:

Hoja dias: 1415 filas y 8 columnas (fecha, dia_semana, mes, festivo, descanso, t_med, demanda_gwh, año), desde el 2023-01-01 hasta el 2026-11-15.

Tabla tiempo: 8496 filas y 8 columnas (fecha, ciudad, t_max, t_min, t_med, lluvia_mm, viento_kmh, sol_mj) repartidas en 6 ciudades (Madrid, Barcelona, Bilbao, Zaragoza, Sevilla y Valencia).

Tabla generacion: registro diario en GWh desglosado por tecnología y tipo (Renovable / No-Renovable).

## · Qué es cada fila:

En dias y demanda: el consumo eléctrico agregado de un día y su contexto de calendario y temperatura media.

En generacion: la energía generada (gwh) en una fecha concreta por cada tecnología.

En tiempo: el registro meteorológico diario de una ciudad.

## · Qué he trabajado y por qué:

1º Filtrado de los días de alta demanda (demanda_gwh > 800) y comparación entre días laborables y días de descanso (descanso) mediante pivot_table para calcular el ahorro porcentual de consumo cada año.

2º Agrupación por año y mes con groupby e idxmax() / idxmin() para identificar los meses de máxima y mínima demanda media del periodo.

3º Consultas SQL (JOIN, CASE WHEN, strftime('%Y', fecha) y funciones ventana LAG con CTE WITH) para cruzar temperatura y demanda, pasar la generación solar fotovoltaica a TWh y calcular su peso porcentual anual, contar los días de lluvia (>= 1 mm) por ciudad y detectar los mayores saltos diarios de demanda.

## ·  QUÉ HE DESCUBIERTO

-Picos de demanda por encima de 800 GWh: En 2026 se superan los 800 GWh en 64 días, una cifra superior a la suma de los tres años anteriores juntos (16 en 2023 + 10 en 2024 + 25 en 2025 = 51 días).

-Menor consumo en días de descanso: En los días de descanso se consume en torno a un 14 % menos de electricidad que en los días laborables a lo largo de los cuatro años analizados (14,44 % en 2023, 13,81 % en 2024, 13,55 % en 2025 y 14,25 % en 2026).

-Extremos mensuales de demanda media: El mes con mayor demanda media fue julio de 2026 (814,83 GWh), mientras que el de menor demanda media fue abril de 2023 (610,56 GWh).

-Calor extremo vs. calendario vacacional: En los 5 días más calurosos del periodo (alrededor de 31 °C de media nacional) existen variaciones importantes en la demanda (entre 698 y 805 GWh), ya que casi todos caen en agosto y coinciden con vacaciones u operaciones salida/retorno.

-Crecimiento de la energía solar fotovoltaica: La generación solar fotovoltaica pasa de representar el 14,21 % del total en 2023 (37,45 TWh) al 22,40 % en 2026 (55,41 TWh).

-Lluvia por ciudades: Bilbao lidera con diferencia los días de lluvia (611 de 1416 días con >= 1 mm), mientras que las siguientes ciudades tienen casi la mitad o menos (350 en Barcelona, 305 en Madrid, 269 en Zaragoza, 239 en Sevilla y 218 en Valencia).

-Mayor subida diaria de demanda: El día que más subió la demanda respecto al día anterior fue el 29/04/2025, justo el día después del apagón del 28 de abril, con una subida de 186,71 GWh (pasando de 403,30 GWh a 590,01 GWh; no fue un día de demanda total altísima, pero sí el de mayor diferencia frente al día previo).

## · CONCLUSIONES Y SIGUIENTES PASOS

-Puntos técnicos clave del aprendizaje: Consolidación de tablas dinámicas en pandas (pivot_table), localización de extremos con idxmax() / idxmin() y uso de funciones ventana (LAG) en SQL para análisis de series temporales.

-Límites y líneas futuras: Como ampliación del análisis, quedaría cruzar la demanda real con la tabla predicciones para medir el error de previsión y profundizar en el comportamiento específico de la tabla festivos.

## ·  ESTRUCTURA Y EJECUCIÓN

ElectricidadReto.ipynb: cuaderno principal con el análisis en pandas, las consultas en SQL y la explicación de resultados (Parte D).

datos/: carpeta con electricidad.db y electricidad_para_panel.xlsx.

Requisitos: Python 3 con pandas y openpyxl instalados, manteniendo la carpeta datos en el mismo directorio que el cuaderno.

---





## Cómo ejecutarlo

1. Crear un entorno e instalar las librerías: `pip install -r requirements.txt`
2. El EDA está en `eda.ipynb`.


## Autor
Jon Vaquerizo 

GitHub: jonvaque69-cmyk

