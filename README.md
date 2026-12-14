# Valor Agregado y Aporte Relativo (2016–2024)

**Institución:** Fundación Universitaria Compensar (UCompensar)  
**Equipo investigador:** Monica M. Ruiz, July R. Palechor y Luis E. Ibáñez  

Repositorio con el código reproducible en Google Colab correspondiente al estudio institucional de **Valor Agregado (VA)** y **Aporte Relativo (AR)** en las pruebas **Saber Pro** y **Saber TyT** (2016–2024), emparejadas longitudinalmente con **Saber 11** (2006–2022) sobre una muestra nacional final de $N = 1.551.441$ registros.

## Estructura del repositorio

Por eficiencia computacional y gestión de memoria en Google Colab, la metodología de cuatro fases se divide en dos cuadernos secuenciales:

| Archivo | Fases | Contenido principal |
| :--- | :--- | :--- |
| `modelo_VA_Fases_1_y_2.ipynb` | **Fases 1 y 2** | Consolidación de bases DataIcfes, homologación nominal (*Unipanamericana → UCompensar*), homologación de escala Saber 11 (MCO), cruce individual, filtros de inclusión/exclusión (temporalidad, calidad y representatividad), estandarización Z, limpieza/mapeo de NBC y exportación de `df_maestra_final.csv`. |
| `modelo_VA_Fases_3_y_4.ipynb` | **Fases 3 y 4** | Diagnóstico previo (ICC institucional y por programa), estimación de Modelos Lineales Mixtos (Modelos 1 y 2 institucionales; Modelos 3 y 4 por programa con contrafactual NBC), verificación de supuestos estadísticos, validación de soporte común (*Common Support*) y generación de gráficos de oruga (*Caterpillar Plots*). |

## Resumen metodológico (4 fases)

1. **Fase 1 — Consolidación de Datos:** Integración de repositorios DataIcfes (Saber 11, Saber Pro y Saber TyT), homologación de escalas pre-2014-2 mediante MCO sobre periodos recalificados y cruce longitudinal por estudiante.
2. **Fase 2 — Filtros y Depuración (ICFES, 2021):** Aplicación de ventana temporal (4 a 8 años), exclusión de registros nulos o iguales a cero en los tres módulos genéricos (Razonamiento Cuantitativo, Lectura Crítica e Inglés), control de representatividad, estandarización en escala Z y limpieza/homologación del Núcleo Básico del Conocimiento (NBC).
3. **Fase 3 — Modelos Lineales Mixtos (LMM):** Cálculo del ICC con modelo nulo, estimación mediante REML de los cuatro modelos (VA y AR a nivel Institución–Año y Programa–IES–Año con mínimo 5 IES por NBC) y verificación de supuestos (normalidad Nivel 1 y Nivel 2, homocedasticidad, multicolinealidad VIF, pertinencia multinivel LRT y correlación contexto–BLUPs).
4. **Fase 4 — Validación e Inferencia:** Contracción bayesiana empírica (*shrinkage*), validación de soporte común (curvas KDE, SMD, razón de varianzas, estadístico KS y cobertura P1–P99) y extracción de BLUPs, intervalos de confianza al 95 % y gráficos de oruga.

## Orden de ejecución y datos

1. Ejecutar **`modelo_VA_Fases_1_y_2.ipynb`** para generar el archivo consolidado `df_maestra_final.csv` en Google Drive.
2. Ejecutar **`modelo_VA_Fases_3_y_4.ipynb`** seleccionando `tipos_prueba = ["Pro"]` o `["TyT"]` (o ambos) según el nivel a evaluar.

> **Nota sobre los datos:** Los microdatos oficiales del ICFES (DataIcfes) no se incluyen en este repositorio debido a su volumen y a los términos de uso institucional. Las rutas de lectura se encuentran configuradas al inicio de cada cuaderno para su ejecución en Google Drive.

## Dependencias principales

Los cuadernos están diseñados para ejecutarse directamente en **Google Colab** (Python 3) utilizando librerías estándar del entorno: `pandas`, `numpy`, `scikit-learn`, `statsmodels`, `scipy`, `matplotlib` y `seaborn`.
