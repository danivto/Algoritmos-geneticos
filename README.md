Algoritmos Genéticos en Machine Learning
Este repositorio contiene la implementación de tres aplicaciones fundamentales de los Algoritmos Genéticos (AG) en el ámbito del aprendizaje automático.
Descripción del Proyecto
Los algoritmos genéticos son técnicas de optimización inspiradas en la evolución natural que utilizan operadores como selección, cruzamiento y mutación para encontrar soluciones óptimas. Este proyecto demuestra su aplicación en tres problemas clave del machine learning:

Selección de Características (Feature Selection)
Optimización de Hiperparámetros
Neuroevolución (Arquitecturas de Redes Neuronales)

Requisitos del Sistema
Dependencias Principales

Python 3.7 o superior
NumPy
Scikit-learn
Random (incluido en Python estándar)

Instalación
bashpip install numpy scikit-learn
O usando el archivo de requisitos:
bashpip install -r requirements.txt
Implementaciones
1. Selección de Características (feature_selection.py)
Objetivo: Encontrar automáticamente las mejores características del dataset Breast Cancer para maximizar la precisión del modelo.
Funcionamiento:

Cada cromosoma es un vector binario que representa qué características incluir
La función fitness evalúa un modelo de Regresión Logística con validación cruzada
Parámetros: 30 individuos, 15 generaciones, mutación 0.1

Uso:
pythonpython feature_selection.py
Salida esperada:
Generación 1, mejor accuracy: 0.9234, features: ['mean radius', 'mean texture', ...]
Generación 2, mejor accuracy: 0.9456, features: ['mean radius', 'mean perimeter', ...]
...
Mejores features seleccionadas: ['mean radius', 'mean texture', 'mean perimeter', ...]
2. Optimización de Hiperparámetros (hyperparameter_optimization.py)
Objetivo: Encontrar la mejor combinación de modelo y hiperparámetros entre Regresión Logística, Árbol de Decisión y SVM.
Funcionamiento:

Cada individuo representa una tupla (tipo_modelo, parámetro)
Evalúa tres tipos de modelos con diferentes configuraciones
Utiliza las características seleccionadas del paso anterior

Uso:
pythonpython hyperparameter_optimization.py
Salida esperada:
Generación 1, Mejor modelo: ('logistic', 5), Accuracy: 0.9234
Generación 2, Mejor modelo: ('svm', 3), Accuracy: 0.9456
...
3. Neuroevolución (neuroevolution.py)
Objetivo: Determinar la arquitectura óptima de una red neuronal multicapa.
Funcionamiento:

Cada cromosoma define (número_capas, neuronas_por_capa)
Evalúa arquitecturas MLPClassifier con diferentes configuraciones
Rango: 1-3 capas, 5-50 neuronas por capa

Uso:
pythonpython neuroevolution.py
Salida esperada:
Generación 1, Capas: 2, Neuronas: 25, Accuracy: 0.9234
Generación 2, Capas: 3, Neuronas: 30, Accuracy: 0.9456
...
Ejemplo Completo
Para ejecutar los tres algoritmos en secuencia:
pythonpython complete_example.py
Este script ejecuta:

Selección de características
Optimización de hiperparámetros usando las mejores características
Neuroevolución usando las mejores características

Parámetros del Algoritmo Genético
Todos los algoritmos utilizan los siguientes parámetros por defecto:
pythonpopulation_size = 30        # Tamaño de población
n_generations = 15          # Número de generaciones
mutation_rate = 0.1         # Tasa de mutación (10%)
cv_folds = 3               # Pliegues para validación cruzada
Modificar Parámetros
Puedes ajustar los parámetros editando las variables al inicio de cada archivo:
python# Ejemplo de modificación
population_size = 50        # Mayor población
n_generations = 25          # Más generaciones
mutation_rate = 0.05        # Menor mutación
Operadores Genéticos
Inicialización

Feature Selection: Vector binario aleatorio
Hyperparameter Opt: Tupla (modelo, parámetro) aleatoria
Neuroevolución: Tupla (capas, neuronas) aleatoria

Selección
Torneo binario: selecciona el mejor entre dos individuos aleatorios
Cruzamiento

Feature Selection: Cruzamiento de un punto
Otros: Selección aleatoria de genes de cada padre

Mutación

Feature Selection: Flip de bits con probabilidad mutation_rate
Otros: Reemplazo completo con probabilidad mutation_rate

Dataset Utilizado
Breast Cancer Wisconsin Dataset:

569 muestras
30 características numéricas
2 clases (maligno/benigno)
División: 70% entrenamiento, 30% prueba
Incluido en scikit-learn

Resultados Esperados
Los algoritmos genéticos típicamente logran:

Feature Selection: Reducción de 30 a 8-15 características relevantes
Hyperparameter Opt: Mejora de 2-5% en accuracy respecto a parámetros por defecto
Neuroevolución: Arquitecturas balanceadas que evitan overfitting

Interpretación de Resultados
Convergencia
Observe si la fitness mejora a lo largo de las generaciones. Si se estanca, considere:

Aumentar el tamaño de población
Incrementar la tasa de mutación
Más generaciones

Validación
Los resultados utilizan validación cruzada de 3 pliegues para mayor robustez estadística.
Limitaciones

Los AG no garantizan encontrar el óptimo global
Requieren múltiples ejecuciones para resultados consistentes
El tiempo de ejecución puede ser considerable con poblaciones grandes

Extensiones Posibles

Algoritmos híbridos: Combinar AG con búsqueda local
Múltiples objetivos: Optimizar accuracy y número de características simultáneamente
Otros operadores: Implementar crossover uniforme, selección por ruleta
Diferentes datasets: Aplicar a otros problemas de clasificación
Evolución de hiperparámetros de AG: Optimizar los propios parámetros del algoritmo

Contribuciones
Este proyecto fue desarrollado como demostración educativa de algoritmos genéticos en machine learning. Las contribuciones y mejoras son bienvenidas.
Licencia
Este proyecto es de uso académico y educativo.
Contacto
996001030
danivtod@gmail.com