# Guion de Video Demostrativo — Deliverable 4 (`2:55`, <= 3 minutos)

**Proyecto:** Especialización Multi-LoRA por rol (`Enrutador + Recuperador + Redactor` + `Verificador` intacto) sobre `Qwen/Qwen3-4B` en normativa académica UdeC.  
**Participantes:** Álvaro Contreras y Pablo Cortés.  
**Notebook de ejecución en vivo (Colab T4):** `Deliverable 4/D4_colab_video_demo.ipynb` (respaldo offline en `video/mostrar_demo_d4.py`).  
**Locución:** Voz clonada de Álvaro (`clonar_v3.py`, perfil híbrido XTTS-v2 con 15 referencias acústicas limpias, velocidad nativa `1.00x`).  
**Video publicado (Drive, acceso público):** [D4_Video_Demo_3LoRA_con_voz.mp4 (`2:55`)](https://drive.google.com/drive/folders/1CQ67x2bGteSNBBqrHokag1-mVy8Ttds_?usp=share_link).

---

## Estructura cronometrada (`175,0 s` = `2:55` · `367` palabras reales)

| Bloque | Tramo video | Audio neto | Contenido visual (`1080p` nativo continuo) |
|---|---|---:|---|
| **1. Arquitectura y Verificador** | `0:00 – 0:33.8` (`33,83 s`) | `31,51 s` | `main.pdf` (Sección 1 y grafo completo de los 4 roles sobre hoja blanca limpia). |
| **2. Datos antifuga y curvas** | `0:33.8 – 0:52.3` (`18,46 s`) | `16,13 s` | `main.pdf` (tablas por rol sin artículos de evaluación y curvas entrenamiento/validación). |
| **3.0 Arranque en vivo y traza** | `0:52.3 – 1:02.6` (`10,35 s`) | `8,03 s` | Colab T4 pantalla completa: adaptadores desde HF, ejecución Paso 3 y streaming inicial en vivo. |
| **3A. Consulta 1 (`H07`: 42 créd.)** | `1:02.6 – 1:30.5` (`27,88 s`) | `23,40 s` | Colab en vivo: streaming Base vs `3-LoRA` acelerado + scroll continuo por tarjeta, respuestas y trazas (`13 -> 4`). |
| **3B. Consulta 2 (`A01`: certamen)** | `1:30.5 – 1:42.0` (`11,51 s`) | `10,08 s` | Colab en vivo: scroll continuo sobre pregunta de estudiante (`19 -> 10`), mostrando honestamente la omisión en certificación. |
| **3C. Consulta 3 (`A02`: 2.ª reprob.)** | `1:42.0 – 2:05.8` (`23,74 s`) | `20,52 s` | Colab en vivo: avance de ejecución real en T4 + scroll continuo por `A02` (`16 -> 6`, `1` año y `10` días). |
| **4. Evaluación completa A100** | `2:05.8 – 2:24.7` (`18,95 s`) | `16,63 s` | `main.pdf` (tabla oficial A100 completa `64/75` vs `62/75` Base, `-41,0%` llamadas). |
| **5. Fallo real (`H03`) y cierre** | `2:24.7 – 2:55.0` (`30,28 s`) | `25,92 s` | Colab en vivo: ejecución Paso 4, tarjeta de fallo `H03` (`153` vs `24/25` días) y scroll al resumen oficial A100. |

---

## Guion hablado bloque por bloque (sin códigos opacos en voz)

### Bloque 1 | Arquitectura y por qué no se entrena el Verificador (`33,83 s`)
> Hola, somos Álvaro Contreras y Pablo Cortés. Este es nuestro asistente sobre reglamentos de Ingeniería, con un solo modelo y cuatro roles: el enrutador ordena la pregunta, el recuperador busca artículos, el redactor formula la respuesta y el verificador la revisa. Como ajustar instrucciones ya generaba errores, entrenamos los tres primeros agentes y dejamos al verificador sin entrenar porque al adaptarlo rechazaba respuestas válidas y bajaba el rendimiento.

### Bloque 2 | Datos por rol sin fuga y qué indica la convergencia (`18,46 s`)
> Entrenamos cada rol por separado con ejemplos propios, excluyendo todos los artículos evaluados y revisando una muestra a mano. En los gráficos, el error de entrenamiento y el de validación bajan juntos sin separarse, confirmando aprendizaje sin memorizar.

### Bloque 3.0 | Arranque en vivo en Colab T4 y registro entre agentes (`10,35 s`)
> Ahora probamos en vivo en Colab comparando el modelo base y nuestros adaptadores sobre las mismas preguntas, viendo cada mensaje intermedio.

### Bloque 3A | Consulta estrella 1: promedio de créditos (`27,88 s`)
> Primera consulta: si un alumno con cuarenta y dos créditos al cuarto semestre cae en baja académica. En las trazas, el base repite búsquedas, gasta trece llamadas y afirma que faltan datos, siendo rechazado. Nuestro sistema resuelve en cuatro llamadas: divide cuarenta y dos en cuatro, calcula diez coma cinco y concluye que no cae, citando el artículo catorce de Ingeniería.

### Bloque 3B | Consulta 2: falta a certamen por enfermedad (`11,51 s`)
> En la consulta sobre faltar enfermo a un certamen, recorta casi a la mitad las llamadas y acierta plazo y apelación, pero omite quién certifica.

### Bloque 3C | Consulta estrella 3: segunda reprobación en segundo año (`23,74 s`)
> Tercera consulta, fuera del entrenamiento: reprobar por segunda vez un obligatorio en segundo año con buen promedio. El base confunde plazos en dieciséis llamadas. Nuestro sistema aprueba a la primera en seis: confirma baja, un año para postular y diez días de respuesta, citando ambos reglamentos.

### Bloque 4 | Evaluación completa en A100 (`18,95 s`)
> En la evaluación completa entendimos la mejora: entrenar solo al redactor dejaba el cuello de botella en búsqueda. Con tres adaptadores logramos sesenta y cuatro de setenta y cinco aciertos —frente a sesenta y dos del base— con cuarenta y un por ciento menos llamadas y cero citas inventadas.

### Bloque 5 | Fallo real del calendario 2026 y cierre (`30,28 s`)
> Cerramos con un fallo real: comparar días entre inicio de clases y límite para modificar ramos en el calendario académico, donde correspondía veinticuatro y veinticinco días. En la traza, el recuperador cortó sin traer los inicios de clases; sin esas fechas, el redactor restó los límites y dio ciento cincuenta y tres días tras tres rechazos. Todo queda en el repositorio. Gracias.
