# SocceR Facts: Análisis de las 5 Grandes Ligas Europeas

Este proyecto presenta un estudio exhaustivo sobre el fútbol europeo de élite, cubriendo las ligas de España (La-Liga), Alemania (Bundesliga), Italia (Serie-A), Inglaterra (Premier-League) y Francia (Ligue-1).

## 👥 Autores
* Samuel Mir
* Alejandro Navarro
* Jorge Durá
* Artem Mindlin

## 🎯 Objetivos del Estudio
* **Perfiles de Juego**: Identificar y agrupar equipos según sus estadísticas anuales para comprender diferencias en estilos de juego.
* **Análisis de Éxito**: Explorar qué variables (posesión, defensa, precisión de pases) se relacionan más con el rendimiento en la clasificación.
* **Modelos Predictivos**: Construir modelos capaces de estimar la posición final de un equipo en su liga.

## 📊 Metodología Aplicada
El análisis se basa en un dataset de 588 observaciones obtenido mediante *webscraping* de FBRef. Se han implementado los siguientes modelos:
* **PCA (Componentes Principales)**: Para reducir las 39 variables iniciales y validar el modelo mediante T2-Hotelling y SCR.
* **Clustering (K-medoides)**: Utilizando la distancia de Manhattan para segmentar equipos entre perfiles "ganadores" y "perdedores".
* **Regresión PLS**: Para predecir el ranking (Rk) basándose en métricas ofensivas y defensivas.
* **Análisis Discriminante (LDA)**: Para predecir si un equipo clasificará a competiciones europeas.

## 🛠️ Requisitos del Entorno
Para ejecutar el análisis (`MEMORIA_MDP.Rmd`), es necesario tener instaladas las siguientes librerías de R:

```r
library(mice)
library(FactoMineR)
library(factoextra)
library(ggplot2)
library(NbClust)
library(clValid)
library(cluster)
library(caret)
library(ROSE)
library(MASS)
library(MLmetrics)
library(ropls)
library(pROC)