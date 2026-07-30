

# QuadrupletNetwork
Implementación simple de una Red Cuadrupla para incrustaciones de imágenes. 

La red cuadrupla se basa de manera general en el artículo ["Beyond triplet loss: a deep quadruplet network for person re-identification" de Weihua Chen et al.](https://arxiv.org/abs/1704.01719) [1]. 
La principal diferencia es que se adapta al conjunto de datos CIFAR100, y la red métrica con capa softmax (del artículo) está presente de forma temporal en forma de búsqueda de vecinos más cercanos con distancia euclidiana.
Online hard mining se ha reimplementado en Pytorch basándose en el artículo: [Beyond triplet loss : One shot learning experiments with quadruplet loss](https://medium.com/@crimy/beyond-triplet-loss-one-shot-learning-experiments-with-quadruplet-loss-16671ed51290) [2] - donde la estrategia de extracción original se realizó en Keras.

###### Evaluación:
La métrica que se utiliza en la evaluación es Accuracy@K, es decir, la proporción de veces que una imagen de la misma clase se encuentra en los K primeros vecinos de una imagen dada. 

Para emular un escenario realista con imágenes de prueba de clases previamente no vistas, el conjunto de datos CIFAR100 se adapta limitando el conjunto de entrenamiento a 50 clases, mientras que se utilizan las 50 clases restantes para la evaluación.

###### Dependencias:

`pip install -r requirement.txt`

###### Referencias:
[1] Chen, W., Chen, X., Zhang, J., & Huang, K. (2017). Beyond Triplet Loss: A Deep Quadruplet Network for Person Re-identification. 2017 IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 1320-1329.

[2] <https://medium.com/@crimy/beyond-triplet-loss-one-shot-learning-experiments-with-quadruplet-loss-16671ed51290>
