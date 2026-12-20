# TIQUETE BRÚJULA v4.0: `TATTO-06` — Ecuaciones de Maxwell en Formulación Covariante (Dos Ecuaciones Tensoriales)

| Campo | Valor |
| :--- | :--- |
| **ID de Tiquete** | `TATTO-06` |
| **Proyecto** | `06_ecuaciones_maxwell_diferencial` |
| **Dominio** | Física Matemática / Electromagnetismo Relativista |
| **Repositorio Local** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\06_ecuaciones_maxwell_diferencial` |
| **Repositorio GitHub** | `https://github.com/alonsoalvaradohr/tatto-06-ecuaciones-maxwell` |
| **Referencia Canónica** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`) |
| **Hard-Harness** | BRÚJULA v4.0 (`S0..S8`, auditoría adversarial `S5` obligatoria, gate HITL `S7`) |

---

## 1. Objetivo y Filosofía (Análogo al Proyecto 01)
Crear un dossier científico-técnico completo, autocontenido, paramétricamente agnóstico y reproducible en **LuaLaTeX** (`main.pdf`), respaldado por fuentes primarias (`KnowledgeBase/`), una figura maestra vectorial determinista (`figures/tikz/`) y scripts ejecutables de verificación simbólica/numérica (`simulations/`) embebidos dentro del propio PDF mediante **ISO 32000-1 (`embedfile`)**.

---

## 2. Cuerpo Analítico y Ecuaciones Objetivo (100% Agnósticas)
- Ecuación Inhomogénea (Gauss eléctrica + Ampère-Maxwell): $\partial_\alpha F^{\alpha\beta} = \mu_0 J^\beta$ (documentando explícitamente la consistencia de índice contravariante $J^\beta$ respecto a la imagen de referencia `KnowledgeBase/maxwell_target_equations_reference.png` que muestra $J_\beta$).
- Ecuación Homogénea / Identidad de Bianchi (Faraday + Gauss magnética): $\partial_\alpha \left(\frac{1}{2}\epsilon^{\alpha\beta\gamma\delta} F_{\gamma\delta}\right) = \partial_\alpha \tilde{F}^{\alpha\beta} = 0$.
- Definición del tensor electromagnético $F_{\mu\nu} = \partial_\mu A_\nu - \partial_\nu A_\mu$, representación matricial explícita de $F^{\alpha\beta}$ y $\tilde{F}^{\alpha\beta}$ en términos de $(\mathbf{E}/c, \mathbf{B})$ bajo métrica $\eta_{\mu\nu} = \mathrm{diag}(+,-,-,-)$ (y puente a $(-,+,+,+)$).
- Demostración algebraica paso a paso de la recuperación exacta de las 4 ecuaciones vectoriales clásicas de Maxwell ($\beta=0$ y $\beta=i\in\{1,2,3\}$), ecuación de continuidad $\partial_\beta J^\beta = 0$, ecuación de onda $\Box A^\beta = \mu_0 J^\beta$ en calibre de Lorenz e invariantes de Lorentz $F_{\alpha\beta}F^{\alpha\beta}$ y $F_{\alpha\beta}\tilde{F}^{\alpha\beta}$.

---

## 3. Especificación de la Figura / Diagrama Maestro Agnóstico
INVESTIGACIÓN OBLIGATORIA DE DISEÑO GRÁFICO (Fase S2/S3): investigar en literatura de geometría diferencial y electromagnetismo relativista (MTW *Gravitation* / Penrose / Hehl-Obukhov / diagramas de espacio-tiempo y 2-formas) cuál es la **mejor representación gráfica/pictórica unificada, agnóstica y fidedigna** de estas dos ecuaciones en **una sola figura maestra `standalone` en TikZ/PGFPlots** (monocromática, cero colisiones, capas PGF). Debe integrar de forma visualmente cristalina: la estructura espacio-temporal de Minkowski (cono de luz + hipersuperficie $\Sigma$), el acoplamiento entre el tensor $F^{\alpha\beta}$ (y su dual $\tilde{F}^{\alpha\beta}$), la cuadrifuente $J^\beta = (c\rho, \mathbf{J})$, el mapeo exacto hacia las 4 leyes clásicas ($\nabla\cdot\mathbf{E}$, $\nabla\times\mathbf{B}$, $\nabla\times\mathbf{E}$, $\nabla\cdot\mathbf{B}$) y las dos ecuaciones covariantes destacadas.

---

## 4. Gemelos Digitales y Pruebas de Agnosticismo Paramétrico
Verificación simbólica y numérica en `simulations/python/` (Python + SymPy tensorial 4x4 + NumPy) y `simulations/matlab/` (MATLAB `.m`): construir simbólicamente $F^{\alpha\beta}$, $F_{\gamma\delta}$, $\epsilon^{\alpha\beta\gamma\delta}$ y $\tilde{F}^{\alpha\beta}$, verificar computacionalmente con residuo exactamente nulo que las 2 ecuaciones covariantes producen las 4 ecuaciones de Maxwell clásicas, verificar $\partial_\beta J^\beta \equiv 0$, invariancia bajo boost de Lorentz $\Lambda^\mu{}_\nu$ y propagación numérica de una onda plana electromagnética agnóstica.

---

## 5. Fuentes Primarias Iniciales Recomendadas (`KnowledgeBase/`)
- Imagen de referencia del usuario: `KnowledgeBase/maxwell_target_equations_reference.png`
- Jackson, J. D. — *Classical Electrodynamics* (Cap. 11: Formulación covariante del electromagnetismo)
- Landau & Lifshitz — *The Classical Theory of Fields* (Vol. 2)
- Misner, Thorne & Wheeler — *Gravitation* (geometría de 2-formas electromagnéticas y representaciones pictóricas)

---

## 6. Criterios de Aceptación (Gate `S7` HITL)
1. `KnowledgeBase/` poblado con catálogo de fuentes verificadas y notas técnicas.
2. `figures/tikz/` compila en modo `standalone` bajo LuaLaTeX con 0 colisiones visuales (inspección visual del PDF/PNG renderizado) y capas PGF separadas.
3. Scripts en `simulations/` se ejecutan sin errores y prueban agnosticismo paramétrico bajo múltiples juegos de parámetros; las métricas en tablas de `main.pdf` coinciden 1:1 con salidas reales.
4. `main.tex` compila limpiamente en LuaLaTeX a `main.pdf` con artefactos embebidos (`embedfile`), *overfull/underfull* < 5% y cero archivos temporales residuales.
5. Ciclo BRÚJULA `S0..S7` cumplido (incluyendo auditoría adversarial `S5`), listo para aprobación humana `bf approve TATTO-06` y `S8` commit + push a `https://github.com/alonsoalvaradohr/tatto-06-ecuaciones-maxwell`.

