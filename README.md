# Priorización de Hipótesis y Análisis de Test A/B — Tienda Online
El departamento de marketing tiene nueve hipótesis para aumentar ingresos 
pero recursos limitados. ¿Cuál implementar primero? Y una vez implementada, 
¿los datos del test A/B confirman que funcionó?

### Herramientas y tipo de proyecto
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/MATPLOTLIB-blue?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/SEABORN-blue?style=for-the-badge)
![Análisis de Datos](https://img.shields.io/badge/AN%C3%81LISIS_DE_DATOS-blue?style=for-the-badge)
![Pruebas de Hipótesis](https://img.shields.io/badge/PRUEBAS_DE_HIP%C3%93TESIS-blue?style=for-the-badge)
![A/B Testing](https://img.shields.io/badge/A%2FB_TESTING-blue?style=for-the-badge)
![Análisis de Valores Atípicos](https://img.shields.io/badge/AN%C3%81LISIS_DE_VALORES_AT%C3%8DPICOS-blue?style=for-the-badge)

## Preguntas clave:
1. ¿Qué hipótesis de mejora tiene mayor potencial de impacto según ICE y RICE?
2. ¿Cambia la priorización al incorporar el alcance como factor?
3. ¿El grupo B muestra una conversión estadísticamente superior al grupo A?
4. ¿La diferencia en ingresos entre grupos es real o está dominada por 
   valores atípicos?

## Metodología
**Parte 1 — Priorización de hipótesis:** Se aplicaron los frameworks ICE 
(Impact × Confidence ÷ Effort) y RICE (Reach × Impact × Confidence ÷ Effort) 
a nueve hipótesis de mejora, comparando cómo cambia el ranking al incorporar 
el alcance como variable.

**Parte 2 — Análisis del test A/B:** Se analizaron 1,197 órdenes de usuarios 
divididos en grupos A y B durante agosto de 2019. Se identificaron y eliminaron 
58 usuarios presentes en ambos grupos para evitar contaminación cruzada. Se 
construyeron métricas acumuladas de ingresos, conversión y ticket promedio. 
Se definió el percentil 99 del precio de pedidos ($830) como umbral de anomalía 
y se realizaron pruebas estadísticas con datos sin filtrar y filtrados para 
validar la robustez de los resultados.

## Insights clave:

**Priorización de hipótesis:**

1. **RICE y ICE priorizan hipótesis distintas — el alcance es determinante.** 
La hipótesis 8 lidera el ranking ICE por alto impacto y confianza, pero cae 
al quinto lugar en RICE por su alcance mínimo (1/10). La hipótesis 7 sube 
al primer lugar en RICE por combinar alcance masivo (10/10) con buen impacto 
y confianza.

2. **RICE es el framework correcto para una tienda online.** Una hipótesis 
de alto impacto pero bajo alcance genera menos valor de negocio que una de 
impacto moderado pero alcance masivo cuando el objetivo es maximizar ingresos 
a escala.

**Test A/B:**

3. **Un solo outlier distorsionó completamente la métrica de ingresos.** 
Una transacción de ~$19,920 del grupo B el 19 de agosto generó una ventaja 
aparente del 27.8% en ticket promedio que desapareció al filtrar datos 
(diferencia real: -1.4%, p = 0.877).

4. **La ventaja del grupo B en conversión es real y se fortalece al filtrar 
outliers.**

   | Métrica | Sin filtrar | Filtrado |
   |---|---|---|
   | Diferencia en conversión | +16% (p = 0.011) | +19.2% (p = 0.006) |
   | Diferencia en ticket promedio | +27.8% (p = 0.862) | -1.4% (p = 0.877) |

5. **El grupo A concentraba más usuarios anómalos que el B** (12 vs 7), 
por lo que al filtrarlos el grupo A perdió proporcionalmente más compradores, 
haciendo más evidente la ventaja real del grupo B en conversión.

## Conclusión
Se recomienda detener la prueba y declarar al grupo B como ganador. La 
conversión es la métrica más relevante para medir el impacto real del test 
— el grupo B la supera en 19.2% con p = 0.006, resultado estadísticamente 
significativo y consistente tanto con datos sin filtrar como filtrados. La 
ausencia de diferencia en ticket promedio confirma que la mejora es en 
captación de compradores, no en valor de compra individual.

## Diccionario de datos

**`hypotheses_us.csv` — hipótesis de mejora:**
- `Hypotheses` — descripción breve de la hipótesis
- `Reach` — alcance del usuario (escala 1-10)
- `Impact` — impacto en usuarios (escala 1-10)
- `Confidence` — confianza en la hipótesis (escala 1-10)
- `Effort` — recursos necesarios para probar la hipótesis (escala 1-10, 
  mayor valor = más recursos)

**`orders_us.csv` — pedidos registrados:**
- `transactionId` — identificador del pedido
- `visitorId` — identificador del usuario
- `date` — fecha del pedido
- `revenue` — ingresos del pedido
- `group` — grupo del test A/B (A o B)

**`visits_us.csv` — visitas por grupo y fecha:**
- `date` — fecha del registro
- `group` — grupo del test A/B (A o B)
- `visits` — número de visitas en esa fecha para ese grupo

## Cómo reproducir el análisis

```bash
git clone https://github.com/sgcuervo/ab-test-analysis-online-store

cd ab-test-analysis-online-store

pip install -r requirements.txt

jupyter notebook analysis.ipynb
```
Los datasets originales están incluidos en `/datasets/`.
