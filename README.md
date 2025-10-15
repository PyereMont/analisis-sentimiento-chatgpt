# 🤖 Análisis de Sentimiento en Reviews de ChatGPT

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Accuracy](https://img.shields.io/badge/Accuracy-90.28%25-success)
![License](https://img.shields.io/badge/License-MIT-green)

Análisis completo de **837,424 reviews reales** de usuarios de ChatGPT utilizando técnicas de **Natural Language Processing (NLP)** y **Machine Learning** para clasificar automáticamente las opiniones en tres categorías: Positivo, Neutral y Negativo.

---

## 📊 Resultados Principales

- **90.28% de precisión** en clasificación automática
- **87.5%** de reviews son positivas
- Modelo de Regresión Logística + TF-IDF
- Dataset de **837K reviews** procesadas

---

## 🎯 Objetivos del Proyecto

1. Analizar la percepción pública sobre ChatGPT
2. Identificar patrones en opiniones positivas vs negativas
3. Crear un modelo predictivo de sentimientos
4. Visualizar hallazgos clave mediante gráficos

---

## 🛠️ Tecnologías Utilizadas

- **Python 3.11**
- **Pandas & NumPy** - Manipulación de datos
- **NLTK** - Procesamiento de lenguaje natural
- **Scikit-learn** - Machine Learning
- **Matplotlib & Seaborn** - Visualización de datos
- **WordCloud** - Nubes de palabras

---

## 📁 Estructura del Proyecto
```
03 Analisis de sentimientos/
│
├── notebook_analisis_sentimientos.ipynb    # Notebook principal
├── data/
│   └── chatgpt_reviews.csv                 # Dataset (no incluido)
├── models/
│   ├── modelo_sentimiento.pkl              # Modelo entrenado
│   └── vectorizador_tfidf.pkl              # Vectorizador TF-IDF
├── visualizaciones/                         # Gráficos generados
├── README.md                                # Este archivo
└── requirements.txt                         # Dependencias
```

---

## 🚀 Cómo Usar Este Proyecto

### 1. Clonar el repositorio
```bash
git clone https://github.com/tu-usuario/analisis-sentimiento-chatgpt.git
cd analisis-sentimiento-chatgpt
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Descargar el dataset

Descarga el dataset desde [Kaggle - ChatGPT Reviews](https://www.kaggle.com/datasets/charunisa/chatgpt-sentiment-analysis) y colócalo en la carpeta `data/`.

### 4. Ejecutar el notebook

Abre `notebook_analisis_sentimientos.ipynb` en Jupyter Notebook o VS Code y ejecuta todas las celdas.

---

## 📈 Proceso del Proyecto

### 1. **Exploración de Datos**
- Carga de 837K reviews
- Análisis de distribución de puntuaciones
- Identificación de valores nulos

### 2. **Preprocesamiento**
- Limpieza de texto (URLs, puntuación, números)
- Tokenización
- Eliminación de stopwords
- Normalización

### 3. **Análisis Exploratorio**
- Visualización de distribución de sentimientos
- Análisis de palabras más frecuentes
- Generación de nubes de palabras

### 4. **Machine Learning**
- Vectorización TF-IDF (5,000 features)
- División train/test (80/20)
- Entrenamiento de Regresión Logística
- Evaluación del modelo

### 5. **Resultados**
- 90.28% de accuracy
- Matriz de confusión
- Predicciones en tiempo real

---

## 🔍 Hallazgos Clave

### Distribución de Sentimientos

| Sentimiento | Porcentaje | Cantidad |
|-------------|------------|----------|
| Positivo    | 87.5%      | 713,722  |
| Negativo    | 8.3%       | 68,073   |
| Neutral     | 4.2%       | 33,868   |

### Palabras Más Frecuentes

**Positivas:** good, app, nice, best, helpful, great, love, amazing

**Negativas:** answer, work, login, bad, limited, account, slow

**Insight Clave:** Las quejas se centran en problemas técnicos (login, acceso), no en rechazo a la IA.

---

## 📊 Visualizaciones

El proyecto incluye:

- 📈 Gráficos de barras de distribución
- ☁️ Nubes de palabras por sentimiento
- 🔢 Matriz de confusión del modelo
- 📉 Análisis de palabras frecuentes

---

## 🤖 Usar el Modelo Entrenado
```python
import pickle

# Cargar modelo y vectorizador
with open('models/modelo_sentimiento.pkl', 'rb') as f:
    modelo = pickle.load(f)

with open('models/vectorizador_tfidf.pkl', 'rb') as f:
    vectorizer = pickle.load(f)

# Hacer predicción
texto = "This app is amazing! Very helpful"
texto_vectorizado = vectorizer.transform([texto])
prediccion = modelo.predict(texto_vectorizado)

print(f"Sentimiento: {prediccion[0]}")
```

---

## 📊 Métricas del Modelo

| Métrica | Positivo | Neutral | Negativo |
|---------|----------|---------|----------|
| Precision | 0.91   | 0.34    | 0.71     |
| Recall    | 0.99   | 0.01    | 0.44     |
| F1-Score  | 0.95   | 0.03    | 0.55     |

**Accuracy General:** 90.28%

---

## ⚠️ Limitaciones

- Desbalance de clases (87% positivos)
- Detección de neutrales muy baja (1% recall)
- Optimizado para inglés principalmente
- Dataset hasta octubre 2025

---

## 🔮 Trabajo Futuro

- [ ] Implementar técnicas de balanceo de clases (SMOTE)
- [ ] Probar modelos avanzados (BERT, RoBERTa)
- [ ] Análisis temporal de cambios de sentimiento
- [ ] Soporte multilenguaje mejorado
- [ ] API REST para predicciones en tiempo real
- [ ] Dashboard interactivo con Streamlit

---

## 📝 Requisitos
```
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
scikit-learn>=1.3.0
nltk>=3.8.0
wordcloud>=1.9.0
jupyter>=1.0.0
```

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

---

## 👤 Autor

**Patrick Yeremy Montecinos Alarcon**

- 💼 LinkedIn: [Tu LinkedIn](tu-link)
- 🐙 GitHub: [Tu GitHub](tu-link)
- 📧 Email: tu-email@ejemplo.com
- 🌐 Portfolio: [Tu Portfolio](tu-link)

---

## 🙏 Agradecimientos

- Dataset proporcionado por [Kaggle](https://www.kaggle.com/)
- Comunidad de Data Science por herramientas open-source
- Usuarios de ChatGPT cuyas reviews hicieron posible este análisis

---

## ⭐ Si te gustó este proyecto

- Dale una ⭐ al repositorio
- Compártelo con otros
- Sígueme para más proyectos de Data Science

---

## 📚 Recursos Adicionales

- [Notebook en Kaggle](tu-link-kaggle)
- [Artículo en LinkedIn](tu-link-linkedin)
- [Presentación del Proyecto](tu-link-presentacion)

---

**Desarrollado con ❤️ para análisis de datos**

*Última actualización: Octubre 2025*
