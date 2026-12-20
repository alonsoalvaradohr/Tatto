# PROYECTO TATTO — Monorepo de Dossiers Técnicos, Síntesis Vectorial y Validación Formal

**Ecosistema Multiproyecto en LuaLaTeX / TikZ / CircuiTikZ / PGFPlots y Gemelos Digitales**

---

## 1. Propósito del Repositorio

`Tatto` es un monorepo de ingeniería documental y visualización técnico-matemática construido bajo el **Estándar Multi-Agente 2026**. Su objetivo es producir, para cada tema de electrónica, sistemas de control o física matemática, un **dossier modular, riguroso, paramétricamente agnóstico y computacionalmente reproducible** (`main.pdf`) que integre:

1. **Formalización analítica simbólica** en LaTeX modular compilado vía **LuaLaTeX**.
2. **Síntesis gráfica vectorial determinista** en `TikZ` / `CircuiTikZ` / `PGFPlots` (figuras `standalone`, geometría limpia sin colisiones y separación explícita en capas PGF).
3. **Validación cruzada mediante gemelos digitales o verificación simbólica/numérica** (SPICE, MATLAB/Simscape o Python/SymPy/SciPy según el dominio).
4. **Empaquetado reproducible ISO 32000-1** (`embedfile`) para incrustar los modelos ejecutables dentro del propio PDF.

---

## 2. Catálogo Ontológico de Proyectos

### Electrónica y Teoría de Circuitos
| # | Carpeta | Proyecto | Estado |
| :--- | :--- | :--- | :--- |
| `01` | [`01_circuito_transformador_regulador_lineal/`](./01_circuito_transformador_regulador_lineal/README.md) | Fuente de Alimentación Lineal Regulada Discreta (Transformador, Rectificador y Regulador BJT End-to-End) | Migrado (proyecto base de referencia) |
| `02` | [`02_circuito_integrado_lm555/`](./02_circuito_integrado_lm555/README.md) | Circuito Integrado Temporizador LM555 y variantes 555 | Estructura mínima creada (pendiente de especificación) |
| `03` | [`03_circuito_segundo_orden_rlc/`](./03_circuito_segundo_orden_rlc/README.md) | Circuito de Segundo Orden y Ecuación Diferencial de Segundo Orden (RLC) | Estructura mínima creada (pendiente de especificación) |

### Ingeniería de Control
| # | Carpeta | Proyecto | Estado |
| :--- | :--- | :--- | :--- |
| `04` | [`04_diagrama_espacio_de_estados/`](./04_diagrama_espacio_de_estados/README.md) | Diagrama de Espacio de Estados para Sistemas de Control Complejos | Estructura mínima creada (pendiente de especificación) |
| `05` | [`05_diagrama_control_pid/`](./05_diagrama_control_pid/README.md) | Diagrama y Arquitectura de Control PID | Estructura mínima creada (pendiente de especificación) |

### Física Matemática, Electromagnetismo y Mecánica Clásica
| # | Carpeta | Proyecto | Estado |
| :--- | :--- | :--- | :--- |
| `06` | [`06_ecuaciones_maxwell_diferencial/`](./06_ecuaciones_maxwell_diferencial/README.md) | Ecuaciones de James Clerk Maxwell en Forma Diferencial (Reducción en Dos Ecuaciones) | Estructura mínima creada (pendiente de especificación) |
| `07` | [`07_demostracion_coriolis/`](./07_demostracion_coriolis/README.md) | Demostración de la Aceleración y Fuerza de Coriolis | Estructura mínima creada (pendiente de especificación) |
| `08` | [`08_demostracion_fourier/`](./08_demostracion_fourier/README.md) | Demostración de Análisis de Fourier (Series y Transformada) | Estructura mínima creada (pendiente de especificación) |
| `09` | [`09_movimiento_armonico_simple/`](./09_movimiento_armonico_simple/README.md) | Movimiento Armónico Simple (MAS) | Tiquete [`TATTO-09`](./tickets/TATTO-09.md) (`alonsoalvaradohr/tatto-09-movimiento-armonico-simple`) |
| `10` | [`10_ecuaciones_euler_lagrange/`](./10_ecuaciones_euler_lagrange/README.md) | Ecuaciones de Euler-Lagrange y Mecánica Analítica | Tiquete [`TATTO-10`](./tickets/TATTO-10.md) (`alonsoalvaradohr/tatto-10-ecuaciones-euler-lagrange`) |

Ver índice consolidado de tiquetes BRÚJULA v4.0 y prompts de arranque en [`tickets/INDEX_TIQUETES_Y_PROMPTS.md`](./tickets/INDEX_TIQUETES_Y_PROMPTS.md).

---

## 3. Gobernanza Raíz (Agnóstica)

- [`GOAL.md`](./GOAL.md): Meta estratégica, criterios verificables de aceptación y restricciones del monorepo.
- [`AGENTS.md`](./AGENTS.md): Roles multiagente (Orquestador, Roadmapper, Researcher, Technical & Visual Architect, Auditor) y reglas de sandbox.
- [`PLAN.md`](./PLAN.md): Mapa maestro de proyectos, estructura estándar y ciclo de compuertas (*Phase Gates*).
- [`.clinerules`](./.clinerules): Reglas operativas de rigor geométrico, capas PGF y estándares por dominio.

---

## 4. Estructura Estándar de Cada Proyecto

Cada carpeta numerada (`01_*` a `09_*`) es autocontenida y sigue la misma taxonomía:

```text
<XX_proyecto>/
├── README.md        # Alcance, estado y guía rápida del proyecto
├── GOAL.md          # Metas verificables y restricciones específicas
├── PLAN.md          # Plan táctico de fases, capítulos y compuertas
├── KnowledgeBase/   # Fuentes primarias y referencias catalogadas
├── preamble/        # Preámbulos modulares LaTeX (paquetes, estilos, macros)
├── chapters/        # Capítulos del dossier (patrón wrapper + body)
├── appendices/      # Apéndices y embebido ISO 32000-1
├── figures/tikz/    # Gráficos y esquemáticos vectoriales standalone
├── simulations/     # Gemelos digitales / verificación simbólica y numérica
└── attachments/     # Entregables consolidados y demostraciones formales
```
