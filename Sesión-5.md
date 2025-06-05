**Fecha:** 3 junio 2025  
**Duración:** 2 h  
**Reto:** Homologación de Carreras (UTPL)  
**Entorno:** Power BI Desktop  
**Origen de datos:** emparejamientos_utpl.xlsx (generado en la Sesión 3)

---

## 🎯 Objetivo

Diseñar visualizaciones en Power BI que permitan analizar los emparejamientos de carreras entre la UTPL y otras universidades del país, basados en similitud textual. Facilitar el descubrimiento de patrones mediante filtros interactivos, gráficos por campo académico, y KPIs clave.

---

## 📂 Fuente de datos utilizada

- Archivo Excel: `emparejamientos_utpl.xlsx`
- Columnas incluidas:  
  `ID_CARRERA_ORIGEN`, `UNIVERSIDAD_ORIGEN`, `CARRERA_ORIGEN`,  
  `CAMPO_ORIGEN`, `NIVEL_ORIGEN`, `MODALIDAD_ORIGEN`, `PROVINCIA_ORIGEN`,  
  `ID_CARRERA_UTPL`, `CARRERA_SIMILAR_UTPL`, `CAMPO_UTPL`, `NIVEL_UTPL`,  
  `MODALIDAD_UTPL`, `PROVINCIA_UTPL`, `SCORE_DE_SIMILITUD`

---

## 🔄 Flujo de trabajo en Power BI

| Paso | Acción realizada | Detalles |
|------|------------------|----------|
| 1 | Carga del archivo | Se cargó el archivo `.xlsx` desde Excel → Power BI |
| 2 | Verificación de tipos de datos | Se ajustó `SCORE_DE_SIMILITUD` a tipo decimal y se configuró con 2 decimales |
| 3 | Creación de visualizaciones clave | Tabla, tarjetas, barras, matriz y gráfico de dispersión (ver detalle abajo) |
| 4 | Inclusión de filtros interactivos | Filtros por modalidad, campo, provincia, nivel y universidad de origen |
| 5 | Agrupación para análisis avanzado | Se creó una tabla resumen (`ResumenCampo`) usando `SUMMARIZE` para representar campos por cantidad de emparejamientos y promedio de similitud |

---

## 📊 Visualizaciones clave desarrolladas

### 1. 📋 Tabla de coincidencias

![image](https://github.com/user-attachments/assets/f07b38d1-1404-4865-b8f7-484efb906e81)

- Muestra `CARRERA_SIMILAR_UTPL`, `CARRERA_ORIGEN`, `UNIVERSIDAD_ORIGEN`, y `SCORE_DE_SIMILITUD`
- Ordenada por similitud descendente

### 2. 🔢 Tarjetas de resumen

![image](https://github.com/user-attachments/assets/db9e6d71-085c-49ce-a61d-ed6b2e6c0e63)

- Total de emparejamientos → `COUNTROWS()`
- Promedio de similitud → `AVERAGE()`
- Máximo y mínimo de similitud

### 3. 📊 Barras por `CAMPO_UTPL`

![image](https://github.com/user-attachments/assets/d41a38d0-0a79-4553-9d4f-c66c5ea15f6e)

- Eje X: campo académico
- Valores: promedio de similitud

### 4. 🧭 Matriz por provincia

![image](https://github.com/user-attachments/assets/4607da96-23d8-4a7a-a062-72e186efbe60)

- Filas: `PROVINCIA_UTPL`
- Columnas: `PROVINCIA_ORIGEN`
- Valores: promedio de similitud

### 5. 🔵 Gráfico de dispersión

![image](https://github.com/user-attachments/assets/a10ac82b-59da-47c6-b14f-4a08b2578726)

- Fuente: tabla `ResumenCampo` creada con `SUMMARIZE`
- Eje X: `PromedioSimilitud`
- Eje Y: `CantidadEmparejamientos`
- Leyenda: `CAMPO_UTPL`

---

## 🧠 Observaciones

1. Se confirmó que las carreras con mayor similitud se concentran en ciertas áreas (ej. ingeniería, salud).
2. La matriz por provincias permitió identificar emparejamientos locales y entre regiones.
3. El gráfico de dispersión facilitó visualizar qué campos tienen mayor cantidad y calidad de emparejamientos.
4. Se cuidó el formato visual, estableciendo límites decimales, títulos claros y filtros efectivos.

---

## 📌 Próximos pasos — Sesión 5

- Diseñar página ejecutiva (dashboard resumen).
- Agregar análisis textual o insights guiados.
- Exportar archivo `.pbix` y preparar material de entrega.
- (Opcional) Subir reporte a Power BI Service.