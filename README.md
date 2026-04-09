#Predicción de Churn Bancario con Redes Neuronales (ANN)

Este proyecto implementa una Red Neuronal Artificial diseñada para predecir si un cliente abandonará una institución financiera basándose en su perfil.

## Características Técnicas
* **Arquitectura:** Red Neuronal Densa con capas ocultas y funciones de activación ReLU.
* **Capa de Salida:** Activación Sigmoide para clasificación binaria.
* **Regularización:** Uso de capas de Dropout (rate=0.1) para prevenir el overfitting y mejorar la generalización.

**Ejemplo de entrada evaluada:**
* Score de Crédito: 600
* País: Francia
* Género: Masculino
* Edad: 40 años
* Balance: $60,000
* Salario Estimado: $50,000

## Evaluación del Modelo
La eficacia del modelo se valida mediante una Matriz de Confusión, permitiendo analizar el balance entre Verdaderos Positivos y Falsos Negativos, crucial en estrategias de retención de clientes.
