MNIST — Autoencoder Variacional (VAE)

1. Conjunto de datos y objetivo

Conjunto de datos: MNIST
Imágenes de entrenamiento: 60.000
Imágenes de prueba: 10.000
Dimensiones de entrada: 28 × 28 (784 píxeles)
Salida: Imágenes generadas de dígitos del 0 al 9.

La red fue entrenada con el conjunto de datos MNIST para aprender una representación latente de los dígitos manuscritos y generar nuevas imágenes de 28 × 28 píxeles.

2. Arquitectura de la red

Tipo de modelo: Autoencoder Variacional (VAE)
Cantidad de capas VAE: 1
Dimensión del espacio latente: 32

Codificador (Encoder)

Capa| Entrada| Salida| Activación
Densa 1| 784| 128| ReLU
Densa 2| 128| 64| ReLU
Densa 3| 64| 32| Lineal

Decodificador (Decoder)

Capa| Entrada| Salida| Activación
Densa 1| 32| 64| ReLU
Densa 2| 64| 128| ReLU
Densa 3| 128| 784| Sigmoide

Optimizador: Adam
Regularización: Ninguna
Normalización por lotes: Desactivada
Abandono (Dropout): 0%

3. Configuración del entrenamiento

Parámetro| Valor
Épocas (etapa 1)| 20
Épocas (etapa 2)| 20
Épocas (etapa 3)| 50
Total de épocas| 90
Tamaño del lote| 70.000
Minilote (etapa 1)| 64
Minilote (etapa 2)| 128
Minilote (etapa 3)| 128
Tasa de aprendizaje| 0.001
Mezcla de datos (Shuffle)| Activada
Aumento de datos| 0

4. Resultados del entrenamiento

El modelo fue entrenado en tres etapas consecutivas.

Métrica| Etapa 1| Etapa 2| Etapa 3
Épocas| 20| 20| 50
Minilote| 64| 128| 128
Error inicial| 0.243033| 0.0321058| 0.0312787
Error final| 0.0321284| 0.0312861| 0.0303273
Tiempo| 100.346 s| 66.416 s| 167.135 s

Rendimiento final

- Error inicial: 0.243033
- Error final: 0.0303273
- Tiempo total de entrenamiento: 333.897 segundos
- Cantidad total de épocas: 90
- Precisión de entrenamiento: No aplicable (modelo generativo).

5. Rendimiento de ejecución

Operación| Etapa 1| Etapa 2| Etapa 3
Propagación hacia adelante| 17.3941 s| 14.8258 s| 37.814 s
Retropropagación| 79.0506 s| 48.2114 s| 122.17 s

6. Capacidades del modelo

Una vez entrenado, el VAE es capaz de generar imágenes de dígitos manuscritos utilizando la representación latente aprendida durante el entrenamiento.

Características de generación:

- Generación de dígitos del 0 al 9.
- Imágenes en escala de grises.
- Resolución de 28 × 28 píxeles.
- Generación de múltiples muestras.
- Visualización de resultados en cuadrículas con formato MNIST.

7. Resultado final

Error final de entrenamiento: 0.0303273

El modelo consiguió aprender una representación latente de los dígitos manuscritos y utilizarla para generar nuevas imágenes similares a las del conjunto de datos MNIST.

Puede tener confusiones y a veces crear números ambiguos como un 3 que parece un 9. Pero eso es simplemente porque fue entrenada con todos los números. Sería más efectivo 10 VAEs más pequeñas en arquitectura que aprendan un solo número y elegir una aleatoria.