---

## 7. Comando de Registro BRÚJULA v4.0 (`bf start`)
```powershell
E:\alons\Downloads\JardinZen_Digital\bf.cmd start --ticket TATTO-06 --kind BEHAVIORAL_CODE --repo "E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\06_ecuaciones_maxwell_diferencial" --observed "Andamiaje inicial en 06_ecuaciones_maxwell_diferencial; 0 capitulos, 0 figuras standalone, 0 simulaciones ejecutadas y sin main.pdf compilado." --desired "Dossier tecnico autocontenido TATTO-06 (Maxwell Covariante (2 Ec.)) compilado en LuaLaTeX (main.pdf) con KnowledgeBase verificada, demostracion simbolica agnostica, figura maestra vectorial standalone sin colisiones, simulaciones ejecutadas y embebidas ISO 32000-1." --allow "GOAL.md" "PLAN.md" "README.md" "TICKET.md" "main.tex" "KnowledgeBase/" "preamble/" "chapters/" "appendices/" "figures/" "simulations/" "attachments/" --test-cmd "lualatex --interaction=nonstopmode main.tex"
```

---

## 8. Prompt de Arranque para Chat Independiente
```text
Actúa bajo el Hard-Harness **BRÚJULA v4.0** (lee obligatoriamente `C:\Users\alons\.gemini\config\skills\brujula-local-agent\SKILL.md` antes de ejecutar cualquier herramienta de escritura) para ejecutar de principio a fin el tiquete **TATTO-06**: **Ecuaciones de Maxwell en Formulación Covariante (Dos Ecuaciones Tensoriales)**.

### Contexto y Repositorio Exclusivo
- **Repositorio local (tu único sandbox de escritura):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\06_ecuaciones_maxwell_diferencial`
- **Repositorio GitHub propio:** `https://github.com/alonsoalvaradohr/tatto-06-ecuaciones-maxwell`
- **Tiquete completo en disco:** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\06_ecuaciones_maxwell_diferencial\TICKET.md` (léelo primero junto con `GOAL.md`, `PLAN.md` y `AGENTS.md`).
- **Referencia arquitectónica canónica (SOLO LECTURA):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`, `figures/tikz/master_integrated_system.tex`). Replicar exactamente esta filosofía, nivel de rigor, modularidad LuaLaTeX, estética monocromática vectorial, validación cruzada y embebido ISO 32000-1.

