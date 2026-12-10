<p align="center">
  <img src="docs/img/logo.svg" alt="FairPlay AI · Clone Radar" width="420">
</p>

# FairPlay AI · SIC IA Clone Radar

**Sistema que prioriza qué pares de juegos de Steam vale la pena que revise una persona por posible réplica, combinando su descripción, sus imágenes y sus metadatos.**

Proyecto capstone del **Samsung Innovation Campus 2026 · Inteligencia Artificial**.
Equipo: **Ignacio Hidalgo, Sergio Rebolledo, Catalina Caris y Avelyn García**.

[![tests](https://github.com/lina-cc/sic-ia-clone-radar/actions/workflows/tests.yml/badge.svg)](https://github.com/lina-cc/sic-ia-clone-radar/actions/workflows/tests.yml)
[![Abrir notebook principal en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lina-cc/sic-ia-clone-radar/blob/main/FairPlay_AI_Clasificador_Pares.ipynb)

> ⚠️ **La similitud no es plagio.** Compartir mecánicas, convenciones de género o vocabulario es parte natural de la industria. FairPlay AI **no acusa ni decide**: ordena candidatos y entrega evidencia técnica, reproducible y explicable para que una persona especialista los revise.

<p align="center">
  <img src="docs/img/app_modelo.png" alt="App de FairPlay AI: candidatos para Stardew Valley ordenados por probabilidad de revisión, con el valor de cada señal" width="900">
  <br><sub>La app buscando candidatos para <i>Stardew Valley</i> con el modelo entrenado. Cada barra es una señal entre 0 (nada parecido) y 1 (idéntico). Las imágenes de los juegos se ocultan en las capturas porque son arte de Steam.</sub>
</p>

### ⏱️ En 30 segundos

| | |
|---|---|
| **Qué entra** | El nombre de un juego de Steam. |
| **Qué hace** | Busca los juegos más parecidos entre ~138 mil y mide cada par con 8 señales: texto, imágenes, título, tags, fechas y estudio. |
| **Qué sale** | Una lista ordenada por **probabilidad de que el par merezca revisión**, con la explicación de cada número. |
| **Quién decide** | Siempre una persona. Sus decisiones se guardan y vuelven a entrenar el modelo. |

---

## 📑 Contenido

1. [El problema](#-el-problema)
2. [Qué hace FairPlay AI](#-qué-hace-fairplay-ai)
3. [Cómo funciona](#️-cómo-funciona)
4. [Un ejemplo paso a paso](#-un-ejemplo-paso-a-paso)
5. [Arquitectura](#️-arquitectura)
6. [Resultados](#-resultados)
7. [Pruébalo](#-pruébalo)
8. [Estructura del repositorio](#-estructura-del-repositorio)
9. [Datos y ética](#-datos-y-ética)
10. [Limitaciones](#-limitaciones)
11. [Estado del proyecto y próximos pasos](#️-estado-del-proyecto-y-próximos-pasos)
12. [Antecedente: primer experimento con datos simulados](#-antecedente-primer-experimento-con-datos-simulados)
13. [Preguntas frecuentes](#-preguntas-frecuentes)
14. [Glosario](#-glosario)
15. [Documentación](#-documentación)
16. [Herramientas complementarias](#-herramientas-complementarias)

---

## 🎯 El problema

En Steam se publican miles de juegos al año. Cuando un juego independiente tiene éxito, aparecen réplicas que copian su descripción, su arte o su nombre. Casos conocidos como *Escape the Walls*, *Meccha Chameleon* o *Needle In A Haystack* muestran que el desarrollador afectado suele enterarse tarde y sin pruebas ordenadas.

Revisar el catálogo a mano es imposible (~138 mil juegos), y una búsqueda por palabras se equivoca en las dos direcciones:

* **Falsas alarmas:** dos juegos de granjas usan el mismo vocabulario sin que uno copie al otro.
* **Clones que se escapan:** una réplica puede reescribir la descripción y reutilizar las capturas.

**Pregunta que responde el sistema:** dado un par de juegos, *¿merece una revisión humana?*

---

## 💡 Qué hace FairPlay AI

<p align="center">
  <img src="docs/img/flujo.svg" alt="Flujo: catálogo de Steam, vecinos cercanos, 8 señales por par, regresión logística, app con candidatos ordenados y revisión humana que alimenta el modelo" width="900">
</p>

1. **Datos:** toma el catálogo público de Steam (137.976 juegos tras la limpieza) con descripción, imágenes, tags, desarrollador y fecha.
2. **Candidatos:** para cada juego busca sus vecinos más cercanos por palabras (TF-IDF) y por significado (embeddings). En la app se suman los juegos con una imagen casi idéntica, aunque el texto sea otro. Así no compara todos contra todos.
3. **Señales:** para cada par calcula 8 medidas de parecido: texto, imágenes, título, tags, fechas y estudio.
4. **Modelo:** una regresión logística combina las señales en una **probabilidad de que el par merezca revisión**.
5. **App:** muestra los candidatos ordenados, el valor de cada señal, las imágenes lado a lado y **por qué** el modelo dio esa probabilidad.
6. **Ciclo humano:** el equipo etiqueta pares en la app (con una **cola** que los muestra uno a uno) o en un Excel, y esas etiquetas entrenan y evalúan el modelo final.

<p align="center">
  <img src="docs/img/app_uso.gif" alt="Uso de la app: se busca Stardew Valley, aparecen los candidatos ordenados, se abre la explicación del primero y se guarda el caso como Similar" width="820">
  <br><sub>La app en 17 segundos: buscar, leer la explicación y guardar la decisión.</sub>
</p>

Para etiquetar no hace falta buscar: la pestaña **Etiquetar pares** muestra dos juegos lado a lado, se decide con un clic y aparece el siguiente. Arriba se ve cuánto lleva cada persona y cuánto le falta al equipo para entrenar el Modelo B.

<p align="center">
  <img src="docs/img/app_etiquetar.png" alt="Pestaña Etiquetar pares: tres pasos, contadores de progreso, dos juegos lado a lado con su descripción y tres botones: Posible copia, Similar y No similar" width="820">
  <br><sub>Etiquetar pares: un remake y su original, el caso típico de <i>Similar</i>.</sub>
</p>

---

## ⚙️ Cómo funciona

### Las señales

Cada una falla en casos distintos; por eso se combinan. Todas valen entre 0 y 1, salvo la distancia entre fechas.

| Señal | Qué pregunta responde | Cómo se calcula |
|---|---|---|
| `tfidf_cos` | ¿Usan **las mismas palabras**? | TF-IDF da más peso a las palabras raras; se mide la similitud coseno. |
| `emb_cos` | ¿Dicen **lo mismo** con otras palabras? | Modelo de lenguaje multilingüe (`paraphrase-multilingual-MiniLM-L12-v2`). |
| `img_cos` | ¿Sus imágenes **se ven parecidas**? | CLIP (`clip-ViT-B-32`) sobre la imagen de cabecera y hasta 3 capturas; se guarda el par más parecido. |
| `phash_sim` | ¿Comparten una imagen **casi idéntica**? | Hash perceptual de 64 bits: detecta capturas reutilizadas aunque cambie el tamaño. |
| `titulo_sim` | ¿Los **nombres** se parecen? | Comparación de las palabras del título, sin importar el orden. |
| `tags_jaccard` | ¿Comparten **géneros y tags**? | Tags en común ÷ tags totales. |
| `log_dias` | ¿Salieron **cerca en el tiempo**? | Logaritmo de los días entre lanzamientos. |
| `mismo_dev` | ¿Son del **mismo estudio**? | Una secuela propia no es un clon. |

### Las etiquetas

Un modelo necesita ejemplos de "sí merece revisión" y "no la merece":

* **Etiquetas débiles (automáticas):** pares de estudios distintos con descripción casi idéntica (`tfidf_cos ≥ 0,90` y `emb_cos ≥ 0,80`) como positivos, y pares del mismo tema con texto distinto como negativos. Hay miles, pero son aproximadas.
* **Etiquetas humanas:** el equipo revisa pares con criterios escritos en la [Guía de etiquetado](docs/GUIA_ETIQUETADO.md). El notebook genera un **lote de 100 pares** en Excel (lista desplegable, enlaces a Steam) y la app permite guardar casos con un clic.

### Dos modelos, para no hacer trampa

| | Modelo A | Modelo B |
|---|---|---|
| **Señales** | Imágenes, título, tags y fechas (**sin texto**) | Todas |
| **Etiquetas** | Débiles | Humanas |
| **Para qué** | Funciona desde el día 1. Como las etiquetas débiles salen del texto, el modelo **no puede ver el texto**: si lo viera, solo aprendería la regla que las creó. Así aprende a reconocer clones aunque la descripción esté reescrita. | Es el modelo final. Se activa solo cuando hay al menos 10 etiquetas humanas de cada clase. |

Ambos son una **regresión logística** (imputación de vacíos → estandarización → regresión), elegida porque es interpretable: el aporte de cada señal se puede mostrar en la app. Se compara con *gradient boosting* como referencia.

### Evaluación sin fugas

* **Validación cruzada por familias** (`GroupKFold`): un juego y sus clones nunca quedan repartidos entre entrenamiento y prueba.
* **Métricas pensadas para revisar pocos casos:** PR-AUC (útil cuando los positivos son pocos) y **precisión@20** (de los 20 pares que el modelo pone arriba, cuántos valían la pena), siempre contra la línea base TF-IDF y el azar.

### Explicación de cada par

Al elegir un candidato, la app muestra qué señales suben y cuáles bajan la probabilidad, y cuánto empujó cada una (debajo aparecen las imágenes de ambos juegos lado a lado; en las capturas se ocultan porque son arte de Steam):

<p align="center">
  <img src="docs/img/app_explicacion.png" alt="Explicación del par Stardew Valley y Cornucopia: aporte de cada señal a la probabilidad" width="800">
</p>

---

## 🔍 Un ejemplo paso a paso

Qué pasa cuando alguien busca ***Stardew Valley*** (ConcernedApe, 2016). Son valores reales del Modelo A.

**Paso 1 · Candidatos.** De 137.976 juegos, el sistema se queda con los vecinos más cercanos por palabras y por significado: hasta 20 juegos en vez de todo el catálogo. En la app se agregan los que tienen una imagen casi idéntica, para no perder los clones que reescriben la descripción pero reutilizan las capturas.

**Paso 2 · Señales.** Para cada candidato se miden las señales. Estas son las del primero de la lista, *Cornucopia®* (2023, otro estudio):

| Señal | Valor | Lectura |
|---|---|---|
| Géneros y tags en común | 0,71 | Comparten 7 de cada 10 tags: muy alto. |
| Imágenes parecidas (CLIP) | 0,57 | Parecido visual moderado. |
| Imagen casi idéntica (hash) | 0,50 | No comparten ninguna imagen igual: 0,50 es lo que dan dos imágenes cualquiera. |
| Títulos parecidos | 0,16 | Los nombres no se parecen. |
| Días entre lanzamientos | ~2.700 | Salieron con más de 7 años de diferencia. |

**Paso 3 · El modelo suma.** Cada señal empuja la probabilidad hacia arriba o hacia abajo. El aporte es positivo si el valor está **por encima** de lo habitual en los pares de entrenamiento, y negativo si está por debajo:

| | Aporte |
|---|---|
| Punto de partida del modelo | −0,29 |
| Géneros y tags en común | **+0,73** |
| Imágenes parecidas (CLIP) | −0,61 |
| Imagen casi idéntica (hash) | −0,31 |
| Títulos parecidos | −0,12 |
| Distancia entre fechas | +0,07 |
| **Suma** | **−0,53** |

La regresión logística convierte esa suma en una probabilidad: 1 ÷ (1 + e^0,53) = **0,37**.

**Paso 4 · Lectura humana.** 37 % es el valor más alto de la lista, pero es bajo. El modelo dice: *"es el más parecido que encontré, sobre todo por los tags; las imágenes y el nombre no apuntan a una copia"*. La persona abre ambos juegos en Steam, compara y guarda su decisión (en la animación de arriba, **Similar**: mismo género, arte distinto). Esa decisión queda como etiqueta humana.

> Este ejemplo muestra justo el caso difícil: dos juegos del mismo género se parecen mucho en tags sin que uno copie al otro. Por eso el sistema explica cada número y no decide solo.

---

## 🏗️ Arquitectura

Dónde corre cada parte y cómo viajan los datos. Todo usa servicios gratuitos.

```mermaid
flowchart LR
    K[("Kaggle<br>catálogo de Steam")] --> NB
    IMG[("Tienda de Steam<br>imágenes públicas")] --> NB

    subgraph COLAB["Google Colab · GPU"]
        NB["Notebook principal<br>señales · entrenamiento · evaluación"]
    end

    NB -- "paquete del modelo" --> HF[("Hugging Face<br>dataset privado")]
    HF -- "se descarga al iniciar" --> APP

    subgraph OCI["Servidor OCI · siempre encendido"]
        CADDY["Caddy<br>HTTPS"] --> APP["App Gradio<br>candidatos y explicación"]
    end

    EQ(["Equipo<br>navegador + contraseña"]) --> CADDY
    APP -- "casos marcados" --> DRIVE[("Google Drive<br>etiquetas humanas")]
    XLS["Excel del lote<br>100 pares"] --> DRIVE
    DRIVE -- "reentrenar · Modelo B" --> NB
```

| Pieza | Qué hace | Por qué ahí |
|---|---|---|
| **Google Colab** | Calcula embeddings e imágenes, entrena y evalúa. | Necesita GPU y solo se usa de vez en cuando. |
| **Hugging Face (privado)** | Guarda el paquete del modelo (~630 MB). | Los datos de Steam no pueden ir en este repositorio público. |
| **Servidor OCI** | Muestra la app las 24 horas, con HTTPS y contraseña. | Solo carga resultados ya calculados: le basta 1 CPU y 6 GB de RAM. |
| **Google Drive** | Reúne las etiquetas del equipo. | El notebook las lee directo desde ahí. |

El círculo se cierra cuando las etiquetas vuelven al notebook: así se entrena el **Modelo B**. Los comandos de cada paso están en la [guía del despliegue](despliegue/oci/README.md).

---

## 📊 Resultados

Corrida completa en Google Colab (GPU T4), 23 de noviembre de 2026, sobre **137.976 juegos** de Steam, con 3.000 pares de etiquetas automáticas y **88 pares revisados a mano** por el equipo (17 coincidencias relevantes y 71 casos legítimos o descartados).

### Con etiquetas humanas (la evaluación que vale)

<p align="center">
  <img src="docs/img/resultados.png" alt="Con 88 pares revisados a mano. PR-AUC: TF-IDF 0,225, embeddings 0,279, Modelo A 0,447, Modelo B 0,388. Precisión@20: 0,10, 0,25, 0,40 y 0,50. Azar: cerca de 0,19" width="820">
</p>

| Método | PR-AUC | ROC-AUC | Precisión@20 |
|---|---|---|---|
| Línea base: solo TF-IDF | 0,225 | 0,592 | 0,10 |
| Embeddings de texto | 0,279 | 0,670 | 0,25 |
| **Modelo A** (sin texto, etiquetas automáticas) | **0,447** | **0,800** | 0,40 |
| **Modelo B** (todas las señales, etiquetas humanas) | 0,388 | 0,792 | **0,50** |
| Azar (referencia) | ≈ 0,19 | 0,50 | ≈ 0,19 |

* **El Modelo A duplica a la línea base de texto** (PR-AUC 0,45 contra 0,23), en pares que **nunca vio**: se entrenó solo con etiquetas automáticas.
* **El Modelo B** se evalúa con validación cruzada en 5 partes sobre los mismos 88 pares. En el conjunto queda por debajo del A, pero arriba de la lista acierta más: **la mitad de sus 20 primeros pares son coincidencias reales**. Con 17 positivos aprende poco; es una primera versión.
* **La app publicada usa el Modelo B por defecto** desde el 23 de noviembre. En las pestañas de búsqueda y comparación se puede elegir el Modelo A, que ordena mejor el conjunto.
* ⚠️ **Son 88 pares:** los números se mueven bastante con pocos datos. El notebook ya dejó un **lote nuevo de 100 pares** para seguir etiquetando.

**De dónde salen estos números:** de la **sección 7** del [notebook principal](FairPlay_AI_Clasificador_Pares.ipynb) (*Evaluación con etiquetas humanas*). Las etiquetas están en `data/lote_etiquetado.xlsx`, que no se sube al repositorio.

### Con etiquetas automáticas (Modelo A)

Validación cruzada por familias sobre los 3.000 pares con etiquetas débiles (750 positivos), sección 6 del notebook:

| Modelo | PR-AUC | ROC-AUC | Precisión@20 |
|---|---|---|---|
| Modelo A · regresión logística | 0,358 | 0,666 | 0,25 |
| Modelo de comparación · gradient boosting | 0,459 | 0,752 | 0,60 |
| Azar (referencia) | 0,247 | 0,499 | 0,30 |

**Sobre el gradient boosting:** es un **modelo de comparación**. Se entrenó y se evaluó igual que la regresión logística: mismos 3.000 pares, mismas señales y misma validación cruzada por familias (`HistGradientBoostingClassifier` de scikit-learn, con árboles de profundidad 3). Con las etiquetas automáticas rinde mejor, pero la app usa la regresión logística porque permite explicar cada resultado. Todavía no se compara con etiquetas humanas.

**¿Qué señales pesan más?** En el Modelo A, la que más empuja es la coincidencia de géneros y tags, seguida por el parecido de las imágenes:

<p align="center">
  <img src="docs/img/pesos_senales.png" alt="Coeficientes: géneros y tags 1,02; imágenes CLIP 0,26; hash 0,14; títulos 0,11; distancia entre fechas 0,06" width="680">
</p>

**Cómo leer estos números:**

* ✅ **Lo que muestran:** con pares revisados por personas, combinar imágenes, título, tags y fechas ordena mucho mejor que comparar solo el texto. Las imágenes aportan información real.
* ⚠️ **Lo que no muestran:** que el sistema detecte copias. Mide si pone arriba los pares que el equipo consideró dignos de revisión. Las etiquetas automáticas, además, salen del texto: miden "texto casi idéntico", no "copia".
* 🚫 **Corrida descartada:** una versión anterior dio PR-AUC 0,669 con etiquetas automáticas, pero estaba inflada: a los negativos les faltaba la imagen mucho más que a los positivos y el modelo aprendió "sin imagen = no es copia". Se corrigió entrenando solo con pares que tienen imagen. **No citar ese número.**

---

## 🚀 Pruébalo

### Opción 1 · App publicada (lo más rápido)

La app está en línea las 24 horas en un servidor gratuito de Oracle Cloud. Pide un usuario y una contraseña porque guarda las etiquetas que entrenan el modelo.

**La dirección y la contraseña las entrega el equipo** (no se publican en el repositorio). Cómo está armado el servidor: [guía del despliegue](despliegue/oci/README.md).

### Opción 2 · Demo en Colab (sin instalar nada)

1. Abrir [`FairPlay_AI_Demo.ipynb`](FairPlay_AI_Demo.ipynb) en Google Colab (no necesita GPU).
2. *Entorno de ejecución → Ejecutar todo* y aceptar el acceso a Google Drive.
3. A los ~5 minutos aparece un enlace `https://….gradio.live`: ábrelo y compártelo.

El enlace funciona mientras la pestaña de Colab siga abierta (hasta una semana). Requiere que el paquete del modelo esté en `MyDrive/fairplay/salidas/paquete_app/` (lo crea el notebook principal). Los casos que se marquen en la demo se guardan en Drive. Para etiquetar en equipo conviene la app publicada, que reúne todos los casos en un solo archivo.

> Hugging Face Spaces con Gradio ahora exige la suscripción PRO, por eso la demo usa el enlace temporal de Gradio. Alternativas en la [Guía técnica §8](docs/GUIA_TECNICA.md#8-publicar-la-demo).

### Opción 3 · Entrenar el modelo (notebook principal)

1. Abrir [`FairPlay_AI_Clasificador_Pares.ipynb`](FairPlay_AI_Clasificador_Pares.ipynb) en Colab con el botón de arriba.
2. *Entorno de ejecución → Cambiar tipo de entorno → GPU T4*.
3. *Ejecutar todo* y aceptar el acceso a Drive.

Descarga el dataset de Kaggle, calcula embeddings e imágenes (todo queda en caché en Drive), entrena, evalúa, genera el lote para etiquetar y **exporta el paquete** que usa la app. La primera corrida es larga (solo las imágenes de cabecera de todo el catálogo toman unos 45 minutos); las siguientes reutilizan la caché.

### Opción 4 · App en tu computador

```bash
python -m venv .venv
.venv\Scripts\activate            # Mac/Linux: source .venv/bin/activate
pip install -r "Primera fase práctica/requirements.txt"
cd "Primera fase práctica"
python app.py                     # abre http://127.0.0.1:7860
```

Sin más pasos funciona la **línea base TF-IDF**. Para la pestaña **Modelo entrenado**, copia los cuatro archivos de `MyDrive/fairplay/salidas/paquete_app/` a `Primera fase práctica/modelo/`. En Windows, `.\demo.ps1` hace todo esto y además intenta abrir un enlace público. Detalles en el [README de la app](Primera%20fase%20práctica/README.md).

| Pestaña | Para qué sirve |
|---|---|
| **Etiquetar pares** | La cola de revisión: muestra dos juegos lado a lado, se decide con un clic y aparece el siguiente. Lleva la cuenta de cada persona y de lo que le falta al equipo para el Modelo B. Permite saltar un par y deshacer la última etiqueta. |
| **Buscar un juego** | Candidatos para un juego, ordenados por probabilidad de revisión, con señales, imágenes y explicación. Se puede elegir con qué modelo ordenar (A o B). |
| **Comparar dos juegos** | Un par concreto: los dos juegos lado a lado, lo que opina cada modelo y la etiqueta. |
| Línea base (solo palabras) | La referencia TF-IDF: buscar similares, comparar dos juegos por sus palabras y buscar a partir de un texto nuevo (en inglés). |
| Ayuda | Cómo etiquetar en 3 pasos, qué etiqueta poner y para qué sirve cada pestaña. |

Arriba se escribe **tu nombre** una sola vez (el navegador lo recuerda) y un aviso indica qué modelo usa la app por defecto (el B, si el paquete lo trae). En **Buscar un juego** y **Comparar dos juegos** se puede cambiar al otro modelo para ver cómo cambia el orden. En las tres primeras pestañas se puede guardar un caso (*Posible copia*, *Similar*, *No similar*) que se suma a las etiquetas humanas.

### Opción 5 · Ayudar a etiquetar

Sigue la [Guía de etiquetado](docs/GUIA_ETIQUETADO.md): copia `salidas/lote_para_etiquetar.xlsx` a `MyDrive/fairplay/data/lote_etiquetado.xlsx`, complétalo con la lista desplegable y vuelve a correr el notebook.

### Opción 6 · Buscar sospechosos con las reseñas

Los jugadores suelen ser los primeros en escribir *"esto es una copia de X"*. [`FairPlay_AI_Resenas.ipynb`](FairPlay_AI_Resenas.ipynb) lee reseñas públicas de Steam, marca las que usan expresiones como *clone*, *rip-off* o *asset flip* y, si cerca nombran a otro juego del catálogo, propone ese par para etiquetar. Se corre en Colab sin GPU y guarda la lista en Drive.

Es una **pista para decidir qué mirar primero**, no una señal del modelo ni una prueba: *clone* también se usa para describir un género. Idea sugerida por el profesor del curso.

### Tests

```bash
pip install -r requirements-dev.txt
pytest
```

83 tests comprueban la línea base (el clon queda primero, puntajes simétricos, caché), las señales por par (imágenes idénticas, datos faltantes), el modelo entrenado (candidatos ordenados, candidatos por imagen casi idéntica, elegir el Modelo A o el B, explicación legible, versión de scikit-learn incompatible) y la app (guardar casos, construir la interfaz con y sin modelo, descargar desde Hugging Face, pedir contraseña solo si está configurada), las tarjetas de la interfaz, la cola de revisión (no repite pares, cuenta el progreso), el análisis de reseñas (expresiones de copia, menciones de otros juegos) y el filtro de pares casi idénticos. Se corren solos en GitHub Actions en cada push.

---

## 📂 Estructura del repositorio

```plaintext
sic-ia-clone-radar/
├── FairPlay_AI_Clasificador_Pares.ipynb  # ⭐ Notebook principal: datos reales, señales, modelo, evaluación y exportación.
├── FairPlay_AI_Demo.ipynb                # Abre la app en Colab con un enlace público temporal.
├── FairPlay_AI_Resenas.ipynb             # Busca pares sospechosos leyendo las reseñas de los usuarios.
├── FairPlay_AI_DBSCAN.ipynb              # Primer experimento con datos simulados (antecedente).
├── Primera fase práctica/                # La app web.
│   ├── app.py                            # Interfaz Gradio y registro de casos.
│   ├── vista.py                          # Tema, estilos y tarjetas HTML de la interfaz.
│   ├── cola.py                           # Cola de la pestaña «Etiquetar pares»: qué par toca y cuánto lleva el equipo.
│   ├── resenas.py                        # Reseñas de usuarios: expresiones de copia y juegos que nombran.
│   ├── modelo.py                         # Carga el paquete del modelo, busca candidatos y explica pares.
│   ├── senales.py                        # Señales por par, calculadas igual que en el notebook.
│   ├── similitud.py                      # Línea base TF-IDF + similitud coseno.
│   ├── demo.ps1                          # Un clic para abrir la app con enlace público (Windows).
│   ├── assets/                           # Logo e ícono de la app.
│   ├── LEEME_PROBADORES.md               # Guía para quienes prueban la app.
│   ├── README.md                         # Instrucciones de la app.
│   ├── requirements.txt                  # Dependencias con versiones fijas (Python 3.12).
│   └── environment.yml                   # Entorno Conda equivalente.
├── docs/
│   ├── GUIA_TECNICA.md                   # Documentación técnica completa (stack, señales, modelo, métricas).
│   ├── GUIA_ETIQUETADO.md                # Criterios y flujo para etiquetar pares.
│   └── img/                              # Logo e imágenes de este README.
├── despliegue/oci/                       # Servidor gratuito en Oracle Cloud: instalación, HTTPS y comandos para reentrenar.
├── experimentos/                         # Ideas que todavía no entran al modelo: casi idénticos, RAM++, código, trailers.
├── tests/                                # Tests automáticos (pytest).
├── Documentos/                           # Informe, pitch y hoja de trabajo del equipo.
├── .github/workflows/tests.yml           # Corre los tests en cada push (GitHub Actions).
├── requirements-dev.txt                  # Dependencias para desarrollar (app + pytest).
└── requirements-notebook.txt             # Dependencias del notebook fuera de Colab.
```

### Stack

| Pieza | Uso |
|---|---|
| Python 3.12 · pandas · NumPy | Base de todo el proyecto. |
| scikit-learn 1.9.1 | TF-IDF, regresión logística, validación cruzada y métricas (versión fija en notebook y app). |
| sentence-transformers | Embeddings de texto multilingües y CLIP para imágenes. |
| imagehash · Pillow | Hash perceptual de imágenes. |
| PyTorch (Colab, GPU) | Búsqueda de vecinos en segundos sobre 138 mil juegos. |
| Gradio | App web y enlace público temporal. |
| Oracle Cloud (Always Free) · Caddy | Servidor siempre encendido con HTTPS automático. |
| Hugging Face Hub | Dataset privado con el paquete del modelo. |
| pytest · GitHub Actions | Tests automáticos en cada push. |

Por qué se eligió cada pieza, y lo que se descartó a propósito, en la [Guía técnica §4](docs/GUIA_TECNICA.md#4-el-stack-y-por-qué-se-eligió-cada-pieza).

---

## 🔒 Datos y ética

* **Fuente:** dataset público de Steam en Kaggle (FronkonGames) e imágenes del CDN público de la tienda, usados solo para análisis académico.
* **No se publican** datos de Steam, imágenes ni etiquetas del equipo en este repositorio: viven en Google Drive y en un dataset privado de Hugging Face. Las capturas de este README no incluyen arte de los juegos.
* **No se usa SteamDB** como fuente automática: sus términos prohíben el scraping y entrenar IA con sus datos.
* **El resultado es una prioridad de revisión, no un veredicto.** La app lo dice en cada búsqueda: una probabilidad alta significa "vale la pena revisarlo", no "es una copia".

---

## 🚧 Limitaciones

* Las etiquetas débiles salen del texto: miden "texto casi idéntico", no "copia". Por eso hace falta el Modelo B con etiquetas humanas.
* El Modelo B se entrenó con solo 88 pares (17 positivos), etiquetados por una persona. Sus números son preliminares y no hay todavía una medida de acuerdo entre etiquetadores.
* El TF-IDF está pensado para inglés. Las descripciones en otros idiomas se filtran de las etiquetas débiles.
* Pocas imágenes por juego: header y 3 capturas para los ~9 mil juegos de entrenamiento, y solo el header para el resto (con una sola imagen, `img_cos` sale algo más bajo). No se analizan videos ni jugabilidad.
* La señal más fuerte del Modelo A es la coincidencia de tags, que también separa géneros: el modelo puede sobrevalorar pares del mismo género.
* Solo Steam.

Lista completa en la [Guía técnica §11](docs/GUIA_TECNICA.md#11-limitaciones-conocidas).

---

## 🗺️ Estado del proyecto y próximos pasos

| Hito | Fecha | Estado |
|---|---|---|
| Catálogo de Steam limpio (137.976 juegos) e imágenes de 137.966 | nov 2026 | ✅ Listo |
| Señales por par, Modelo A y evaluación con validación por familias | nov 2026 | ✅ Listo |
| App con el modelo entrenado, explicación y registro de casos | nov 2026 | ✅ Listo |
| Demo pública (Colab + enlace de Gradio) | nov 2026 | ✅ Lista |
| App publicada 24/7 con HTTPS y contraseña (Oracle Cloud) | nov 2026 | ✅ Lista |
| App rediseñada para etiquetar: cola de revisión, progreso del equipo, saltar y deshacer | nov 2026 | ✅ Lista |
| Búsqueda de pares sospechosos en las reseñas de los usuarios | nov 2026 | ✅ Primera corrida hecha |
| Lote de 100 pares para etiquetar | nov 2026 | ✅ Etiquetado (93 pares útiles, 88 en el catálogo) |
| **Modelo base funcionando** | 24 nov | ✅ Modelo A |
| Modelo B y evaluación con etiquetas humanas | 27 nov | ✅ Entrenado el 23 nov · en la app publicada |
| Segundo lote de etiquetas (más positivos para el Modelo B) | dic 2026 | 💡 Lote nuevo de 100 pares listo |
| **Demo y README** | 30 nov | 🔄 En revisión |
| **Presentación final (7 min)** | 3 dic | 🔄 En preparación |

**Trabajo futuro:** usar las reseñas de los usuarios como una señal más del modelo (hoy solo ayudan a elegir qué pares etiquetar); comparar videos y más capturas por juego; sumar otras tiendas (itch.io, Roblox); y, solo con acceso legítimo al código fuente, comparar código mediante grafos de flujo de control.

---

## 🧪 Antecedente: primer experimento con datos simulados

[`FairPlay_AI_DBSCAN.ipynb`](FairPlay_AI_DBSCAN.ipynb) probó la hipótesis central sobre un catálogo simulado de 28 juegos (clones de *Escape the Walls*, *Farm Tycoon* y *Racing Legends*, más señuelos del mismo género), agrupando con DBSCAN:

| Enfoque | F1 | Precisión |
|---|---|---|
| Solo texto (TF-IDF) | 0,636 | 47,9 % |
| Texto + imagen simulada | 0,912 | 100 % |

Mostró que **combinar señales ayuda si la imagen es informativa**, pero los "embeddings de imagen" eran simulados y los clones compartían un centro visual por construcción. Por eso el equipo pasó a datos reales de Steam con el notebook principal.

---

## ❓ Preguntas frecuentes

**¿FairPlay AI detecta plagio?**
No. Calcula qué pares conviene que una persona revise primero. Decidir si hay copia requiere criterio humano y, a veces, legal.

**¿Por qué una regresión logística y no un modelo más potente?**
Porque se puede explicar: el aporte de cada señal es una multiplicación, y la app lo muestra. Con las etiquetas automáticas, el *gradient boosting* rinde mejor (PR-AUC 0,459 frente a 0,358), pero no permite justificar cada resultado con esa claridad. En un sistema que apoya decisiones delicadas, se priorizó entender por qué.

**¿Por qué el Modelo A no mira el texto?**
Sus etiquetas automáticas se crearon con una regla sobre el texto. Si el modelo viera el texto, solo aprendería esa regla. Al ocultárselo, tiene que aprender de imágenes, títulos y tags.

**¿Por qué hacen falta etiquetas humanas?**
Las automáticas miden "descripción casi idéntica", que no es lo mismo que "merece revisión". Solo personas pueden dar esa respuesta, y con ella se entrena y se evalúa el Modelo B.

**¿Por qué un 37 % aparece primero, si es una probabilidad baja?**
La lista ordena del más al menos recomendable. Si el primero tiene una probabilidad baja, el mensaje es que ese juego no tiene candidatos preocupantes.

**¿Qué pasa con un juego que salió después de armar el catálogo?**
No aparece en la búsqueda por nombre. Se puede pegar su descripción en la pestaña *Texto nuevo*. Revisar los lanzamientos nuevos de forma automática queda como trabajo futuro.

**¿Los datos de Steam están en este repositorio?**
No. El código es público; el catálogo, las imágenes y las etiquetas quedan en almacenamiento privado del equipo.

---

## 📖 Glosario

| Término | En simple |
|---|---|
| **Par** | Dos juegos que se comparan entre sí. |
| **Señal** | Una medida de parecido entre los dos juegos de un par, casi siempre entre 0 y 1. |
| **TF-IDF** | Forma de comparar textos por sus palabras, que da más peso a las poco comunes. |
| **Embedding** | Lista de números que resume el significado de un texto o una imagen; dos parecidos quedan cerca. |
| **CLIP** | Modelo de IA que convierte imágenes en embeddings. |
| **Hash perceptual** | "Huella" de una imagen que casi no cambia si se redimensiona o se recomprime. |
| **Jaccard** | Elementos en común ÷ elementos totales. |
| **Regresión logística** | Modelo que suma las señales con un peso cada una y entrega una probabilidad. |
| **Etiqueta débil** | Etiqueta creada por una regla automática: abundante, pero aproximada. |
| **Etiqueta humana** | Decisión de una persona del equipo sobre un par. |
| **PR-AUC** | Nota entre 0 y 1 que mide si los pares que valen la pena quedan arriba en la lista; sirve cuando hay pocos positivos. |
| **Precisión@20** | De los 20 primeros pares de la lista, qué fracción valía la pena. |
| **Validación cruzada por familias** | Evaluar con juegos que el modelo no vio al entrenar, ni ellos ni sus parecidos. |

Glosario completo en la [Guía técnica §12](docs/GUIA_TECNICA.md#12-glosario).

---

## 📚 Documentación

| Documento | Para quién |
|---|---|
| [Guía técnica](docs/GUIA_TECNICA.md) | Quien quiera entender o modificar el sistema: flujo de datos, cada señal, el modelo, las métricas, cómo correr todo y cómo trabajar con Git. |
| [Guía de etiquetado](docs/GUIA_ETIQUETADO.md) | Quien etiquete pares para el Modelo B. |
| [README de la app](Primera%20fase%20práctica/README.md) | Quien instale o publique la app. |
| [Guía del despliegue](despliegue/oci/README.md) | Quien mantenga el servidor o reentrene el modelo. |
| [Guía para probadores](Primera%20fase%20práctica/LEEME_PROBADORES.md) | Quien pruebe la app y reporte problemas. |


---

## 🛠️ Herramientas complementarias

Como extensión de FairPlay AI, se desarrollaron dos herramientas complementarias que amplían el análisis comparativo de videojuegos desde una perspectiva visual y de código fuente.

Ambas funcionan de manera modular e independiente de la aplicación principal, conservando su identidad visual y evitando sobrecargar los recursos del sistema.

| Herramienta | Qué pregunta responde | Modelo |
|---|---|---|
| Comparador visual | ¿Qué elementos visuales comparten dos videojuegos? | RAM++ |
| Comparador de código | ¿Qué tan similares son sus fragmentos de código fuente? | CodeBERT |

### Comparador visual · RAM++

Utiliza RAM++ (Recognize Anything Plus), un modelo preentrenado de visión computacional desarrollado por investigadores de OPPO Research, basado en la arquitectura Swin Transformer Large.

Mediante el reconocimiento visual de vocabulario abierto y la clasificación multietiqueta, identifica los elementos presentes en las imágenes de dos videojuegos.

- **Qué entra:** imágenes de dos videojuegos.
- **Qué hace:** identifica elementos visuales mediante etiquetas y compara los resultados.
- **Qué sale:** características propias de cada videojuego y características compartidas.

### Comparador de código · CodeBERT V4

Utiliza CodeBERT, un modelo preentrenado desarrollado por investigadores de Microsoft, basado en RoBERTa, una evolución de BERT.

Se experimentó con tres versiones del modelo para adaptar su capacidad de comparación al lenguaje GDScript, utilizado por el motor Godot.

| Versión | Enfoque |
|---|---|
| CodeBERT original | Modelo preentrenado sin modificaciones. |
| CodeBERT MLM | Ajuste fino parcial mediante predicción de tokens enmascarados. |
| CodeBERT contrastivo | Ajuste fino mediante aprendizaje contrastivo para mejorar la separación entre fragmentos similares y diferentes. |

El modelo representa los fragmentos de código mediante embeddings y realiza comparaciones utilizando la similitud coseno.

- **Qué entra:** archivos de código fuente de dos videojuegos.
- **Qué hace:** extrae y compara sus funciones mediante representaciones vectoriales.
- **Qué sale:** medidas de similitud y un ranking de los fragmentos más parecidos.

### Arquitectura y despliegue

| Pieza | Qué hace |
|---|---|
| Google Colab | Ejecuta RAM++ y permite entrenar las variantes de CodeBERT utilizando GPU. |
| Streamlit | Proporciona la interfaz de las herramientas complementarias. |
| PyTorch | Ejecuta los modelos y sus operaciones tensoriales. |
| Transformers | Permite cargar y adaptar CodeBERT. |
| GitHub | Aloja el código y la documentación de las herramientas. |

Se optó por una implementación modular debido a los requerimientos computacionales de los modelos y las limitaciones de los servicios gratuitos de alojamiento. De esta manera, las herramientas pueden ejecutarse de forma independiente sin afectar el funcionamiento de la aplicación principal.

### Limitaciones

- RAM++ presenta dificultades para reconocer determinados elementos en imágenes de estilo pixel art.
- CodeBERT se adaptó utilizando un conjunto de datos sintéticos en GDScript, por lo que sus resultados son preliminares.
- El análisis de código requiere acceso legítimo a los archivos fuente.
- Las sesiones de Google Colab pueden requerir reinicios debido a las limitaciones del servicio de alojamiento.

> ⚠️ La similitud visual no implica necesariamente similitud de código, y la similitud de código no implica necesariamente similitud visual. Estas herramientas buscan proporcionar información técnica a jugadores, desarrolladores y terceros interesados, sin emitir veredictos de plagio ni abordar aspectos jurídicos.

### 🚀 Pruébalo

| Recurso | Enlace |
|---|---|
| Aplicación de herramientas complementarias | [Abrir en Streamlit](https://fairplay-ai-tool.streamlit.app/) |
| Repositorio de las herramientas | [GitHub](https://github.com/lobotomizedrequiem777-spec/fairplay-ai-tools) |
| Notebook de RAM++ | [Abrir en Colab](https://colab.research.google.com/drive/1KIhWf5ayAk7Sad_GjuqMEHOcvWLv57EU?usp=sharing) |
| Notebook de entrenamiento de CodeBERT | [Abrir en Colab](https://colab.research.google.com/drive/142GJJOzhhpbl0vfH7PkA68UUJWOu2z0H?usp=sharing) |

### Referencias

- [RAM++ · Recognize Anything](https://github.com/OPPO-Mente-Lab/recognize-anything)
- [CodeBERT · Microsoft Research](https://github.com/microsoft/CodeBERT)
- [CodeBERT · Modelo preentrenado](https://huggingface.co/microsoft/codebert-base)
