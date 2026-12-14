# 🌍⚡ Calculadora de Huella de Carbono de IA

> *"La IA que no mide su impacto ambiental no puede llamarse inteligente"* 🌱

[![Deploy Status](https://img.shields.io/badge/deploy-active-brightgreen?style=for-the-badge&logo=github-pages)](https://lizzy0981.github.io/calculadora-huella-carbono-ia/)
[![Methodology](https://img.shields.io/badge/Metodología-Díaz_Familia_2026-purple?style=for-the-badge&logo=academia)](https://lizzy0981.github.io/paper/)
[![R² Score](https://img.shields.io/badge/Correlación-R²%3D0.56-blue?style=for-the-badge&logo=chartdotjs)](https://lizzy0981.github.io/paper/)
[![Models](https://img.shields.io/badge/Modelos_IA-65%2B-orange?style=for-the-badge&logo=openai)](https://github.com/Lizzy0981/calculadora-huella-carbono-ia)
[![Languages](https://img.shields.io/badge/Idiomas-14-success?style=for-the-badge&logo=google-translate)](https://github.com/Lizzy0981/calculadora-huella-carbono-ia)
[![Tabs](https://img.shields.io/badge/Módulos-5_Pestañas-cyan?style=for-the-badge&logo=databricks)](https://lizzy0981.github.io/calculadora-huella-carbono-ia/)
[![License](https://img.shields.io/badge/Licencia-CC_BY--NC_4.0-yellow?style=for-the-badge&logo=creativecommons)](LICENSE)

Herramienta científica interactiva para calcular y analizar el **impacto ambiental completo** de modelos de inteligencia artificial en **5 módulos especializados**: entrenamiento, inferencia, ROI verde, dashboard de tendencias y planificador carbon-aware — cubriendo 5 dimensiones: carbono, energía, agua, residuos electrónicos y minerales críticos.

Basada en la metodología científica original **Díaz Familia (2026)** con correlación estadística **R²=0.56** entre parámetros y emisiones CO₂. Una calculadora capaz de estimar la huella de carbono de **cualquier modelo de IA** en entrenamiento e inferencia — incluso modelos que no existen aún (para estos, una estimación de orden de magnitud).

---

## 📱 Vista Previa de la Aplicación 📱

```
🌿 ┌──────────────────────────────────────────────────────────────────────┐ 🌿
⚡ │   🌍 CALCULADORA DE HUELLA DE CARBONO DE IA — Díaz Familia 2026     │ ⚡
🧠 │                                                                      │ 🧠
🔬 │ [🌫️ Entren.] [⚡ Inferencia] [💰 ROI Verde] [📊 Tendencias NUEVO] [🌤️ Planif.]│ 🔬
📊 │                                                                      │ 📊
🌱 │  🧮 5 Dimensiones Científicas    🤖 65+ Modelos de IA               │ 🌱
💧 │  ⚡ ElectricityMaps Live API      🧠 Estimación Universal             │ 💧
🔮 │  🌍 14 Idiomas · RTL · CJK        🏆 Rating A+ → F                  │ 🔮
📄 │  📄 Exportar PDF · 🔗 Compartir  🔑 ElectricityMaps API             │ 📄
🌈 └──────────────────────────────────────────────────────────────────────┘ 🌈
```

![Calculadora de Huella de Carbono - Interfaz Principal](assets/screenshot-calculadora.svg)

*Interfaz principal con sistema de pestañas: Entrenamiento · Inferencia · ROI Verde · Tendencias · Planificador Verde.*

![Análisis Comparativo - Gráficos Interactivos](assets/screenshot-graficos.svg)

*ROI Calculator con gráfica dual de comparación de emisiones y ahorro acumulado en USD.*

---

## 🔗 Demo en Vivo

**[🚀 lizzy0981.github.io/calculadora-huella-carbono-ia/](https://lizzy0981.github.io/calculadora-huella-carbono-ia/)**

📄 **Paper Científico Base:** [lizzy0981.github.io/paper/](https://lizzy0981.github.io/paper/)

---

## ✨ Características Revolucionarias

### 🗂️ **Sistema de 5 Pestañas — Módulos Especializados**
- 🌫️ **Pestaña Entrenamiento** — calculadora original de impacto de entrenamiento de modelos
- ⚡ **Pestaña Inferencia** — impacto ambiental por consulta individual en producción
- 💰 **Pestaña ROI Verde** — análisis financiero y ambiental de migrar a modelos eficientes
- 📊 **Pestaña Tendencias** — dashboard con evolución del CO₂ por año, empresa y categoría sobre los 65+ modelos
- 🌤️ **Pestaña Planificador Verde** — ranking de regiones por intensidad de carbono y calculadora de ahorro por migración de carga de trabajo
- 🔄 **Navegación instantánea** — cambio de pestaña sin recargar, scroll automático al inicio

### ⚡ **Calculadora de Inferencia — Datos Científicos Reales**
- 🔬 **Mediciones de LLMs verificadas** contra la Tabla 4 de Jegham et al. (arXiv:2505.09598, 2025); los modelos sin medición publicada se marcan como «Estimación aproximada»
- 💬 **4 tipos de consulta** — Texto corto, Texto largo, Imagen, Video
- 📊 **6 métricas simultáneas** — gCO₂/consulta, Wh/consulta, ml agua, día, mes y año
- 📉 **Barra de escala comparativa** vs Google Search (0.3 Wh de referencia)
- 🌍 **Dato clave documentado** — 5 segundos de video IA = 944 Wh = ~3,100× más que una búsqueda
- 🖥️ **20+ modelos con datos de inferencia** — GPT-4o, LLaMA 3.1 8B/405B, SDXL, Sora y más
- ✏️ **Modelo personalizado** — opción "Escribir otro modelo…" estima cualquier modelo desconocido con `smartEstimate()` (estimación de orden de magnitud; error típico ×3 frente a 12 modelos publicados)
- 📄🔗🗑️ **PDF, Compartir y Limpiar** propios — independientes del módulo de Entrenamiento, con nombre de archivo único por modelo

### 💰 **Carbon ROI Calculator — Justifica Decisiones Técnicas**
- 📊 **Comparación visual Modelo A vs Modelo B** con CO₂ de entrenamiento visible en selector
- 💵 **4 KPIs financiero-ambientales** — ton CO₂/año · MWh/año · USD totales · % reducción
- 📈 **Gráfica de doble eje** — barras (CO₂ entrenamiento) + línea (ahorro USD acumulado)
- 🌿 **Equivalencias ambientales** — árboles plantados, vuelos evitados, hogares alimentados
- 📋 **Desglose financiero completo** — por año y por período total de análisis
- 🔢 **Horizonte ajustable** — análisis a 1, 2, 3 o 5 años

### 📊 **Dashboard de Tendencias — Análisis Histórico (NUEVO v1.3)**
- 📈 **Evolución del CO₂ por año** — gráfica de burbujas (Chart.js) con eje Y logarítmico, tamaño de burbuja = e-waste generado
- 🏢 **Huella promedio por empresa** — ranking horizontal de las 12 empresas con menor huella promedio
- 🔍 **Filtros combinables** — por categoría (LLM, Imagen, Video, Audio, Código, Visión) y por empresa
- 🧮 **4 KPIs de panorama general** — modelos analizados, CO₂ promedio, año y empresa más eficientes
- 🏆 **Rankings Top 10** — modelos más eficientes y de mayor huella, con rating A+ → F
- 🗓️ **Campo `year` en los 65+ modelos** — año de lanzamiento (aproximado; algunos son proyecciones) que alimenta el análisis temporal

### 🌤️ **Planificador de Carbono (Carbon-Aware Scheduler) — NUEVO v1.3**
- 🌍 **Ranking de 16 regiones** por intensidad de carbono (IEA 2025), con overlay opcional de datos en vivo vía ElectricityMaps
- 🟢 **Región más limpia destacada** automáticamente en cada actualización
- 🧮 **Calculadora de ahorro potencial** — compara tu región actual vs. la más limpia disponible para una carga de trabajo en kWh
- 🌳 **Equivalencias ambientales** — árboles equivalentes por año según el CO₂ ahorrado
- 💡 **Buenas prácticas de carbon-aware computing** — recomendaciones generales (no un pronóstico horario en tiempo real)

### 📄 **Exportación PDF y Compartir — Disponible en los 3 Módulos de Entrenamiento**
- 📄 **Botón PDF independiente** en Entrenamiento, Inferencia y ROI Verde — cada uno genera su propio reporte con nombre de archivo único
- 📲 **Barra flotante profesional** — aparece automáticamente tras calcular en el módulo de Entrenamiento, con PDF + Compartir
- 🔗 **Web Share API** — comparte directamente desde móvil o copia al portapapeles, con texto contextual según el módulo (CO₂ entrenamiento, Wh/consulta, o ahorro ROI)
- 🖨️ **CSS @media print optimizado** — oculta navegación, formato A4, fondo preservado
- 🗑️ **Botón Limpiar propio** en cada módulo — resetea formulario, resultados y botones de exportación de forma independiente

### 🧠 **Estimación Universal — El Núcleo Científico**
- 🔍 **Calcula CUALQUIER modelo de IA** — incluso los que no existen en la base de datos
- 📐 **Correlación R²=0.56** entre parámetros y emisiones en 27 modelos con CO₂ publicado (Díaz Familia, 2026)
- 🏷️ **Detección automática** de parámetros desde el nombre (`"70B"`, `"405b"`, `"1.5B"`)
- ⚛️ **Arquitecturas MoE** detectadas automáticamente (factor 0.30 vs densa 1.0)
- 🏭 **Empresa detectada** → PUE y factor de carbono por defecto (Google, OpenAI, Meta…)
- 🔬 **Indicador de confianza** — Verificado ✓ / Estimado ~ / Personalizado ✎

### ⚡ **ElectricityMaps API — Datos en Tiempo Real**
- 🌍 **60+ países** con intensidad de carbono en tiempo real
- 🔑 **Key personal en localStorage** — nunca sale de tu navegador
- 🔄 **Fallback en cascada** → Live → Caché 15min → National Grid UK → IEA 2025
- 🟢 **Badge LIVE** verde (datos reales) · **IEA 2025** cuando usa el paper

### 📊 **Análisis de Entrenamiento Completo**
- 🧮 **5 dimensiones** — CO₂ (kg), Energía (kWh), Agua (L), E-Waste (kg), Minerales (kg)
- 🤖 **65+ modelos precargados** con datos verificados + badge 2025 para nuevos
- 📈 **Gráfica comparativa** con Chart.js — tu modelo vs referencias globales
- 🏆 **Rating A+/A/B/C/D/F** con contexto científico explicativo
- 🔄 **6 equivalencias animadas** — autos, vuelos, hogares, árboles, teléfonos, USD
- 📋 **Tabla comparativa** con escala visual proporcional

### 🌍 **Sistema Multiidioma Profesional — 100% Completo**
- 🌐 **14 idiomas completos** — ES, EN, FR, PT, RU, ZH, JA, KO, AR, HE, TR, DE, IT, ID
- ✅ **274/274 claves traducidas** en cada idioma, incluyendo las 5 pestañas (Entrenamiento, Inferencia, ROI Verde, Tendencias, Planificador Verde) y el modal ElectricityMaps
- ↔️ **RTL/LTR automático** — árabe y hebreo con dirección correcta
- 💾 **Persistencia automática** en localStorage
- ⚡ **Cambio instantáneo** sin recargar la página

### 🚀 **Tecnología de Vanguardia**
- 📡 **Modo Offline** — con caché inteligente (`sw.js`): app, Chart.js y fuentes quedan disponibles sin conexión
- 🌱 **Modo Eco** — pausa APIs, reduce animaciones, ahorra energía
- 📱 **Responsive design** — Mobile, Tablet, Desktop, 4K
- 🎨 **Diseño moderno 2026** — título con gradiente animado, cards con barra de color por dimensión
- 🔐 **Privacidad total** — los cálculos se hacen 100% en tu navegador; solo se consulta ipapi.co (recibe tu IP) para detectar el país, y el Modo Eco lo desactiva

---

## 🔬 Metodología Científica

### 📐 **Módulo 1 — Entrenamiento (Díaz Familia, 2026)**
```
CO₂ (kg) = GPUs × Potencia (kW) × Tiempo (h) × PUE × Factor_Emisión
Agua (L)  = Energía (kWh) × 1.8 L/kWh    [Li et al. UC Riverside, 2023]
```

### ⚡ **Módulo 2 — Inferencia (Jegham et al. arXiv:2505.09598, 2025)**
```
CO₂_consulta (g) = Energía (Wh) × Factor_Carbono (kg CO₂/kWh)
Agua_consulta    = Energía (Wh) × WUE (L/kWh)  [ml]

Energía medida por consulta (Wh) — Jegham et al. 2025, Tabla 4 (corta = 100 tokens de entrada / 300 de salida; larga = 10k / 1.5k):
  GPT-4o            corta 0.42   larga 2.88
  GPT-4             corta 1.80   (el paper no evaluó prompts largos)
  GPT-4o mini       corta 0.58   larga 3.10
  o1                corta 2.27   larga 6.18
  Claude 3.5 Sonnet corta 0.97   larga 7.77
  Claude 3.5 Haiku  corta 0.98   larga 8.01
  LLaMA 3 8B        corta 0.108  (sin prompt largo)
  LLaMA 3 70B       corta 0.86   (sin prompt largo)
  LLaMA 3.1 405B    corta 2.23   larga 25.20
  DeepSeek-R1 / V3  corta 2.35 / 0.74   larga 7.41 / 3.70   (alojados en Azure; en el host de DeepSeek: 19.25 / 2.78 Wh)

Referencias de otras fuentes (MIT Technology Review, 2025 — modelos abiertos, no los comerciales de la tabla):
  Imagen (Stable Diffusion 3 Medium): 0.63 Wh   |   Video de 5 s (modelo abierto): 944 Wh
Sin medición publicada (valores aproximados, no citar como datos): Claude 3 Opus, Gemini, Mistral 7B
  Google Search:         0.30 Wh  [referencia de comparación]
```

### 💰 **Módulo 3 — ROI Verde**
```
CO₂_ahorro_año (t) = (kWh_A - kWh_B) × consultas_día × 365 × factor / 1000
kWh_inferencia     ≈ kWh_entrenamiento / (2000h × 1M consultas)  (solo como respaldo; si hay Wh/consulta medidos se usan directamente: kWh_ahorrados = (Wh_A − Wh_B)/1000 × consultas_día × 365)
USD_ahorro         = kWh_ahorrado × precio_electricidad
```

### 🧠 **Motor de Estimación Universal**
```
GPUs estimadas  = paramB^0.78 × 60 × factorArquitectura
Horas estimadas = paramB^0.55 × 85
Factor MoE      = 0.30   (Mixture of Experts / sparse)
Factor Dense    = 1.00   (modelos densos estándar)
Factor Distil   = 0.60   (destilados / cuantizados)
Ajuste Instruct = 1.15   (RLHF / instruction-tuned)
```

### 📚 **Fuentes Científicas Verificadas**
```
📊 IEA               — Energy and AI (2025)
⚡ Jegham et al.     — arXiv:2505.09598 (2025) — Inferencia LLMs medida
💧 Li et al.         — UC Riverside (2023) — arXiv:2304.03271
🔬 Patterson et al.  — Google Brain (2021)
📈 Luccioni et al.   — HuggingFace (2023) — BLOOM audit
⚡ Strubell et al.   — UMass Amherst (2019) — ACL 2019
🌊 de Vries-Gao      — Cell Reports Sustainability (2025)
♻️ Wang et al.       — Nature Computational Science (2024)
```

---

## 🤖 Modelos Incluidos (65+)

### 🧠 **Grandes Modelos de Lenguaje (LLM)**
| Empresa | Modelos |
|---------|---------|
| OpenAI | GPT-4, GPT-4o, GPT-4o mini, GPT-4.5, o1, o3, o3-mini, GPT-3, GPT-2 |
| Anthropic | Claude 3 Opus, Claude 3.5 Sonnet, Claude 3.5 Haiku, Claude Sonnet, Claude Haiku |
| Google | Gemini Ultra, Gemini 2.0 Flash, Gemini 2.0 Ultra, Gemini Pro, PaLM 2, Gemma 2 27B, Gemma 2B, T5-XXL |
| Meta | LLaMA 4 Maverick, LLaMA 4 Scout, LLaMA 3.1 405B, LLaMA 3 70B, LLaMA 3 8B, LLaMA 3.2 3B, LLaMA 2 70B |
| DeepSeek | DeepSeek-R2, DeepSeek-R1, DeepSeek-V3 ✓ |
| Alibaba | Qwen 3 72B, Qwen 2.5 72B, Qwen 2 |
| xAI | Grok-1, Grok-2 |
| Mistral AI | Mistral 3, Mistral 7B, Mixtral 8×7B |
| Microsoft | Phi-4, Phi-3 Mini, Phi-2, GitHub Copilot |
| NVIDIA | Nemotron-70B |
| Otros | Falcon 180B, Falcon 40B, Command R+, Command R, Yi-34B, BERT-Large, StarCoder2 15B |

### 🎨 **Generación de Imágenes y Video**
| Empresa | Modelos |
|---------|---------|
| OpenAI | DALL-E 3, Sora |
| Stability AI | Stable Diffusion, Stable Diffusion XL |
| Black Forest Labs | FLUX.1, FLUX.1 Pro |
| Midjourney | Midjourney |

### 🎵 **Audio y Visión**
| Empresa | Modelos |
|---------|---------|
| OpenAI | Whisper Large v3, CLIP ViT-L/14 |

> ✓ = datos de entrenamiento verificados públicamente

---

## 💥 Datos Destacados

### 🔬 **Entrenamiento — Paper Díaz Familia (2026)**
```
🔴 GPT-4 vs Claude Sonnet:  GPT-4 genera ~100× más CO₂ (1.8M kg vs 18K kg)
🔵 o3 vs o3-mini:           o3 genera ~30× más CO₂ que o3-mini
🟢 DeepSeek-V3:             Entrenamiento completo por ~$5.6M vs $100M+ equivalentes
⚡ Variación geográfica:    Islandia vs Polonia → hasta 90× diferencia en emisiones
⚛️ MoE vs Dense:           Modelos sparse consumen ~70% menos que modelos densos
💧 GPT-3 entrenamiento:     ~700,000 litros de agua dulce evaporada
```

### ⚡ **Inferencia — Jegham et al. (arXiv:2505.09598, 2025)**
```
💬 GPT-4o (texto corto):    0.42 Wh/consulta = 1.4× una búsqueda Google
🖼️ Stable Diffusion 3 Medium (MIT Technology Review, 2025): 0.63 Wh/imagen = 2.1× una búsqueda Google
🎬 Video 5 segundos (modelo de video abierto · MIT Technology Review, 2025): 944 Wh = 3,147× una búsqueda Google
🌍 700M consultas/día GPT:  Equivale a 35,000 hogares de EE.UU. / año
💧 100 palabras de prompt:  ~519 ml de agua evaporada (1 botella)
```

### 🌍 **Escala Global (IEA 2025)**
```
🗑️ E-waste proyección 2030: 1.2–5 millones de toneladas métricas
⚡ Datacenters 2030:        945 TWh/año = demanda eléctrica total de Japón
🌊 Agua IA global 2025:     312–764 billion litros anuales
```

---

## 🛠️ Stack Tecnológico

### 🎯 **Frontend Científico**
```javascript
⚡ HTML5 + CSS3 + JS ES6+    // Sin frameworks — máximo rendimiento y control
📊 Chart.js 4.4.0           // Gráficas comparativas + dual-axis ROI
🌐 i18n propio (data-i18n)  // 14 idiomas · 274 claves · RTL + CJK completo
📱 Mobile-First Responsive  // 320px → 4K soportado
📄 CSS @media print         // Exportación PDF optimizada con nombre de archivo
🎨 CSS Custom Properties    // Design tokens · gradiente animado · cards con color
```

### 🌐 **APIs Integradas**
```bash
⚡ ElectricityMaps API   # Intensidad de carbono real 60+ países (auth-token)
🇬🇧 National Grid UK API # Carbono UK tiempo real (sin key requerida)
🌍 ipapi.co              # Geolocalización automática del usuario (gratuita)
📲 Web Share API         # Compartir nativo en móvil con fallback portapapeles
📡 Service Worker        # Caché offline con `sw.js` (red primero para la app, respaldo en caché)
```

### 🔬 **Motores Científicos**
```python
📐 training_CO2()          # Díaz Familia (2026) — validada R²=0.56
⚡ inference_CO2()          # Jegham et al. (2025) — datos medidos en producción
💰 roi_calculator()         # Comparativa financiero-ambiental entre modelos
🧠 smartEstimate()          # Power law para estimar cualquier modelo por nombre
🏷️ confidence_system()      # Verificado ✓ / Estimado ~ / Personalizado ✎
⚛️ moe_detection()          # Arquitectura sparse detectada por nombre
```

---

## 💡 Cómo Usar

### 🌫️ **Pestaña Entrenamiento — Impacto de Training**
```bash
🔍 Escribe o selecciona el modelo en el buscador (65+ disponibles)
🧠 Si no existe → clic en "🧠 Estimar automáticamente" (orden de magnitud)
⚡ Ajusta GPUs, horas, país y PUE si tienes datos exactos
🧮 Clic en "Calcular Impacto Ambiental"
📊 Revisa 5 dimensiones + rating + equivalencias + comparativa
📄 Exporta PDF o comparte con la barra flotante que aparece automáticamente
```

### ⚡ **Pestaña Inferencia — Impacto por Consulta**
```bash
💬 Selecciona el tipo de consulta (texto corto/largo · imagen · video)
🤖 Elige el modelo de IA
📊 Ingresa el número de consultas diarias en producción
🌍 Ajusta el factor de carbono de tu región
⚡ Clic en "Calcular Impacto por Inferencia"
📉 Revisa gCO₂/consulta · Wh · agua · impacto diario/mensual/anual
```

### 💰 **Pestaña ROI Verde — Análisis Financiero**
```bash
❌ Selecciona el modelo actual (ineficiente)
✅ Selecciona el modelo alternativo (eficiente)
📊 Ingresa consultas/día en producción y precio de electricidad
📅 Define el horizonte de análisis (1–5 años)
💰 Clic en "Calcular ROI Verde"
📈 Revisa KPIs + gráfica dual + desglose financiero + equivalencias ambientales
```

### 🔑 **Activar Datos en Tiempo Real**
```bash
⚡ Clic en "⚡ ElectricityMaps" en la barra superior
🌐 Regístrate gratis en electricitymaps.com → copia tu auth-token
📋 Pégalo en el modal → badge LIVE verde activado
🔄 Fallback automático si la API no responde → IEA 2025
```

---

## 🚀 Deployment Automático

### 📋 **Checklist Pre-Deploy**
- ✅ `index.html` completo y autocontenido — 5 módulos + 14 idiomas + 65+ modelos
- ✅ `assets/` con favicons y screenshots actualizados
- ✅ `.github/workflows/deploy.yml` configurado para GitHub Actions
- ✅ `vercel.json` con headers de seguridad y cache listos
- ✅ `netlify.toml` con redirects y cache configurados
- ✅ `.gitignore` con API keys y archivos temporales excluidos
- ✅ `README.md` con todas las funcionalidades documentadas
- ✅ `LICENSE` CC BY-NC 4.0 con atribución correcta
- ✅ Sin API keys hardcodeadas en el código fuente

### ⚙️ **GitHub Pages — Auto Deploy en ~30s**
```bash
# 1️⃣ Activar una sola vez: Settings → Pages → Source: GitHub Actions

# 2️⃣ Cada push despliega automáticamente
git add .
git commit -m "✨ feat: descripción del cambio"
git push origin main
# → ✅ Deploy automático en ~30 segundos

# ✅ URL activa: https://lizzy0981.github.io/calculadora-huella-carbono-ia/
```

### ▲ **Vercel** · 🟢 **Netlify**
```bash
vercel --prod   # vercel.json configura headers + cache automáticamente
# Netlify: conectar repo GitHub o arrastrar carpeta al dashboard
```

---

## 📁 Estructura del Proyecto

```
📂 calculadora-huella-carbono-ia/
├── 📄 index.html                     # 🧮 App completa autocontenida (5 módulos)
├── 📄 README.md                      # 📖 Documentación completa
├── 📄 LICENSE                        # ⚖️ CC BY-NC 4.0
├── 📄 .gitignore                     # 🚫 API keys y archivos temp excluidos
├── 📄 vercel.json                    # ▲ Config Vercel + headers seguridad
├── 📄 netlify.toml                   # 🟢 Config Netlify + redirects + cache
├── 📄 sw.js                    # 📡 Service Worker (offline)
├── 📄 manifest.json            # 📱 Manifiesto PWA
│
├── 📂 .github/
│   └── 📂 workflows/
│       └── 📄 deploy.yml            # 🚀 Auto-deploy → GitHub Pages
│
└── 📂 assets/
    ├── 📄 favicon.svg / favicon.png # 🌿 Iconos del sitio
    ├── 📄 screenshot-calculadora.*  # 📸 Vista módulo entrenamiento
    └── 📄 screenshot-graficos.*     # 📊 Vista módulo ROI comparativo
```

> 💡 **Archivo único autocontenido** — Todo el motor científico, 5 módulos, 14 idiomas (274 claves cada uno, auditadas al 100%), 65+ modelos, APIs y sistema de PDF/Share en un solo `index.html`. Sin build steps, sin node_modules, sin compilación.

---

## 📊 Métricas de Performance

### ⚡ **Lighthouse Score** *(medido con Lighthouse en Chrome headless, v1.3.5)*
```
📱 Móvil con limitación simulada de red/CPU (la más exigente):
🎯 Performance:      74/100   // FCP 4.4 s; el cuello de botella es Chart.js + fuentes de CDN
♿ Accessibility:    100/100
💡 Best Practices:   96/100   // único aviso: errores de consola por fuentes bloqueadas en el entorno de prueba
🔍 SEO:              100/100

🖥️ Sin limitación de red (red local):
🎯 Performance:      100/100  // FCP 0.6 s · TBT 10 ms · CLS 0
🌐 i18n:             100%     // 14 idiomas · 275/275 claves por idioma
```
> Medición en un entorno aislado (localhost, sin acceso a Google Fonts). Los valores en un dispositivo real dependen de la red; se recomienda repetirla en producción desde DevTools → Lighthouse.

### 📈 **Métricas Técnicas**
```
⚡ Tiempo de carga inicial:   <1.8s
🎯 First Input Delay:         <80ms
📊 Chart.js render:           <200ms
🧠 smartEstimate() cálculo:   <5ms   (instantáneo)
⚡ calculateInference():       <2ms   (instantáneo)
💰 calculateROI() + chart:    <100ms (incluyendo Chart.js)
🌐 Cambio de idioma:          <30ms  (sin recarga)
📄 Exportación PDF:           <500ms (ventana de impresión)
📡 Timeout fallback API:      4-5s   (auto-fallback a IEA 2025)
```

---

## 🔮 Roadmap

### ✅ **Completado — v1.2 · Junio 2026**
- [x] 🧮 Calculadora de entrenamiento — fórmula Díaz Familia (2026) R²=0.56
- [x] 🤖 65+ modelos con datos verificados incluyendo 15 nuevos de 2025
- [x] 🧠 Motor de estimación universal `smartEstimate()` — cualquier modelo por nombre
- [x] ⚡ Calculadora de inferencia — datos reales Jegham et al. (2025)
- [x] 💰 Carbon ROI Calculator — análisis financiero-ambiental con gráfica dual
- [x] 🗂️ Sistema de 3 pestañas profesional (Entrenamiento · Inferencia · ROI Verde)
- [x] 📄 Exportación PDF con nombre del modelo en el archivo
- [x] 🔗 Botón Compartir (Web Share API + fallback portapapeles)
- [x] 📲 Barra flotante PDF/Compartir tras calcular
- [x] ⚡ ElectricityMaps API — 60+ países en tiempo real
- [x] 🌍 11 idiomas completos — 139/139 claves auditadas y verificadas en los 3 módulos originales
- [x] 🐛 Corrección de botones PDF/Compartir/Limpiar en Inferencia y ROI Verde (no funcionaban)
- [x] ✏️ Campo de modelo personalizado en Inferencia con `smartEstimate()` integrado
- [x] 🔍 Auditoría completa de JavaScript — validación de sintaxis y funciones huérfanas
- [x] 🏷️ Sistema de confianza (Verificado / Estimado / Personalizado)
- [x] 🎨 Diseño modernizado 2026 — título animado · cards con barra de color
- [x] 🚀 Auto-deploy GitHub Actions + Vercel + Netlify
- [x] 📱 PWA con Service Worker y modo offline (v1.3.1)

### ✅ **Completado — v1.3.1 · Noviembre 2026**
- 🐛 Inferencia: corregido error de escala ×1000 en gCO₂ y ml de agua por consulta, y en los totales diario/mensual/anual
- 🐛 ROI Verde: corregido error de escala ×1000 en kWh, CO₂ y USD ahorrados
- 🐛 Entrenamiento: el selector de país ya no se sobrescribe con el país detectado por IP
- 🐛 smartEstimate(): detecta arquitecturas AxB (p. ej. Mixtral 8x7B) como MoE con parámetros totales
- ✅ Validación de consultas/día (> 0) en Inferencia y ROI
- 📝 README: fórmulas de inferencia, atribución del dato de video (MIT Technology Review, 2025) y notas de privacidad/offline corregidas
- 📡 Service Worker real (`sw.js`) + `manifest.json` + íconos 192/512 px: modo offline y app instalable (PWA). El SW no cachea ipapi.co ni ElectricityMaps
- ♿ Accesibilidad (v1.3.2): roles ARIA en pestañas con navegación por flechas, etiquetas accesibles en todos los campos (siguen al idioma), enlace «Saltar al contenido», foco visible, botón de idioma operable con teclado y avisos en regiones `aria-live`
- 💰 ROI Verde: usa los Wh medidos por consulta de la pestaña Inferencia cuando ambos modelos los tienen (si no, aproximación desde el entrenamiento) y muestra qué método se usó; el % de reducción sigue el mismo método
- 🎨 Contraste del texto atenuado subido a WCAG AA (≈5.5:1) y región `main` semántica

### ✅ **Completado — v1.3.7 · Diciembre 2026** *(validación con datos publicados)*
- [x] 📊 Se retira «R²=0.89» de `smartEstimate()`: con 12 modelos publicados acierta la energía dentro de ×2 en 7 de 12 casos (error típico ×3); es una estimación de orden de magnitud
- [x] 📐 La estadística del paper pasa a R²=0.56 (27 modelos con CO₂ publicado), con datos y fuentes en el repositorio del paper (`docs/validacion`)
- [x] 🌍 Textos de estimación revisados en los 14 idiomas (traducción automática con DeepL; pendiente de revisión por hablantes nativos)

### ✅ **Completado — v1.3.5 · Diciembre 2026** *(revisión funcional en Chrome)*
- 📈 Tendencias: «Año» y «Empresa con menor CO₂ promedio» ahora exigen al menos 3 modelos, muestran el tamaño de muestra (n) y su etiqueta aclara que el promedio **no se ajusta por tamaño de modelo**
- 🔑 ElectricityMaps: la clave se valida **antes** de guardarse (una clave rechazada con 401 ya no se almacena ni muestra «conectado»); sin red o con límite 429 se guarda y la app usa caché / IEA 2025. Probado con respuestas simuladas (éxito, 401, 429, sin red), no con una clave real; la clave solo se envía a api.electricitymap.org y el service worker no la cachea
- ♿ Botón de idioma: su nombre accesible ahora incluye el idioma visible y el menú queda fuera del botón (axe y Lighthouse sin avisos)
- 🐛 Entrenamiento: si se escribe a mano el nombre exacto de un modelo de la base (p. ej. «GPT-4») y se pulsa Calcular, ya se rellenan sus datos en vez de mostrar «completa todos los campos»
- 🔬 Inferencia: valores contrastados con la Tabla 4 de Jegham et al. (2025). Se corrigieron GPT-4, LLaMA, Claude y DeepSeek (antes eran estimaciones por debajo de lo medido); se quitaron los datos de imagen y video atribuidos por error a GPT-4o/Sora (el paper solo cubre texto) y se citan como referencia de MIT Technology Review (2025)
- 💰 ROI Verde: el ejemplo por defecto pasa a GPT-4 → Claude 3.5 Sonnet (ambos medidos); si el modelo «eficiente» no ahorra energía, se avisa en lugar de mostrar ahorros negativos
- 📱 Móvil: el campo «Factor carbono» de Inferencia ya no desborda la pantalla de 375 px
- ♿ Contraste (WCAG AA) en pestañas, notas metodológicas y etiquetas; el planificador ya no muestra resultados antiguos con 0 kWh
- 🌍 Nuevo mensaje traducido (aviso sin ahorro) en los 14 idiomas — pendiente de revisión por hablantes nativos
- 🏷️ DeepSeek-V3: la fuente de su dato de inferencia pasa a «estimación proporcional» (antes decía «verificado»)
- 🌍 i18n: enlace «Saltar al contenido», mensaje de validación, nota del método de ROI y etiquetas accesibles traducidos a los 14 idiomas (272 claves por idioma; traducciones nuevas pendientes de revisión por hablantes nativos); `aria-expanded` del menú de idioma sincronizado al elegir un idioma o hacer clic fuera

### ✅ **Completado — v1.3.4 · Noviembre 2026**
- 📚 Datos: LLaMA 3 8B/70B (390 y 1.900 tCO₂eq, fichas de Meta), LLaMA 2 70B (291,4 t, ficha de Meta), GPT-3 (552 t, Patterson et al. 2021), T5 (46,7 t, Patterson et al.) y Stable Diffusion (11.250 kg, ficha del modelo) ahora usan la cifra publicada; antes diferían entre 4× y 50×
- 🏷️ «Verificado» solo se muestra en esos 6 modelos; los demás pasan a «Estimado» hasta contrastarlos con una fuente publicada
- 📊 Tendencias: «más eficiente» pasa a «menor CO₂ promedio/absoluto» (no normaliza por tamaño de modelo)
- ♿ Escape cierra el menú de idioma; las barras informativas son regiones etiquetadas (axe: 0 violaciones propias de la página)
- 🔗 Compartir: el mensaje de Entrenamiento ahora incluye el valor de CO₂ (antes mostraba «—»); el de ROI ya no repite la unidad
- ⚡ ElectricityMaps: la clave se valida al guardarla (si la API responde 401 se descarta y se avisa); antes mostraba «Live ✓» con cualquier clave
- 🌍 i18n: 274 claves por idioma (se añadieron avisos de validación); revisión automática de estructura sin faltantes ni marcadores rotos, pero sin revisión de hablantes nativos

### ✅ **Completado — v1.3.3 · Noviembre 2026**
- 📱 Móvil: las pestañas se desplazan horizontalmente sin desbordar la página (probado a 390 px), con áreas táctiles de 44 px
- 🏷️ Interfaz: eliminado el icono duplicado en las pestañas Entrenamiento/Inferencia/ROI Verde y en el botón «Exportar PDF»
- 🛡️ Entrenamiento: valida que el costo de energía no sea negativo y que el PUE esté entre 1.0 y 3.0 (mensajes en los 14 idiomas; traducciones nuevas pendientes de revisión por hablantes nativos)
- 🌍 i18n: el aviso de «Exportar PDF» de Entrenamiento ahora sigue el idioma elegido

### ✅ **Completado — v1.3 · Agosto 2026**
- [x] 📊 **Dashboard de Tendencias** — nueva pestaña con evolución del CO₂ por año (gráfica de burbujas logarítmica), huella promedio por empresa, filtros por categoría/empresa y rankings Top 10
- [x] 🗓️ **Campo `year`** añadido a los 65+ modelos de `MODELS_DB` (año de lanzamiento aproximado) para habilitar el análisis temporal
- [x] 🌤️ **Carbon-Aware Scheduler** — nueva pestaña con ranking de 16 regiones por intensidad de carbono, overlay de datos en vivo (ElectricityMaps) y calculadora de ahorro potencial por migración de carga de trabajo
- [x] 🌍 **3 idiomas nuevos** — Alemán (DE), Italiano (IT) e Indonesio (ID), sumando 14 idiomas completos
- [x] ✅ **274/274 claves traducidas** en cada uno de los 14 idiomas, incluyendo las 5 pestañas
- [x] 🛡️ **Robustez ante fallos de Chart.js** — si la CDN de gráficas no carga, el Dashboard de Tendencias sigue mostrando KPIs y tablas en vez de romperse por completo

### 🔜 **Próximas Versiones**
- [ ] 🔗 **API pública REST** — para integrar la calculadora en proyectos externos
- [ ] 🗄️ **Base de datos expandida** — 200+ modelos con datos verificados

---

## 🔒 Seguridad y Privacidad

### 🛡️ **Arquitectura Privacy-First**
```javascript
🔐 Procesamiento 100% local   // Ningún cálculo sale del navegador
🔑 API key en localStorage    // Nunca transmitida a ningún servidor
🚫 Sin cookies de tracking    // Cero seguimiento de usuarios
✅ HTTPS automático           // GitHub Pages + Vercel + Netlify
🛡️ Security headers           // CSP + X-Frame + XSS-Protection
📡 Service Worker             // Caché offline con `sw.js` (red primero para la app, respaldo en caché)
📄 PDF generado localmente    // window.print() — sin servidor externo
```

---

## 📄 Licencia

**CC BY-NC 4.0** — Puedes usar, compartir y adaptar este trabajo sin fines comerciales, siempre que cites la fuente:

> Díaz Familia, E. (2026). *Calculadora de Huella de Carbono en Modelos de IA (v1.3.1)*.
> Metodología Díaz Familia (2026) — Correlación R²=0.56. Datos de inferencia: Jegham et al. (2025).
> Investigación Independiente. Santo Domingo Este, República Dominicana.
> https://lizzy0981.github.io/calculadora-huella-carbono-ia/

---

## 👩‍💻 Desarrollado por

**🌿 Elizabeth Díaz Familia** — *Sustainable AI Scientist · AI Data Scientist · Sustainable Intelligence & BI*

### 🔗 **Conecta Conmigo**
- 🌐 **Portfolio**: [lizzy0981.github.io](https://lizzy0981.github.io)
- 💼 **LinkedIn**: [linkedin.com/in/eli-familia/](https://linkedin.com/in/eli-familia/)
- 🐱 **GitHub**: [github.com/Lizzy0981](https://github.com/Lizzy0981)
- 🐦 **Twitter**: [twitter.com/Lizzyfamilia](https://twitter.com/Lizzyfamilia)
- 📧 **Email**: lizzyfamilia@gmail.com

### 💼 **Especialidades**
```python
🌱 Sustainable AI          # Metodología CO₂, Green Computing, AI Impact
📊 Data Science            # Python, ML, scikit-learn, TensorFlow, APIs
💼 Business Intelligence   # Dashboards interactivos, análisis predictivo
💰 Financial Risk AI       # Modelos de riesgo, predicciones financieras, ROI
☁️ Cloud Computing         # OCI (certificada), APIs, deployment automático
📝 Scientific Research     # Papers científicos, metodología validada, R²=0.56
🌍 Multilingual Systems    # 14 idiomas, RTL/LTR, CJK, 274 claves i18n
```

---

## 🙏 Agradecimientos

### 🔬 **Investigación Científica Base**
- ⚡ **Jegham et al.** (arXiv:2505.09598, 2025) — Primera cuantificación sistemática del impacto de inferencia de LLMs en producción
- 📚 **Strubell et al.** (UMass Amherst, 2019) — La alarma inicial sobre costos energéticos en IA
- 📊 **Patterson et al.** (Google Brain, 2021) — Profundización metodológica y factor geográfico
- 💧 **Li et al.** (UC Riverside, 2023) — Primera cuantificación de la crisis hídrica en IA
- ♻️ **Wang et al.** (Nature Comp. Sci., 2024) — E-waste y proyecciones 2030
- ⚡ **IEA** (2025) — Datos oficiales de intensidad de carbono por región (16 regiones)
- 🌊 **de Vries-Gao** (Cell Reports Sustainability, 2025) — Water footprint de IA

### 🛠️ **Tecnologías Open Source**
- 📊 **Chart.js Community** — Por las visualizaciones interactivas incluyendo gráfica dual ROI
- ⚡ **ElectricityMaps** — Por democratizar datos de carbono en tiempo real
- 🏛️ **National Grid ESO** — Por la API de carbono UK sin costo
- 🌍 **ipapi.co** — Por la geolocalización gratuita

---

## 🚀 Call to Action

### 🎯 **Tres herramientas en una — Todo lo que necesitas para medir el impacto de la IA**
```bash
🌫️ ENTRENAMIENTO: Calcula la huella de CUALQUIER modelo — incluso sin existir aún
⚡ INFERENCIA:    Mide el costo ambiental real de cada consulta en producción
💰 ROI VERDE:     Justifica el cambio a modelos eficientes con datos económicos reales
🌍 Disponible en 14 idiomas — accesible para el mundo entero
📚 Cita el paper científico y esta herramienta en tus publicaciones
```

### 🌟 **¡Contribuye al Futuro Sostenible de la IA!**
- ⭐ **Dale Star** si esta herramienta fue útil para tu investigación o trabajo
- 🔄 **Fork** y adapta para tus proyectos científicos y técnicos
- 🐛 **Reporta Issues** para mejorar la metodología, los datos y los modelos
- 📢 **Comparte** con tu comunidad científica y técnica
- 📚 **Cita el paper y la herramienta** en publicaciones académicas

---

> ### 💎 *"Medir es el primer paso para mejorar. Un impacto ambiental no medido es un impacto que la sociedad asume en silencio. La ciencia tiene la responsabilidad de romper ese silencio."*
> **— Elizabeth Díaz Familia, Sustainable AI Scientist · AI Data Scientist · Sustainable Intelligence & BI (2026)**

**🌿 Made with 💚, ☕, and rigorous scientific methodology for a more sustainable AI ecosystem** 🌍

---

```
🌿 ┌──────────────────────────────────────────────────────────────────┐ 🌿
⚡ │              🔬 SCIENTIFICALLY VALIDATED — R²=0.56 🔬            │ ⚡
🧠 │         🌫️ TRAINING · ⚡ INFERENCE · 💰 ROI · 📊 TRENDS · 🌤️ SCHEDULER — 5 MODULES   │ 🧠
📄 │              📄 PDF EXPORT · 🔗 SHARE · 📲 FLOATING BAR          │ 📄
📊 │           🌍 GLOBALLY ACCESSIBLE — 14 LANGUAGES · 274 KEYS       │ 📊
🌱 │        ⚡ REAL-TIME DATA — ELECTRICITYMAPS API · 60+ COUNTRIES    │ 🌱
💧 │     🤖 UNIVERSAL ESTIMATION — ANY AI MODEL — smartEstimate()     │ 💧
🔮 │  🚀 AUTO-DEPLOY — GITHUB PAGES · VERCEL · NETLIFY — ~30 SECONDS  │ 🔮
🌈 │      💚 BUILT WITH LOVE FOR A SUSTAINABLE AI FUTURE 💚           │ 🌈
✨ └──────────────────────────────────────────────────────────────────┘ ✨
```