### Meta del Dossier (TATTO-06)
Construir un dossier técnico-científico autocontenido (`main.tex` -> `main.pdf` en LuaLaTeX) completamente análogo al Proyecto 01:
1. **Base de Conocimiento (`KnowledgeBase/`):** Investigar y catalogar fuentes primarias autoritativas del tema (`CATALOG_PRIMARY_SOURCES.md` + notas técnicas de síntesis).
2. **Formalización Matemática Agnóstica (`chapters/`):** Demostrar rigurosamente, justificar e interpretar:
   - Ecuación Inhomogénea (Gauss eléctrica + Ampère-Maxwell): $\partial_\alpha F^{\alpha\beta} = \mu_0 J^\beta$ (documentando explícitamente la consistencia de índice contravariante $J^\beta$ respecto a la imagen de referencia `KnowledgeBase/maxwell_target_equations_reference.png` que muestra $J_\beta$).
   - Ecuación Homogénea / Identidad de Bianchi (Faraday + Gauss magnética): $\partial_\alpha \left(\frac{1}{2}\epsilon^{\alpha\beta\gamma\delta} F_{\gamma\delta}\right) = \partial_\alpha \tilde{F}^{\alpha\beta} = 0$.
   - Definición del tensor electromagnético $F_{\mu\nu} = \partial_\mu A_\nu - \partial_\nu A_\mu$, representación matricial explícita de $F^{\alpha\beta}$ y $\tilde{F}^{\alpha\beta}$ en términos de $(\mathbf{E}/c, \mathbf{B})$ bajo métrica $\eta_{\mu\nu} = \mathrm{diag}(+,-,-,-)$ (y puente a $(-,+,+,+)$).
   - Demostración algebraica paso a paso de la recuperación exacta de las 4 ecuaciones vectoriales clásicas de Maxwell ($\beta=0$ y $\beta=i\in\{1,2,3\}$), ecuación de continuidad $\partial_\beta J^\beta = 0$, ecuación de onda $\Box A^\beta = \mu_0 J^\beta$ en calibre de Lorenz e invariantes de Lorentz $F_{\alpha\beta}F^{\alpha\beta}$ y $F_{\alpha\beta}\tilde{F}^{\alpha\beta}$.
3. **Figura / Diagrama Maestro Agnóstico (`figures/tikz/`):** INVESTIGACIÓN OBLIGATORIA DE DISEÑO GRÁFICO (Fase S2/S3): investigar en literatura de geometría diferencial y electromagnetismo relativista (MTW *Gravitation* / Penrose / Hehl-Obukhov / diagramas de espacio-tiempo y 2-formas) cuál es la **mejor representación gráfica/pictórica unificada, agnóstica y fidedigna** de estas dos ecuaciones en **una sola figura maestra `standalone` en TikZ/PGFPlots** (monocromática, cero colisiones, capas PGF). Debe integrar de forma visualmente cristalina: la estructura espacio-temporal de Minkowski (cono de luz + hipersuperficie $\Sigma$), el acoplamiento entre el tensor $F^{\alpha\beta}$ (y su dual $\tilde{F}^{\alpha\beta}$), la cuadrifuente $J^\beta = (c\rho, \mathbf{J})$, el mapeo exacto hacia las 4 leyes clásicas ($\nabla\cdot\mathbf{E}$, $\nabla\times\mathbf{B}$, $\nabla\times\mathbf{E}$, $\nabla\cdot\mathbf{B}$) y las dos ecuaciones covariantes destacadas.
4. **Gemelos Digitales y Pruebas Paramétricas (`simulations/`):** Verificación simbólica y numérica en `simulations/python/` (Python + SymPy tensorial 4x4 + NumPy) y `simulations/matlab/` (MATLAB `.m`): construir simbólicamente $F^{\alpha\beta}$, $F_{\gamma\delta}$, $\epsilon^{\alpha\beta\gamma\delta}$ y $\tilde{F}^{\alpha\beta}$, verificar computacionalmente con residuo exactamente nulo que las 2 ecuaciones covariantes producen las 4 ecuaciones de Maxwell clásicas, verificar $\partial_\beta J^\beta \equiv 0$, invariancia bajo boost de Lorentz $\Lambda^\mu{}_\nu$ y propagación numérica de una onda plana electromagnética agnóstica. Todas las tablas/métricas del PDF deben provenir de salidas reales ejecutadas, probando el agnosticismo con múltiples juegos de parámetros.
5. **Empaquetado ISO 32000-1 (`appendices/A_digital_twins.tex`):** Embeber físicamente todos los scripts/netlists en `main.pdf` vía `embedfile` y compilar sin errores ni `overfull` críticos, purgando archivos temporales (`.aux`, `.log`, `.synctex.gz`).

