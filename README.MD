# insurance-ml-tasks

## Descripción del Proyecto
La compañía de seguros Sure Tomorrow busca evaluar el uso de Machine Learning para resolver múltiples problemas relacionados con sus clientes, incluyendo segmentación, predicción y protección de datos.

Este proyecto aborda diferentes tareas que combinan análisis de datos, modelado predictivo y técnicas de privacidad.

---

## Objetivos

El proyecto se divide en cuatro tareas principales:

- Tarea 1: Encontrar clientes similares a un cliente dado (búsqueda de vecinos más cercanos)
- Tarea 2: Predecir si un cliente recibirá un beneficio de seguro (clasificación)
- Tarea 3: Predecir la cantidad de beneficios de seguro (regresión)
- Tarea 4: Proteger los datos personales mediante técnicas de ofuscación sin afectar el rendimiento del modelo

---

## Dataset

El conjunto de datos contiene información de clientes de seguros, incluyendo características personales y registros de beneficios.

Antes del modelado se realizó:
- Verificación de valores nulos
- Detección de valores atípicos
- Validación de consistencia de datos

---

## Metodología

### 1. Análisis Exploratorio de Datos
- Revisión de distribución de variables
- Identificación de posibles problemas en los datos
- Evaluación de relaciones entre variables

---

### 2. Tarea 1: Búsqueda de clientes similares
- Uso de métodos de distancia (por ejemplo, distancia euclidiana)
- Identificación de vecinos más cercanos (KNN)
- Aplicación en segmentación y marketing

---

### 3. Tarea 2: Clasificación
- Construcción de un modelo para predecir si un cliente recibirá un beneficio
- Comparación contra un modelo dummy

Conclusión:
- Un modelo entrenado debe superar al modelo dummy
- Un modelo mal entrenado o con datos inadecuados puede rendir igual o peor que un dummy

---

### 4. Tarea 3: Regresión
- Implementación de regresión lineal para predecir la cantidad de beneficios
- Evaluación mediante RMSE

---

### 5. Tarea 4: Ofuscación de datos
- Aplicación de transformación mediante una matriz invertible
- Protección de datos personales sin pérdida de información relevante

---

## Resultados

### Regresión lineal con datos originales vs ofuscados
- Los coeficientes del modelo cambian tras la transformación
- Las predicciones permanecen iguales
- Las métricas (RMSE, R²) no se ven afectadas

---

## Análisis

La transformación de los datos mediante una matriz invertible:

- Protege la información sensible
- No altera la estructura matemática del modelo
- Mantiene la calidad de las predicciones

Esto demuestra que es posible aplicar técnicas de privacidad sin comprometer el rendimiento del modelo.

---

## Conclusiones

- Es posible utilizar Machine Learning para resolver tareas de negocio en seguros
- Los modelos de clasificación pueden superar significativamente a enfoques dummy
- La regresión lineal es efectiva para predicción de beneficios
- La ofuscación de datos mediante transformaciones invertibles protege la información sin afectar el desempeño del modelo

---
