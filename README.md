# Examen Primer Bimestre - Recuperación de Información

**Estudiante:** Ayala Coloma
**Asignatura:** ICCD753 Recuperación de Información 2026-A

## Dataset

Descargar el dataset *Rotten Tomatoes Movies and Critic Reviews* de Kaggle y colocar los siguientes archivos en la raíz del proyecto:

- `rotten_tomatoes_movies.csv`
- `rotten_tomatoes_critic_reviews.csv`

Link: https://www.kaggle.com/datasets/stefanoleone992/rotten-tomatoes-movies-and-critic-reviews-dataset

## Instalación

```
pip install -r requirements.txt
```

## Ejecución

Abrir el notebook `AyalaColoma_ex1bim_ir26a.ipynb` en Jupyter o VS Code y ejecutar todas las celdas en orden.

## Archivos generados automáticamente

En la primera ejecución, el notebook genera:

- `embeddings_minilm.npy`: embeddings con all-MiniLM-L6-v2
- `embeddings_mpnet.npy`: embeddings con all-mpnet-base-v2
- `pca_visualization.png`: visualización PCA del espacio semántico

Estos archivos se reutilizan en ejecuciones posteriores para evitar recomputar embeddings.