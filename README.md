# Engineering Visual Atlas | Atlas de ingeniería visual

**Electrónica · Sistemas de control · Física matemática**

**De la ecuación al diagrama, y del diagrama al modelo.**

Colección abierta de dossiers técnicos, láminas vectoriales y modelos computacionales. La teoría, la representación y la simulación se documentan juntas; cada tema dispone de un repositorio profesional independiente y conserva su identidad técnica (`TATTO-01` a `TATTO-10`).

[Explorar catálogo](#catálogo-de-proyectos) · [Ver láminas](#galería-técnica) · [Reproducir](#reproducción)

[Licencia CERN-OHL-S-2.0](./LICENSE) · [Citación](./CITATION.cff)

## Galería técnica

### Proyecto de referencia: fuente lineal regulada

[![Esquemático maestro original de la fuente lineal regulada](https://raw.githubusercontent.com/alonsoalvaradohr/linear-regulated-power-supply/ce03f10ae5a9d924104e4bfa276603770ba9a68e/docs/visual/master-integrated-system.png)](https://github.com/alonsoalvaradohr/linear-regulated-power-supply)

[Proyecto independiente](https://github.com/alonsoalvaradohr/linear-regulated-power-supply) · [Dossier PDF](https://github.com/alonsoalvaradohr/linear-regulated-power-supply/blob/main/main.pdf) · [Esquema vectorial original](https://github.com/alonsoalvaradohr/linear-regulated-power-supply/blob/main/figures/tikz/master_integrated_system.pdf) · [Respuesta computacional](https://github.com/alonsoalvaradohr/linear-regulated-power-supply/blob/main/simulations/matlab/integrated_system_response.png)


| Espacio de estados · Figura 3.1 del dossier original | NE555 bipolar · IC-555-01 |
| :---: | :---: |
| [![Diagrama universal de espacio de estados](https://raw.githubusercontent.com/alonsoalvaradohr/state-space-control/a2d910cb14e6b3b27352d05f4d92096e209a66d2/docs/visual/main-p18-figure-3-1.png)](https://github.com/alonsoalvaradohr/state-space-control/blob/main/main.pdf) | [![Arquitectura funcional NE555](https://raw.githubusercontent.com/alonsoalvaradohr/ne555-timer-architecture/b390f2116a965521c9074a866833be0e9317b95d/figures/tikz/IC-555-01/IC-555-01_NE555_architecture.png)](https://github.com/alonsoalvaradohr/ne555-timer-architecture/tree/main/figures/tikz/IC-555-01) |
| [PDF vectorial](https://github.com/alonsoalvaradohr/state-space-control/blob/main/figures/tikz/master_state_space_mimo.pdf) · [Fuente LaTeX](https://github.com/alonsoalvaradohr/state-space-control/blob/main/figures/tikz/master_state_space_mimo.tex) | [PDF vectorial](https://github.com/alonsoalvaradohr/ne555-timer-architecture/blob/main/figures/tikz/IC-555-01/IC-555-01_NE555_architecture.pdf) · [Fuente LaTeX](https://github.com/alonsoalvaradohr/ne555-timer-architecture/blob/main/figures/tikz/IC-555-01/IC-555-01_NE555_architecture.tex) |
| Sistema LTI continuo genérico, dimensiones y estabilidad. | Arquitectura funcional y modos según hoja técnica de TI. |

La figura de espacio de estados procede del dossier compilado original (página 18, Figura 3.1); la [validación computacional original](https://github.com/alonsoalvaradohr/state-space-control/blob/main/figures/validation_mimo_plants.png) corresponde a la página 21, Figura 4.1. El NE555 conserva su lámina autónoma y sus fuentes vectoriales.

## Catálogo de proyectos

| Referencia | Proyecto | Estado documentado |
| :--- | :--- | :--- |
| 01 | [Fuente de alimentación lineal discreta](https://github.com/alonsoalvaradohr/linear-regulated-power-supply) · [Dossier PDF](https://github.com/alonsoalvaradohr/linear-regulated-power-supply/blob/main/main.pdf) · [Archivo histórico](./01_circuito_transformador_regulador_lineal/) | Referencia publicada; repositorio independiente |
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

Los diez módulos mantienen repositorios independientes. La carpeta histórica 01 permanece en este Atlas únicamente como referencia al historial original. Los identificadores de trabajo se conservan para la trazabilidad; los nombres públicos describen el tema.

---
Alonso Alvarado Hernández · Ingeniería, documentación abierta y reproducibilidad.