### Protocolo Obligatorio BRÚJULA v4.0 (`S0..S8`)
1. Ejecuta `E:\alons\Downloads\JardinZen_Digital\bf.cmd preflight` y `E:\alons\Downloads\JardinZen_Digital\bf.cmd status` para localizar la corrida ya registrada del tiquete `TATTO-06`.
2. Sigue estrictamente la secuencia `S0 -> S1 -> S2 -> S3 -> S4 -> S5 (auditoría adversarial multi-proveedor) -> S6 (ejecución frugal dentro de E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\06_ecuaciones_maxwell_diferencial) -> S7 (verificación, compilación real de main.pdf, inspección visual de la figura compilada y guía HITL)`.
3. **NO auto-apruebes `S7`** ni ejecutes `bf approve`; al completar `S7` con `main.pdf` compilado, tests verdes y revisión visual sin colisiones, detente en el gate HITL entregando la evidencia verificada y los comandos exactos para que Alonso apruebe `S7` y cierre `S8` (commit + push a `https://github.com/alonsoalvaradohr/tatto-06-ecuaciones-maxwell`).
```

> **PRIORIDAD DE EJECUCIÓN:** `P3` | **BRÚJULA `run_id`:** `RUN-20261218-cfa0d1a5`

---

## 9. Directriz Reforzada de Iteración Prioritaria (Deep Research + Auditoría Total)
1. **Dominio de Experto Absoluto y Deep Research Inicial (Fase `S3_EXTERNAL_RESEARCH`):**
   - Antes de redactar o codificar, realizar investigación profunda en internet (`search_web`) y literatura primaria de nivel posgrado/industrial, documentando todas las fuentes verificadas en `KnowledgeBase/` (incluyendo `CATALOG_PRIMARY_SOURCES.md`).
2. **Generalización Universal del Diagrama Maestro:**
   - El diagrama/gráfico principal debe representar el **universo completo y agnóstico** del dominio (siguiendo la filosofía de `01_circuito_transformador_regulador_lineal/main.pdf`), con máxima densidad informativa, rigor geométrico/vectorial, separación de capas PGF (`background`/`main`/`foreground`) y cero colisiones.
3. **Auditoría Obligatoria de Tolerancia Cero (CADA Elemento):**
   - Además de la auditoría adversarial multi-proveedor `S5` de BRÚJULA, cada **teorema, lema, corolario, demostración, ecuación, signo, índice, unidad, término, figura compilada y línea de código** (LaTeX, TikZ, Python, MATLAB/Simulink) DEBE ser fiscalizado por un subagente **Auditor** independiente (`invoke_subagent`) antes de darse por válido.
   - Inspección visual obligatoria de todas las figuras compiladas (render PDF -> PNG vía `pdftoppm` + revisión visual con `read_file`).
   - Correspondencia 1:1 verificada entre toda tabla/métrica del PDF y la ejecución real de los scripts en `simulations/`.
4. **Continuidad con Handoff BRÚJULA hasta Completar o Agotar Tokens:**
   - Trabajar de forma continua generando el dossier completo (`main.pdf`), simulaciones, gráficos, demostraciones y pruebas. Si se aproxima agotamiento de cuota/tokens, generar `bf.cmd handoff-pack <TICKET>` y reportar estado verificable para reanudación sin pérdida de contexto.
   - Entorno verificado en este equipo: `lualatex.exe`, `pdftoppm.exe` (TeX Live 2025), `matlab.exe` (R2026b), `C:\Python314\python.exe` (`numpy`, `scipy`, `matplotlib`; usar `scipy`/MATLAB o instalar paquetes si está permitido, verificando ejecución real).
