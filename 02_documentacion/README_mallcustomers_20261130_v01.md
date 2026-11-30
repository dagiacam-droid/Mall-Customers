# README Dataset Mall Customers (Caso 1)

## 1. Descripción general
- **Tipo de datos:** registros de clientes de un centro comercial (encuestas voluntarias y tarjetas de membresía): variables demográficas, ingreso e índice de gasto.
- **Unidad de análisis:** un cliente por fila.
- **Volumen:** 200 filas x 13 columnas en el dataset limpio y 18 columnas en el preparado para modelo (de 200 filas x 7 columnas originales).

## 2. Información de preparación
- **Fecha de procesamiento:** 20261130
- **Versión:** v01
- **Responsable:** Denisse Giacaman Nahabedian
- **Fuente original:** Mall Customers.xlsx (SHA-256: ad3af9555a4499bac64031eb8980d4f389c4a94dcddbc6976f5915d6879c36a3)
- **Herramientas:** Python, pandas, numpy, scipy, scikit-learn, matplotlib, seaborn

## 3. Metodología aplicada (CRISP-DM: Data Understanding y Data Preparation)
1. Diagnóstico de calidad: nulos, duplicados, formato, validez del dominio y outliers (IQR).
2. Limpieza: normalización de nombres de columnas y de texto, categoría 'No informado' para los faltantes semánticos (39 clientes), conservación y marcado de outliers.
3. Seudonimización de CustomerID (la tabla de correspondencia queda en outputs/restringido/).
4. Transformación: estandarización de ingreso y gasto (StandardScaler), grupo etario, codificación binaria y one-hot de variables categóricas.
5. Validación: pruebas estructurales, de contenido y de calidad sobre el archivo guardado.

El detalle paso a paso está en el log de preprocesamiento y en el notebook.

## 4. Diccionario de variables (resumen)
Ver `diccionario_datos_mallcustomers_20261130_v01.csv` para el detalle de cada columna (tipo, origen, descripción, rango, faltantes y notas).

## 5. Limitaciones conocidas
- Muestra pequeña (200 clientes) obtenida de encuestas voluntarias: posible sesgo de selección y generalización limitada.
- Spending Score es un índice asignado por el centro comercial, no un gasto observado en dinero.
- 26 clientes sin educación informada y 15 sin estado civil informado (39 con al menos un faltante): se conservan como 'No informado' y no se imputan. Los clientes sin educación informada tienen un ingreso promedio menor, por lo que el faltante podría no ser aleatorio.
- 2 clientes con ingreso de 137 k$ superan el límite IQR; se conservan y se marcan en outlier_ingreso.
- La estandarización se calculó sobre todo el conjunto (análisis no supervisado, sin partición entrenamiento/prueba).
- El dataset no contiene campañas, tiendas ni transacciones: no permite medir ROI ni respuesta a campañas.

## 6. Formatos y estructuras
- **Formato final:** CSV, codificación UTF-8, separador coma.
- Convención de nombres: [tipo_dato]_[fuente]_[fecha]_[version]_[estado].[extensión].
- Las columnas booleanas (outlier_ingreso, educ_informada, estado_civil_informado) usan True/False; las columnas codificadas (genero_masculino, civil_*, educ_*) usan 0/1.

## 7. Calidad de datos
Se aplicaron 3 categorías de pruebas (estructurales, de contenido y de calidad) sobre el archivo guardado. Resultado: 20 de 20 pruebas superadas (100%). Validación de calidad: APROBADA.

## 8. Protección de datos
outputs/restringido/ contiene la tabla de correspondencia de identificadores y NO se versiona ni se comparte.

## 9. Contacto
Denisse Giacaman Nahabedian
