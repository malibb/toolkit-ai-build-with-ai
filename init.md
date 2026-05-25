# 🛠️ Toolkit Maestro: Inteligencia Artificial en Ingeniería

Este repositorio contiene frameworks, parámetros y estrategias para integrar modelos de lenguaje (LLM) en flujos de trabajo técnicos, industriales y operativos. Diseñado para pasar de la experimentación básica a la orquestación avanzada.

---

## 💡 Dato Curioso Técnico: Optimización de Tokens (FinOps)

¿Sabías que **escribir tus prompts en inglés gasta menos tokens, cuesta menos dinero y responde más rápido**?

Los Modelos de Lenguaje (LLMs) leen "tokens" (fragmentos de texto), no palabras. Como fueron entrenados mayoritariamente en inglés, están altamente optimizados para ese idioma.

* 🇺🇸 **En inglés:** Una palabra promedio suele ser **1 token**.
* 🇲🇽 **En español:** La misma palabra (especialmente con acentos o conjugaciones) suele dividirse en **2 o 3 tokens**.

**El impacto industrial:** Si vas a automatizar el análisis de miles de logs al día mediante una API, traducir tu *System Prompt* y tu estructura al inglés puede reducir tu consumo de tokens (y tu factura) entre un **20% y un 40%**, además de mejorar la latencia.

---

## 1. La Fórmula del Prompt Industrial (Orquestación)

No "chatees" con la IA, **orquéstala**. Utiliza esta estructura base para garantizar resultados deterministas:

| Bloque (ES) | Bloque (EN) | Objetivo |
| :--- | :--- | :--- |
| **[ROL]** | **[ROLE]** | Establece el nivel de expertise (ej. "Ingeniero Six Sigma", "SRE") |
| **[CONTEXTO]** | **[CONTEXT]** | Provee la información bruta, telemetría, logs o foto del dashboard |
| **[RESTRICCIÓN]** | **[CONSTRAINT]** | Previene alucinaciones, prohíbe suposiciones fuera del dataset |
| **[FORMATO]** | **[FORMAT]** | Exige un output procesable (JSON, Tabla, Árbol de decisión) |

### 📋 Plantilla Base (Para pruebas rápidas)
> **[ROL]:** Actúa como [Rol Técnico].  
> **[CONTEXTO]:** Analiza los siguientes datos correspondientes a [Proceso]: [Datos/Imagen].  
> **[RESTRICCIÓN]:** Basándote estrictamente en los datos adjuntos, identifica [Problema]. No infieras variables no listadas.  
> **[FORMATO]:** Genera una tabla con: 1. Falla, 2. Impacto cuantitativo, 3. Acción correctiva.

### 🚀 Base Template (Recomendada para APIs y Producción)
> **[ROLE]:** Act as a [Technical Role].  
> **[CONTEXT]:** Analyze the following data regarding [Process]: [Data/Image].  
> **[CONSTRAINT]:** Based strictly on the attached data, identify [Problem]. Do not infer unlisted variables.  
> **[FORMAT]:** Generate a table with: 1. Failure, 2. Quantitative impact, 3. Corrective action.

---

## 2. Parámetros de Control (Ajuste Fino)

Para integraciones vía API o configuraciones en herramientas de desarrollador, el entorno industrial requiere precisión, no creatividad:

* **Temperature (0.0 - 0.2):** Minimiza la "imaginación" del modelo. Maximiza la precisión matemática y asegura que la misma entrada genere siempre la misma salida.
* **Top-K (32):** Reduce la variabilidad léxica. Obliga al modelo a utilizar un vocabulario más directo, técnico y estándar.
* **JSON Mode:** Activa la salida estructurada para enviar la respuesta directamente a otras bases de datos sin necesidad de limpiar texto.

---

## 3. Casos de Uso Rápido (Snippets)

### 📦 Logística y Cadena de Suministro
* **ES:** `[ROL] Analista de Logística. [CONTEXTO] El log de la bahía 4 muestra una caída de rendimiento a las 11:00 AM. [RESTRICCIÓN] Usa exclusivamente los tiempos de descarga adjuntos. [FORMATO] Tabla de cuellos de botella por hora.`
* **EN (Optimizado):** `[ROLE] Logistics Analyst. [CONTEXT] The bay 4 log shows a performance drop at 11:00 AM. [CONSTRAINT] Use exclusively the attached unloading times. [FORMAT] Table of bottlenecks per hour.`

### ⚙️ Mantenimiento e Inspección Visual
* **ES:** `[ROL] Inspector de Calidad. [CONTEXTO] En la imagen se observa un corte en la línea de ensamble textil. [RESTRICCIÓN] Enfócate solo en la tensión del hilo. [FORMATO] Diagnóstico corto y acción inmediata en viñetas.`
* **EN (Optimizado):** `[ROLE] Quality Inspector. [CONTEXT] The image shows a cut in the textile assembly line. [CONSTRAINT] Focus strictly on thread tension. [FORMAT] Short diagnosis and immediate action in bullet points.`

---

## 4. Estrategias de Ejecución (Multimodal)

Flujo de trabajo para interactuar con pantallas, tableros o piezas físicas:
1. **Captura:** Toma una fotografía de la anomalía física o el dashboard operativo.
2. **Inyección:** Aplica la Fórmula Industrial en inglés detallando el problema.
3. **Correlación:** Exige a la IA cruzar múltiples variables visuales (ej. Picos de Temperatura vs. Tasa de Rechazo).
4. **Validación:** El personal técnico aprueba el diagnóstico y autoriza la ejecución.

---

## 5. Protocolo de Ética y Seguridad Industrial

La automatización requiere rigor técnico y responsabilidad:

1. **Integridad de Datos (GIGO):** *Garbage In, Garbage Out*. La calidad de la decisión algorítmica es proporcional a la precisión del sensor. Limpie sus datos antes del análisis.
2. **Anonimización Estricta:** Filtre nombres de clientes, IPs internas, y KPIs financieros estratégicos. No ingrese propiedad intelectual en modelos públicos.
3. **Validación Humana (Human-in-the-loop):** La IA es un copiloto, no el piloto al mando. **Nunca** automatice una orden que afecte la seguridad humana, altere maquinaria pesada o impacte la producción sin validación final de un ingeniero.

---

## 6. Siguiente Nivel: Integración CLI

Democratizar el acceso inicia en la interfaz web, pero la escalabilidad ocurre en la terminal.
* **Entornos de Alta Velocidad:** Integre modelos directamente en terminales emuladores como **Warp** o **Ghostty** (ideales para este flujo).
* **Automatización Continua:** Desarrolle scripts en Bash/Python que capturen excepciones del servidor, las envíen a un modelo *Flash* y devuelvan alertas diagnosticadas a su equipo operativo.

---
*Material diseñado para el taller: "El Toolkit de IA que necesitas" — **Build with AI**.*
