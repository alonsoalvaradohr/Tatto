# Engineering Visual Atlas | Atlas de ingeniería visual

**Electrónica · Sistemas de control · Física matemática**

**De la ecuación al diagrama, y del diagrama al modelo.**

Colección abierta de dossiers técnicos, láminas vectoriales y modelos computacionales. La teoría, la representación y la simulación se documentan juntas; cada tema dispone de un repositorio profesional independiente y conserva su identidad técnica (`TATTO-01` a `TATTO-10`).

[Explorar catálogo](#catálogo-de-proyectos) · [Ver láminas](#galería-técnica) · [Reproducir](#reproducción)

[Licencia CERN-OHL-S-2.0](./LICENSE) · [Citación](./CITATION.cff)

## Galería técnica

| Espacio de estados · SS-01 | NE555 bipolar · IC-555-01 |
| :---: | :---: |
| [![Diagrama universal de espacio de estados](https://raw.githubusercontent.com/alonsoalvaradohr/state-space-control/6242cf4c50c94e75934684b5a573a2d6bb499d84/figures/tikz/SS-01/ss01_state_space.png)](https://github.com/alonsoalvaradohr/state-space-control/tree/main/figures/tikz/SS-01) | [![Arquitectura funcional NE555](https://raw.githubusercontent.com/alonsoalvaradohr/ne555-timer-architecture/b390f2116a965521c9074a866833be0e9317b95d/figures/tikz/IC-555-01/IC-555-01_NE555_architecture.png)](https://github.com/alonsoalvaradohr/ne555-timer-architecture/tree/main/figures/tikz/IC-555-01) |
| [PDF vectorial](https://github.com/alonsoalvaradohr/state-space-control/blob/main/figures/tikz/SS-01/ss01_state_space.pdf) · [Fuente LaTeX](https://github.com/alonsoalvaradohr/state-space-control/blob/main/figures/tikz/SS-01/ss01_state_space.tex) | [PDF vectorial](https://github.com/alonsoalvaradohr/ne555-timer-architecture/blob/main/figures/tikz/IC-555-01/IC-555-01_NE555_architecture.pdf) · [Fuente LaTeX](https://github.com/alonsoalvaradohr/ne555-timer-architecture/blob/main/figures/tikz/IC-555-01/IC-555-01_NE555_architecture.tex) |
| Sistema LTI continuo genérico, dimensiones y estabilidad. | Arquitectura funcional y modos según hoja técnica de TI. |

Ambas láminas son autónomas: fuente, PDF de una página, vista PNG y notas. La recompilación del 27/12/2026 fue satisfactoria; la extracción del texto del PDF coincidió con el original.

## Catálogo de proyectos

| Referencia | Proyecto | Estado documentado |
| :--- | :--- | :--- |
| 01 | [Fuente de alimentación lineal discreta](./01_circuito_transformador_regulador_lineal/README.md) · [Dossier PDF](./01_circuito_transformador_regulador_lineal/main.pdf) | Referencia publicada |
| 02 | [Temporizador NE555 / LM555](https://github.com/alonsoalvaradohr/ne555-timer-architecture) | Lámina funcional publicada; dossier en revisión |
| 03 | [Circuito de segundo orden RLC](https://github.com/alonsoalvaradohr/rlc-second-order-systems) | Dossier publicado |
| 04 | [Espacio de estados MIMO/SISO](https://github.com/alonsoalvaradohr/state-space-control) | Dossier y lámina publicados; revisión final del dossier pendiente |
| 05 | [Control PID](https://github.com/alonsoalvaradohr/pid-control-architecture) | Dossier publicado; revisión final pendiente |
| 06 | [Ecuaciones covariantes de Maxwell](https://github.com/alonsoalvaradohr/covariant-maxwell-equations) | Dossier publicado; revisión final pendiente |
| 07 | [Demostración de Coriolis](https://github.com/alonsoalvaradohr/coriolis-dynamics) | En desarrollo |
| 08 | [Análisis de Fourier](https://github.com/alonsoalvaradohr/fourier-analysis) | Estructura inicial |
| 09 | [Movimiento armónico simple](https://github.com/alonsoalvaradohr/simple-harmonic-motion) | Estructura inicial |
| 10 | [Ecuaciones de Euler–Lagrange](https://github.com/alonsoalvaradohr/euler-lagrange-mechanics) | Estructura inicial |

Publicado no equivale a certificación integral. El estado detallado y la aprobación de cada dossier se conservan en su repositorio.

## Reproducción

1. Abra o clone el repositorio del tema de interés y revise su README y fuentes.
2. Para una lámina autónoma, entre en su carpeta y ejecute `lualatex -interaction=nonstopmode -halt-on-error archivo.tex`.
3. Para un dossier, compile `main.tex` desde su raíz con LuaLaTeX y consulte los modelos y las instrucciones específicas del tema.
4. Use los scripts de simulación o verificación documentados (Python, MATLAB o SPICE, según corresponda). No sustituya una corrida real por una estimación.

## Arquitectura documental

- `KnowledgeBase/`: fuentes primarias, restricciones y supuestos.
- `preamble/`, `chapters/`, `appendices/`: documento modular y modelos embebidos cuando corresponda.
- `figures/tikz/`: fuentes vectoriales autónomas; `figures/renders/`: vistas de revisión.
- `simulations/`: modelos ejecutables y evidencia numérica.
- `README.md`, `GOAL.md`, `PLAN.md`: alcance, estado, requisitos y verificación.

**Gobernanza:** cada tema conserva sus propios criterios de aceptación, revisiones y evidencia. Consulte los repositorios enlazados en el catálogo.

Los módulos 02–10 mantienen sus historiales propios en GitHub. Los identificadores de trabajo se preservan para la trazabilidad, mientras los nombres públicos describen el tema. No se requiere volver a incluirlos como carpetas versionadas del catálogo.

---
Alonso Alvarado Hernández · Ingeniería, documentación abierta y reproducibilidad.
