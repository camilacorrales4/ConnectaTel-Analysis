# 📱 Análisis de Comportamiento de Clientes — ConnectaTel

Análisis exploratorio de datos (EDA), limpieza, tratamiento de valores atípicos y segmentación de usuarios para **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, utilizando registros históricos hasta el año 2024[cite: 2].

---

## 🎯 Objetivo del Proyecto

Evaluar el comportamiento de consumo y el perfil demográfico de los clientes de **ConnectaTel** para[cite: 2]:
- Construir un perfil estadístico integral por usuario[cite: 2].
- Detectar inconsistencias en la calidad de los datos y analizar comportamientos atípicos (*outliers*)[cite: 2].
- Crear segmentos de clientes según su nivel de consumo y grupo etario[cite: 2].
- Identificar patrones de uso que permitan diseñar estrategias de retención y optimizar la oferta de planes comerciales[cite: 2].

---

## 📂 Datasets Utilizados

El proyecto trabaja con tres fuentes de datos en formato CSV[cite: 2]:

| Archivo | Registros | Columnas | Descripción |
| :--- | :---: | :---: | :--- |
| `plans.csv` | 2 | 8 | Catálogo de planes comerciales (`Basico` y `Premium`), tarifas mensuales, minutos, mensajes, GB incluidos y costos por excedente[cite: 2]. |
| `users_latam.csv` | 4,000 | 8 | Información demográfica y contractual de los clientes: ID, nombre, edad, ciudad, fecha de registro (`reg_date`), plan asignado y fecha de baja (`churn_date`)[cite: 2]. |
| `usage.csv` | 40,000 | 6 | Registro transaccional del uso real de servicios en 2024: tipo de interacción (`call` o `text`), fecha, duración de llamada (`duration`) y longitud de mensaje (`length`)[cite: 2]. |

---

## 🔍 Etapas del Análisis Realizadas

1. **Carga y Exploración Inicial (`Paso 1`)**[cite: 2]:
   - Importación de librerías (`pandas`, `seaborn`, `matplotlib`) y validación de dimensiones, tipos de datos y estructura de los tres DataFrames[cite: 2].
2. **Diagnóstico de Calidad de Datos (`Paso 2`)**[cite: 2]:
   - **Valores nulos:** Identificación de nulos en `city` (11.7%) y `churn_date` (88.3%, informativo para clientes activos), así como nulos estructurales en `usage`[cite: 2].
   - **Valores *sentinel* e inválidos:** Detección de `-999` en la edad (`age`), el carácter `?` en ciudad (`city` - 2.7%) y 40 registros con año de registro inconsistente (`2026`) fuera del periodo de estudio (hasta 2024)[cite: 2].
3. **Limpieza y Estandarización (`Paso 3`)**[cite: 2]:
   - Imputación de `-999` en `age` utilizando la mediana (48 años)[cite: 2].
   - Reemplazo del *sentinel* `?` por la categoría `"Desconocido"` en `city`[cite: 2].
   - Conversión de fechas (`to_datetime`) y marcado de registros futuros (`2026`) como `NaT` para preservar el resto de la información del usuario[cite: 2].
   - Verificación del patrón **MAR** (*Missing At Random*) en `duration` y `length` según el tipo de evento (`call` vs. `text`), conservando los `NaN` para evitar sesgos en promedios[cite: 2].
4. **Agregación y Perfilamiento de Usuarios (`Paso 4`)**[cite: 2]:
   - Agrupación de `usage` por `user_id` para calcular métricas clave: `cant_mensajes`, `cant_llamadas` y `total_minutos_llamada`[cite: 2].
   - Integración (*left merge*) con la tabla de usuarios para consolidar el DataFrame maestro `user_profile`[cite: 2].
5. **Análisis Visual y Detección de Outliers (`Paso 5`)**[cite: 2]:
   - Visualización de distribuciones mediante histogramas segmentados por plan (`Basico` vs. `Premium`)[cite: 2].
   - Detección de valores atípicos mediante *boxplots* y cálculo de límites superiores con el **método IQR** ($Q_3 + 1.5 \times IQR$)[cite: 2]. Se decidió conservar los *outliers* (entre 0.75% y 2.73% de los usuarios) al representar consumos reales dentro de rangos operativos válidos[cite: 2].
6. **Segmentación de Clientes (`Paso 6`)**[cite: 2]:
   - **Por nivel de uso (`grupo_uso`):** Clasificación en `Bajo uso` (< 5 llamadas y < 5 mensajes), `Uso medio` (< 10 llamadas y < 10 mensajes) y `Alto uso`[cite: 2].
   - **Por grupo etario (`grupo_edad`):** Clasificación en `Joven` (< 30 años), `Adulto` (30–59 años) y `Adulto Mayor` ($\ge$ 60 años)[cite: 2].

---

## 🚀 Cómo Ejecutar el Notebook

### Opción 1: Google Colab (Recomendado)
1. Haz clic en el botón **Open in Colab** o abre [Google Colab](https://colab.research.google.com/).
2. Selecciona **Archivo > Subir cuaderno** (o conecta tu repositorio de GitHub) y carga el archivo `.ipynb` del proyecto.
3. Sube los archivos CSV (`plans.csv`, `users_latam.csv`, `usage.csv`) al entorno de archivos de Colab (panel izquierdo > ícono de carpeta) o ajusta la ruta en la celda de carga:
   ```python
   plans = pd.read_csv('plans.csv')
   users = pd.read_csv('users_latam.csv')
   usage = pd.read_csv('usage.csv')
