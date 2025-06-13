**Fecha:** 5, 6 y 7 de junio del 2025  
**Duración:** 6 horas (3 dashboards × 2 horas cada uno)  
**Archivo final:** `Reto 1 - Practicum Datos & IA.pbix`  
**Enlace Colab:** [Google Colab – Preprocesamiento y Matching](https://colab.research.google.com/drive/1H_PkQWb_lopMdOyNPBOZKkKtstiq_dUo?usp=sharing)

---

## 🎯 Objetivo general de la sesión 

Diseñar, estructurar y completar la serie de dashboards interactivos que visualizan los resultados del emparejamiento de carreras entre la UTPL y otras universidades del Ecuador, basados en similitud textual.

---

## 📊 Paneles desarrollados

Se diseñaron y configuraron **tres dashboards funcionales**, cada uno con enfoque distinto:

---

### 🧩 Dashboard 1 – Distribución geográfica y tabla de detalle

![Screenshot 2025-06-07 222441](https://github.com/user-attachments/assets/6558e9ec-399f-4fc0-a498-d00bad0bc169)

- **Visualizaciones**:
  - Mapa por `PROVINCIA_ORIGEN`
  - Tabla con carreras, universidades y similitud
  - Tarjetas con total de emparejamientos
  - Segmentadores por carrera y modalidad

- **Objetivo**:
  Mostrar el origen territorial de las coincidencias y facilitar la exploración detallada por carrera.

---

### 🧩 Dashboard 2 – Comparativo por campo, modalidad y nivel

![Screenshot 2025-06-07 222435](https://github.com/user-attachments/assets/fc212054-abdd-4de3-a624-e11aa46de5df)

- **Visualizaciones**:
  - Gráfico de barras por `CAMPO_UTPL`
  - Promedio de similitud por `MODALIDAD_UTPL_LIMPIA`
  - Promedio por `NIVEL_UTPL`
  - Tarjetas y filtros interactivos

- **Objetivo**:
  Analizar tendencias por área académica y comprender variaciones de similitud entre modalidades y niveles.

---

### 🧩 Dashboard 3 – Exploración de similitud detallada y top resultados

![Screenshot 2025-06-07 222429](https://github.com/user-attachments/assets/aef31612-f9c1-4029-b34c-4d062d7dbba6)

- **Visualizaciones**:
  - Filtro por rango de `SCORE_DE_SIMILITUD`
  - Tabla con coincidencias exactas
  - KPI de mínimo, máximo y promedio de score
  - Gráfico de promedio de similitud por campo

- **Objetivo**:
  Mostrar el rendimiento por campo y destacar emparejamientos fuertes (≥ 90%).

---

## 🛠️ Herramientas y procesos utilizados

- ✅ **Power BI Desktop**
- ✅ Importación desde archivo Excel limpio
- ✅ Uso de segmentadores, formato condicional, tooltips y distribución visual
- ✅ Ajuste de etiquetas, títulos, fuentes y colores institucionales

---

## 🧠 Observaciones

- Se detectaron y corrigieron inconsistencias en valores como `"a distancia"` vs `"distancia"`.
- Se organizaron los dashboards por criterios temáticos para facilitar la comprensión del análisis.
- Se aplicaron filtros dinámicos que permiten explorar los emparejamientos desde múltiples dimensiones.

---

## 📌 Resultado

El archivo final `Reto 1 - Practicum Datos & IA.pbix` contiene 3 dashboards completos, listos para exposición o presentación. Las visualizaciones son interactivas, comprensibles y están alineadas con los objetivos del reto de homologación académica de la UTPL.
