# PLAN MAESTRO DEL ECOSISTEMA: PROYECTO TATTO (MONOREPO MULTIPROYECTO)

**Document ID:** `PLAN-TATTO-ECOSYSTEM-2026-001`  
**Classification:** Multi-Project Architectural Blueprint & Phase 1 Reorganization Master Plan  
**Repository Root:** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\`  
**Target Compilation Engine:** LuaLaTeX (LuaHBTeX / TeX Live 2025/2026)  
**Global Standard:** 2026 Multi-Agent Agnostic Standard / ISO 32000-1 (`embedfile`) / CTAN PGF-TikZ & CircuiTikZ

---

## 1. Propósito de la Fase 1 (Reorganización y Andamiaje Multiproyecto)

La **Fase 1** transforma el repositorio `Tatto` de un proyecto individual a un **monorepo ontológicamente ordenado**, aislando el proyecto histórico del transformador/regulador lineal dentro de su propia carpeta de proyecto y generando el andamiaje mínimo estándar para los nuevos proyectos de **Electrónica**, **Sistemas de Control** y **Física Matemática**.

---

## 2. Ontología y Mapa Maestro de Proyectos

| ID | Ruta del Proyecto | Dominio | Alcance Temático Base | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **01** | `01_circuito_transformador_regulador_lineal/` | Electrónica Analógica / Potencia | Fuente de alimentación lineal regulada discreta (transformador, puente rectificador, referencia Zener, amplificador de error BJT, VAS Miller, Darlington y limitador $V_{BE}$). | `MIGRADO / REFERENCIA BASE` |
| **02** | `02_circuito_integrado_lm555/` | Electrónica Analógica-Digital | Circuito integrado temporizador LM555 y sus variantes (arquitectura interna a nivel transistor/comparador/flip-flop SR y modos de operación). | `FASE 1: SCAFFOLDING LISTO` |
| **03** | `03_circuito_segundo_orden_rlc/` | Electrónica / Teoría de Circuitos | Circuito de segundo orden (RLC) y ecuación diferencial canónica de segundo orden (amortiguamiento, respuesta natural/forzada y plano $s$). | `FASE 1: SCAFFOLDING LISTO` |
| **04** | `04_diagrama_espacio_de_estados/` | Ingeniería de Control | Diagrama y formalización de espacio de estados para sistemas de control complejos ($\dot{\mathbf{x}} = \mathbf{A}\mathbf{x} + \mathbf{B}\mathbf{u}$, $\mathbf{y} = \mathbf{C}\mathbf{x} + \mathbf{D}\mathbf{u}$). | `FASE 1: SCAFFOLDING LISTO` |
| **05** | `05_diagrama_control_pid/` | Ingeniería de Control | Diagrama de bloques y dinámica de control PID (acciones P, I, D, anti-windup, filtro derivativo y respuesta transitoria). | `FASE 1: SCAFFOLDING LISTO` |
| **06** | `06_ecuaciones_maxwell_diferencial/` | Física Matemática / Electromagnetismo | Ecuaciones de James Clerk Maxwell en forma diferencial y su reducción en dos ecuaciones fundamentales del electromagnetismo. | `FASE 1: SCAFFOLDING LISTO` |
| **07** | `07_demostracion_coriolis/` | Física Matemática / Mecánica Clásica | Demostración rigurosa de la aceleración y fuerza de Coriolis en marcos de referencia rotatorios. | `FASE 1: SCAFFOLDING LISTO` |
| **08** | `08_demostracion_fourier/` | Física Matemática / Análisis Armónico | Demostración formal del análisis de Fourier (Series y Transformada de Fourier, ortogonalidad y dualidad tiempo-frecuencia). | `FASE 1: SCAFFOLDING LISTO` |
| **09** | `09_movimiento_armonico_simple/` | Física Matemática / Oscilaciones | Movimiento Armónico Simple (MAS): derivación dinámica, solución general, retrato de fase y conservación de energía. | `TIQUETE TATTO-09 ACTIVO` |
| **10** | `10_ecuaciones_euler_lagrange/` | Física Matemática / Mecánica Analítica | Principio de Mínima Acción de Hamilton y Ecuaciones de Euler-Lagrange (sistemas conservativos, fuerzas generalizadas y multiplicadores). | `TIQUETE TATTO-10 ACTIVO` |

---

## 3. Plantilla Estructural Estándar por Proyecto

Todo proyecto alojado en la raíz de `Tatto` sigue la misma arquitectura modular autocontenida:

```text
<XX_nombre_proyecto>/
├── README.md              # Ficha ejecutiva, alcance y mapa de entregables del proyecto
├── GOAL.md                # Meta específica, métricas verificables y restricciones
├── PLAN.md                # Plan táctico de capítulos, figuras y Phase Gates locales
├── KnowledgeBase/         # Fuentes primarias verificadas, índices y referencias
├── preamble/              # Preámbulos modulares LaTeX (packages, estilos TikZ, macros)
├── chapters/              # Capítulos modulares (patrón wrapper + body)
├── appendices/            # Anexos técnicos y embebido ISO 32000-1 (embedfile)
├── figures/
│   └── tikz/              # Figuras vectoriales standalone (CircuiTikZ / TikZ / PGFPlots)
├── simulations/           # Gemelos digitales / verificación simbólica y numérica
│   ├── spice/             # (En proyectos de electrónica)
│   ├── matlab/            # (En proyectos de electrónica, control y física)
│   └── python/            # (En proyectos de control y física matemática)
└── attachments/           # Entregables consolidados y pruebas formales
```

---

## 4. Ciclo de Trabajo Reutilizable (Bucle de 5 Pasos y Compuertas)

Cuando se active cada uno de los proyectos `02` a `09` con sus especificaciones detalladas, se ejecutará de forma determinista el siguiente flujo estándar:

1. **Gate 0 (Investigación & Especificación):** Completar `<proyecto>/GOAL.md`, `<proyecto>/PLAN.md` y poblar `<proyecto>/KnowledgeBase/` con fuentes primarias.
2. **Gate 1 (Preámbulos y Fundamentos):** Crear `preamble/` y la formalización simbólica base.
3. **Gate 2 (Síntesis Gráfica Vectorial):** Construir y compilar en `standalone` los diagramas/esquemáticos en `figures/tikz/` cumpliendo cero colisiones, capas PGF y rigor simbólico.
4. **Gate 3 (Validación Computacional):** Construir y ejecutar los modelos en `simulations/` verificando correspondencia 1:1 con el cuerpo analítico.
5. **Gate 4 (Integración del Dossier & Auditoría Final):** Compilar `<proyecto>/main.tex` en LuaLaTeX con modelos embebidos en `<proyecto>/main.pdf` y obtener `[FINAL_PASS]` del Auditor.

---

## 5. Criterios de Calidad Transversales (Auditoría de Tolerancia Cero)

1. `[FAIL: Hardcoded_Values_Found]` — Valores numéricos arbitrarios incrustados en leyes simbólicas o diagramas canónicos.
2. `[FAIL: Geometry_Or_Collision_Violation]` — Colisiones visuales, superposición de etiquetas o violación de ortogonalidad en diagramas esquemáticos/de bloques.
3. `[FAIL: Layer_Isolation_Violation]` — Instrumentación, cuadrículas o anotaciones auxiliares mezcladas en la capa `main` cuando pertenecen a `background`/`foreground`.
4. `[FAIL: LuaLaTeX_Compilation_Error]` — Errores de compilación o desbordamientos críticos (*overfull hbox* > 5%).
5. `[FAIL: Unverified_Or_Inconsistent_Metrics]` — Discrepancias entre valores reportados en texto/tablas y los resultados reales de `simulations/`.
