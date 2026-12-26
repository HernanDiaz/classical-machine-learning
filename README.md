<!-- Encabezado en HTML: GitHub Pages no interpreta Markdown dentro de un <div>, y así se ve igual en los dos sitios. -->
<div align="center">
  <h1>Aprendizaje automático clásico</h1>
  <h3><em>Aprender de los datos con Python y scikit-learn</em></h3>
  <p>por <strong>Hernán Díaz Rodríguez, PhD</strong> · Profesor en la Universidad de Oviedo</p>
  <p>
    <a href="https://creativecommons.org/licenses/by-nc/4.0/deed.es"><img src="https://img.shields.io/badge/Licencia-CC%20BY--NC%204.0-lightgrey.svg" alt="Licencia: CC BY-NC 4.0"></a>
    <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/Colab-sin%20GPU-orange?logo=googlecolab" alt="Colab">
  </p>
</div>

Cuadernos y datos del libro **Aprendizaje automático clásico**. ¿Cuántas bicicletas hay que preparar mañana? ¿Qué visita a la web va a comprar? ¿Qué tipos de clientes hay? El libro enseña a contestar a preguntas así con datos, y a saber si la respuesta es buena o solo lo parece.

El hilo es Ciclos Norte, una tienda de bicicletas inventada que aprende con datos reales de otros. Cada método se construye primero a mano, para ver cómo funciona por dentro, y después se usa con scikit-learn. Todos se miden con datos que no han visto y se comparan con una solución sencilla.

> *Prefer English?* The English edition, **Classical Machine Learning**, is in the [`en/` folder](./en/).

---

## Capítulos

Cada capítulo tiene su cuaderno en Google Colab y su vídeo, con Robotín y el autor.

| Cap. | Título | Cuaderno | Vídeo |
|------|--------|----------|-------|
| 1 | Aprender de los datos | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/1_Aprender_de_los_datos.ipynb) | próximamente |
| 2 | Regresión lineal | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/2_Regresion_lineal.ipynb) | próximamente |
| 3 | Ni memorizar ni quedarse corto | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/3_Ni_memorizar_ni_quedarse_corto.ipynb) | próximamente |
| 4 | Regresión logística | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/4_Regresion_logistica.ipynb) | próximamente |
| 5 | ¿Es bueno este modelo? | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/5_Es_bueno_este_modelo.ipynb) | próximamente |
| 6 | Vecinos más cercanos | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/6_Vecinos_mas_cercanos.ipynb) | próximamente |
| 7 | Preparar los datos y afinar el modelo | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/7_Preparar_los_datos.ipynb) | próximamente |
| 8 | Naive Bayes | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/8_Naive_Bayes.ipynb) | próximamente |
| 9 | Máquinas de vectores de soporte | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/9_Vectores_de_soporte.ipynb) | próximamente |
| 10 | Árboles de decisión | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/10_Arboles_de_decision.ipynb) | próximamente |
| 11 | Bosques y boosting | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/11_Bosques_y_boosting.ipynb) | próximamente |
| 12 | Agrupar clientes y resumir variables | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/12_Agrupar_clientes_y_resumir_variables.ipynb) | próximamente |
| 13 | Proyecto: la previsión de bicicletas | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HernanDiaz/classical-machine-learning/blob/main/cuadernos/13_La_prevision_de_bicicletas.ipynb) | próximamente |

---

## Cómo usar los cuadernos

- Pulsa **Abrir en Colab** y ejecuta las celdas en orden. No hay que instalar nada ni activar la GPU.
- Los datos se leen de este repositorio, así que tampoco hay que descargar archivos.
- Hace falta saber un poco de Python: listas, funciones y bucles.

---

## Estructura del repositorio

```
classical-machine-learning/
├── cuadernos/     ← Un cuaderno por capítulo
├── datos/         ← Los datos que usan los cuadernos
├── cuaderno/N/    ← Los enlaces del libro a cada cuaderno en Colab
└── video/N/       ← Los enlaces del libro a cada vídeo
```

---

## De dónde salen los datos

| Archivo | Contenido | Origen |
|---------|-----------|--------|
| `alquileres_dia.csv`, `alquileres_hora.csv` | Alquileres de bicicletas en Washington, 2011 y 2012 | Fanaee-T, H. (2013). *Bike Sharing*. UCI Machine Learning Repository. [10.24432/C5W894](https://doi.org/10.24432/C5W894) |
| `visitas.csv` | Visitas a una tienda por internet | Sakar, C. O. y Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset*. UCI Machine Learning Repository. [10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q) |
| `compras.csv.gz` | Ventas de una tienda británica, 2010 y 2011 | Chen, D. (2015). *Online Retail*. UCI Machine Learning Repository. [10.24432/C5BW33](https://doi.org/10.24432/C5BW33) |
| `mensajes.csv` | 480 mensajes de clientes | Inventados para el libro |

Los tres primeros se publican con licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Los nombres de las columnas están traducidos, y las medidas del tiempo, pasadas a grados, tantos por ciento y kilómetros por hora.

---

## El autor

**Hernán Díaz Rodríguez** es profesor del Departamento de Ciencias de la Computación e Inteligencia Artificial de la **Universidad de Oviedo**, donde se doctoró en Informática. Trabajó cinco años como ingeniero de software en el **CERN**.

[LinkedIn](https://www.linkedin.com/in/hernandiazrodriguez) · [Página de autor en Amazon](https://www.amazon.es/Hernan-Diaz-Rodriguez/e/B0GD8JQ9JB)

---

## Licencia

Los cuadernos y los mensajes inventados se distribuyen bajo la licencia [Creative Commons Reconocimiento-NoComercial 4.0 Internacional (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.es): se pueden usar y adaptar para docencia y estudio citando al autor, pero no con fines comerciales. Los demás datos conservan la licencia de sus autores.

## Cómo citar

```bibtex
@book{diazrodriguez2027aprendizaje,
  author    = {Hern{\'a}n D{\'\i}az Rodr{\'\i}guez},
  title     = {Aprendizaje autom{\'a}tico cl{\'a}sico. Aprender de los datos con Python y scikit-learn},
  year      = {2027},
  publisher = {Publicaci{\'o}n independiente},
  url       = {https://github.com/HernanDiaz/classical-machine-learning}
}
```
