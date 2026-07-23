# NutriApp
### Sistema de Soporte a la Decisión Clínica en Nutrición Pediátrica y Hospitalaria

**NutriApp Ecuador** es una plataforma digital (con capacidades *offline*) diseñada para profesionales de la salud y la nutrición en Ecuador. El sistema funciona como una herramienta de apoyo a la decisión clínica, facilitando la evaluación antropométrica, la estimación del gasto energético, el diseño de planes alimentarios basados en la Tabla de Composición de Alimentos del país y la prescripción rápida de nutrición enteral y parenteral en el ámbito hospitalario.

---

## Características Clave

*   **Enfoque 100% Nacional:** Adaptado a las normativas de salud pública de Ecuador, estadísticas epidemiológicas y tablas de composición locales.
*   **Capacidad Offline (Sin Conexión):** Diseñado como una Progressive Web App (PWA) para garantizar su funcionamiento en zonas rurales y centros de salud sin acceso a internet estable.
*   **Decisión Clínica Pediátrica:** Herramientas automatizadas basadas en patrones de crecimiento de la OMS y normativas locales (como los indicadores del programa *"Ecuador Crece Contigo"*).

---

## Módulos del Sistema

### 1. Evaluación Antropométrica y Requerimientos Clínicos (Foco Pediátrico)
Permite ingresar datos básicos del paciente (edad, sexo, peso, talla) para obtener diagnósticos automáticos y estimaciones de requerimientos.
*   **Cálculo de Índices Z-Score (Pediátricos):** Relación Talla/Edad, Peso/Edad, Peso/Talla e IMC/Edad.
*   **Estimación del Gasto Energético:** Fórmulas dinámicas ajustadas por factor de actividad física y factor de estrés térmico o patológico.
*   **Distribución de Macronutrientes y Micronutrientes:** Porcentajes recomendados ajustados automáticamente según la edad y condición fisiopatológica.

### 2. Planificador Alimentario basado en la Tabla de Composición de Alimentos (TCA)
Permite estructurar menús adaptados a los requerimientos calóricos exactos determinados para el paciente.
*   **Carga de Múltiples Tablas de Composición:**
    *   Tablas Ecuatorianas (USFQ, Universidad de Cuenca).
    *   Tablas de Composición de Alimentos de Perú.
    *   Referencias regionales (INCAP - Centroamérica y Sudamérica, y Tablas Mexicanas).
*   **Generador Automático de Menús:** Búsqueda y balanceo de macros y micros de los alimentos de la base de datos para cumplir con los objetivos nutricionales del paciente.
*   **Estimadores por Condiciones de Salud:** Fórmulas específicas para diferentes grupos etarios y estados metabólicos.

### 3. Escáner de Código de Barras con Interpretación Nutricional (Offline)
Una herramienta orientada a la educación alimentaria y la toma de decisiones rápidas en el supermercado o consultorio.
*   **Lectura de Código de Barras:** Identificación de alimentos procesados y suplementos comerciales.
*   **Desglose Nutricional Completo:** Visualización de la etiqueta nutricional, lista de ingredientes y alérgenos.
*   **Clasificación NOVA:** Categorización del nivel de procesamiento del alimento (de no procesado a ultraprocesado).
*   **Alertas Sanitarias y Semáforo Nutricional:** Representación visual del semáforo nutricional de Ecuador (Alto, Medio, Bajo en grasa, azúcar y sal).
*   **Registro Manual:** Permite a los usuarios cargar nuevos productos de forma manual para alimentar la base de datos local si no se encuentran registrados.

### 4. Base Nacional de Suplementos Nutricionales
Centralización de opciones de suplementación clínica y comercial disponibles en el mercado ecuatoriano.
*   **Buscador y Categorizador:** Filtro de suplementos por grupo etario (pediátricos, adultos, gestantes), composición (hiperproteicos, poliméricos, módulos de nutrientes) e indicación clínica.
*   **Dosificación y Equivalencias:** Ayuda al profesional a prescribir la dosis correcta según los requerimientos detectados en la evaluación inicial.

### 5. Cálculo de Nutrición Enteral y Parenteral (Clínica Hospitalaria)
Resuelve la brecha crítica en el cálculo rápido de fórmulas para soporte nutricional especializado en entornos de hospitalización.
*   **Cálculo de Parenteral:** Osmolaridad de la mezcla, aportes hídricos totales, tasas de infusión de glucosa, requerimientos de aminoácidos, lípidos, electrolitos (Sodio, Potasio, Calcio, Magnesio) y oligoelementos.
*   **Cálculo de Enteral:** Selección de fórmulas clínicas de la base de datos, cálculo de velocidad de infusión (ml/h), volumen total y aporte calórico/proteico neto.

