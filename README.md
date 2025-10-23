# Taller: Explorando la Complejidad con K-Nearest Neighbors (KNN) - Dataset Wine

Este taller explora el comportamiento del algoritmo K-Nearest Neighbors (KNN) utilizando el conjunto de datos Wine de scikit-learn, con un enfoque especial en el análisis de complejidad del modelo.

## 📋 Objetivos del Taller

- Analizar el efecto de la complejidad del modelo KNN variando el número de vecinos (k)
- Implementar partición estratificada para mantener la distribución de clases
- Visualizar superficies de decisión en espacios bidimensionales
- Evaluar métricas de clasificación en conjuntos de prueba

## 🗂️ Estructura del Proyecto

```
knn/
├── wine_knn.ipynb          # Notebook principal con el análisis
├── requirements.txt        # Dependencias del proyecto
└── README.md              # Este archivo
```

## 🚀 Configuración del Entorno

### Instalación de Dependencias

```bash
pip install -r requirements.txt
```

### Dependencias Principales

- **scikit-learn**: Algoritmos de machine learning y datasets
- **pandas**: Manipulación y análisis de datos
- **matplotlib**: Visualización de datos y gráficos
- **numpy**: Computación científica y arrays

## 📊 Metodología Implementada

### 1. Carga y Exploración del Dataset Wine

- **Dataset**: Wine dataset de scikit-learn (178 muestras, 13 características, 3 clases)
- **Características**: Análisis químico de vinos (alcohol, ácido málico, cenizas, etc.)
- **Clases**: 3 tipos de vino diferentes

### 2. Partición Estratificada de Datos

- **División**: 70% entrenamiento, 30% prueba
- **Estratificación**: Mantiene la proporción de clases en ambas particiones
- **Verificación**: Gráficos de barras confirman distribución equilibrada

### 3. Análisis de Complejidad del Modelo

#### Evaluación con Todas las Características
- **Rango de k**: 1 a 20 vecinos
- **Métricas**: Error de entrenamiento vs. error de generalización
- **Visualización**: Curvas de complejidad mostrando:
  - Sobreajuste con k pequeño (k=1)
  - Punto óptimo de balance sesgo-varianza
  - Subajuste con k grande (k=20)

#### Análisis Bidimensional (Proline vs. Flavonoids)
- **Características seleccionadas**: Proline y Flavonoids
- **Superficie de decisión**: Visualización de regiones de clasificación
- **Optimización**: Determinación del k óptimo para el subconjunto

### 4. Evaluación de Rendimiento

#### Métricas Calculadas
- **Accuracy**: Precisión general del modelo
- **Error de clasificación**: 1 - Accuracy
- **Precisión macro**: Media de precisión por clase
- **Recall macro**: Media de sensibilidad por clase
- **F1-score macro**: Media armónica de precisión y recall

## 📈 Resultados Principales

### Comportamiento de la Complejidad
- **K bajo (k=1)**: Alta varianza, sobreajuste, error de entrenamiento bajo pero generalización pobre
- **K óptimo**: Balance entre sesgo y varianza, mejor generalización
- **K alto (k=20)**: Alto sesgo, subajuste, ambos errores elevados

### Visualización de Superficies de Decisión
- Separación clara de clases en el espacio Proline-Flavonoids
- Regiones de decisión suaves y bien definidas
- Fronteras de decisión adaptadas a la distribución de datos