### 6. Sistema de Investigación Nutricional y Evaluación Clínica (ABCD)
Un espacio técnico interactivo para el nutricionista.
*   **Repositorio de Guías Clínicas:** Enlaces actualizados a Guías de Práctica Clínica nacionales e internacionales, herramientas de tamizaje validaciones (MST, MNA, MUST, STRONGkids).
*   **Registro de Evaluación Nutricional Completa (ABCD):**
    *   **A (Antropometría):** Pliegues cutáneos, circunferencias, peso, talla.
    *   **B (Bioquímica):** Albúmina, linfocitos, hemoglobina, perfil lipídico, etc.
    *   **C (Clínica):** Signos físicos de desnutrición o deficiencias de micronutrientes.
    *   **D (Dietética):** Recordatorio de 24 horas, frecuencia de consumo.
*   **Diagnóstico Nutricional Integrado:** Algoritmo que asocia los datos ABCD para emitir una sugerencia de diagnóstico nutricional estandarizado (Ej: Desnutrición Aguda Moderada, Obesidad, etc.).

### 7. Observatorio Nutricional Nacional
Una sección analítica de visualización de datos estadísticos sobre salud pública en el país.
*   **Estadísticas de Prevalencia e Incidencia:** Visualización gráfica de las problemáticas de desnutrición crónica infantil, sobrepeso y anemia en Ecuador.
*   **Integración de Datos:** Conglomerado de fuentes oficiales como la ENSANUT (Encuesta Nacional de Salud y Nutrición) e iniciativas como *Ecuador Crece Contigo*.

---

## Arquitectura y Stack Tecnológico Sugerido

Para cumplir con el requerimiento crítico de **trabajo sin conexión (offline)** y una **interfaz premium**, se propone el siguiente stack:

```mermaid
graph TD
    A[Cliente: Progressive Web App] -->|Almacenamiento Local| B[(IndexedDB / SQLite Wasm)]
    A -->|Sincronización cuando hay red| C[Backend API / Servidor]
    C --> D[(Base de Datos Centralizada)]
    B -->|Offline Cache| E[Tablas de Composición, Suplementos e Historial de Pacientes]
```

*   **Frontend:** React (Next.js) o Vue (Nuxt.js) configurado como **Progressive Web App (PWA)** utilizando Service Workers para cachear recursos y datos locales.
*   **Estilos:** CSS Vanilla (o TailwindCSS si se prefiere) enfocado en una interfaz limpia, diseño tipo "Glassmorphism" con transiciones fluidas y modo oscuro nativo para entornos de hospital clínicos.
*   **Almacenamiento Local (Offline):** `IndexedDB` o `SQLite WASM` para guardar de forma segura las tablas de alimentos, la lista de suplementos y las fichas de los pacientes en el dispositivo.
*   **Escáner de Código de Barras:** Librerías JS ligeras basadas en la cámara web (`Html5Qrcode` o `ZXing-js`) optimizadas para dispositivos móviles.

---

## Plan de Desarrollo Propuesto (Roadmap)

### Fase 1: Motor de Cálculo y Diagnóstico Pediátrico
*   Diseño de la base de datos de pacientes (estructuras offline).
*   Implementación de las ecuaciones de gasto energético (Harris-Benedict, Schofield, FAO/OMS).
*   Cálculo de percentiles y desviaciones estándar (Z-Scores) de la OMS para pediatría.

### Fase 2: Módulo Alimentario y Tablas de Composición
*   Carga e indexación de las tablas de composición de alimentos (Ecuador, Perú, INCAP).
*   Módulo de creación de recetas y planificación de menús diarios según las calorías calculadas.
*   Creación de la base de datos nacional de suplementos nutricionales.

### Fase 3: Escaneo de Alimentos y NOVA
*   Implementación del lector de código de barras a través de la cámara.
*   Mapeo de la clasificación NOVA y el semáforo nutricional de Ecuador.
*   Diseño del formulario de carga manual de alimentos no registrados.

### Fase 4: Soporte Clínico Especializado y Estadísticas
*   Desarrollo de las calculadoras de nutrición enteral y parenteral.
*   Módulo de registro ABCD e historial clínico del paciente.
*   Implementación del Observatorio de Nutrición con gráficos analíticos interactivos.
