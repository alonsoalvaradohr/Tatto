# TIQUETE BRÚJULA v4.0: `TATTO-03` — Circuito de Segundo Orden y Ecuación Diferencial Canónica (RLC)

| Campo | Valor |
| :--- | :--- |
| **ID de Tiquete** | `TATTO-03` |
| **Proyecto** | `03_circuito_segundo_orden_rlc` |
| **Dominio** | Electrónica y Teoría de Circuitos |
| **Repositorio Local** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\03_circuito_segundo_orden_rlc` |
| **Repositorio GitHub** | `https://github.com/alonsoalvaradohr/tatto-03-circuito-segundo-orden-rlc` |
| **Referencia Canónica** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`) |
| **Hard-Harness** | BRÚJULA v4.0 (`S0..S8`, auditoría adversarial `S5` obligatoria, gate HITL `S7`) |

---

## 1. Objetivo y Filosofía (Análogo al Proyecto 01)
Crear un dossier científico-técnico completo, autocontenido, paramétricamente agnóstico y reproducible en **LuaLaTeX** (`main.pdf`), respaldado por fuentes primarias (`KnowledgeBase/`), una figura maestra vectorial determinista (`figures/tikz/`) y scripts ejecutables de verificación simbólica/numérica (`simulations/`) embebidos dentro del propio PDF mediante **ISO 32000-1 (`embedfile`)**.

---

## 2. Cuerpo Analítico y Ecuaciones Objetivo (100% Agnósticas)
- Ecuación diferencial canónica agnóstica: $\frac{d^2 x}{dt^2} + 2\zeta\omega_n \frac{dx}{dt} + \omega_n^2 x(t) = \omega_n^2 u(t)$.
- Dualidad RLC serie vs. paralelo: $\omega_n = \frac{1}{\sqrt{LC}}$, $\alpha_{\mathrm{serie}} = \frac{R}{2L}$, $\alpha_{\mathrm{par}} = \frac{1}{2RC}$, $\zeta = \frac{\alpha}{\omega_n}$, $Q = \frac{1}{2\zeta}$.
- Polinomio característico y raíces en plano $s$: $s_{1,2} = -\zeta\omega_n \pm \omega_n\sqrt{\zeta^2 - 1}$ (subamortiguado $\zeta<1$, crítico $\zeta=1$, sobreamortiguado $\zeta>1$, no amortiguado $\zeta=0$).
- Función de transferencia $H(s) = \frac{Y(s)}{U(s)}$, respuesta al escalón, sobreimpulso $M_p = e^{-\pi\zeta/\sqrt{1-\zeta^2}}$, tiempo de establecimiento $t_s$, ancho de banda y pico de resonancia $M_r$.

---

## 3. Especificación de la Figura / Diagrama Maestro Agnóstico
Composición maestra vectorial en TikZ + CircuiTikZ + PGFPlots (`standalone`, monocromática, rigor IEEE, ortogonalidad Manhattan y capas PGF aisladas) integrando en un plano limpio: el circuito RLC paramétrico (serie y su dual paralelo), el mapa de polos en el plano complejo $s$ (trayectoria de raíces en función de $\zeta$), la familia normalizada de respuestas temporales ($\omega_n t$) para los 3 regímenes ($\zeta<1$, $\zeta=1$, $\zeta>1$), la curva de magnitud Bode normalizada ($\omega/\omega_n$) y las ecuaciones canónicas agnósticas.

---

## 4. Gemelos Digitales y Pruebas de Agnosticismo Paramétrico
Gemelos digitales en `simulations/spice/` (netlists SPICE `.cir` paramétricos `.param` con barrido de $R, L, C$ verificando los 3 regímenes y resonancia AC) y `simulations/matlab/` (scripts MATLAB `.m` + verificación simbólica/numérica probando que distintos circuitos físicos con el mismo $(\zeta, \omega_n)$ colapsan a la misma curva normalizada).

---

## 5. Fuentes Primarias Iniciales Recomendadas (`KnowledgeBase/`)
- Alexander & Sadiku — *Fundamentals of Electric Circuits* (circuitos de segundo orden)
- Nilsson & Riedel — *Electric Circuits* (respuesta natural y al escalón RLC)
- Ogata — *Modern Control Engineering* (dinámica canónica de segundo orden)

---

## 6. Criterios de Aceptación (Gate `S7` HITL)
1. `KnowledgeBase/` poblado con catálogo de fuentes verificadas y notas técnicas.
2. `figures/tikz/` compila en modo `standalone` bajo LuaLaTeX con 0 colisiones visuales (inspección visual del PDF/PNG renderizado) y capas PGF separadas.
3. Scripts en `simulations/` se ejecutan sin errores y prueban agnosticismo paramétrico bajo múltiples juegos de parámetros; las métricas en tablas de `main.pdf` coinciden 1:1 con salidas reales.
4. `main.tex` compila limpiamente en LuaLaTeX a `main.pdf` con artefactos embebidos (`embedfile`), *overfull/underfull* < 5% y cero archivos temporales residuales.
5. Ciclo BRÚJULA `S0..S7` cumplido (incluyendo auditoría adversarial `S5`), listo para aprobación humana `bf approve TATTO-03` y `S8` commit + push a `https://github.com/alonsoalvaradohr/tatto-03-circuito-segundo-orden-rlc`.

---

## 7. Comando de Registro BRÚJULA v4.0 (`bf start`)
```powershell
E:\alons\Downloads\JardinZen_Digital\bf.cmd start --ticket TATTO-03 --kind BEHAVIORAL_CODE --repo "E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\03_circuito_segundo_orden_rlc" --observed "Andamiaje inicial en 03_circuito_segundo_orden_rlc; 0 capitulos, 0 figuras standalone, 0 simulaciones ejecutadas y sin main.pdf compilado." --desired "Dossier tecnico autocontenido TATTO-03 (Circuito 2o Orden RLC) compilado en LuaLaTeX (main.pdf) con KnowledgeBase verificada, demostracion simbolica agnostica, figura maestra vectorial standalone sin colisiones, simulaciones ejecutadas y embebidas ISO 32000-1." --allow "GOAL.md" "PLAN.md" "README.md" "TICKET.md" "main.tex" "KnowledgeBase/" "preamble/" "chapters/" "appendices/" "figures/" "simulations/" "attachments/" --test-cmd "lualatex --interaction=nonstopmode main.tex"
```

---

## 8. Prompt de Arranque para Chat Independiente
```text
Actúa bajo el Hard-Harness **BRÚJULA v4.0** (lee obligatoriamente `C:\Users\alons\.gemini\config\skills\brujula-local-agent\SKILL.md` antes de ejecutar cualquier herramienta de escritura) para ejecutar de principio a fin el tiquete **TATTO-03**: **Circuito de Segundo Orden y Ecuación Diferencial Canónica (RLC)**.

### Contexto y Repositorio Exclusivo
- **Repositorio local (tu único sandbox de escritura):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\03_circuito_segundo_orden_rlc`
- **Repositorio GitHub propio:** `https://github.com/alonsoalvaradohr/tatto-03-circuito-segundo-orden-rlc`
- **Tiquete completo en disco:** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\03_circuito_segundo_orden_rlc\TICKET.md` (léelo primero junto con `GOAL.md`, `PLAN.md` y `AGENTS.md`).
- **Referencia arquitectónica canónica (SOLO LECTURA):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`, `figures/tikz/master_integrated_system.tex`). Replicar exactamente esta filosofía, nivel de rigor, modularidad LuaLaTeX, estética monocromática vectorial, validación cruzada y embebido ISO 32000-1.

### Meta del Dossier (TATTO-03)
Construir un dossier técnico-científico autocontenido (`main.tex` -> `main.pdf` en LuaLaTeX) completamente análogo al Proyecto 01:
1. **Base de Conocimiento (`KnowledgeBase/`):** Investigar y catalogar fuentes primarias autoritativas del tema (`CATALOG_PRIMARY_SOURCES.md` + notas técnicas de síntesis).
2. **Formalización Matemática Agnóstica (`chapters/`):** Demostrar rigurosamente, justificar e interpretar:
   - Ecuación diferencial canónica agnóstica: $\frac{d^2 x}{dt^2} + 2\zeta\omega_n \frac{dx}{dt} + \omega_n^2 x(t) = \omega_n^2 u(t)$.
   - Dualidad RLC serie vs. paralelo: $\omega_n = \frac{1}{\sqrt{LC}}$, $\alpha_{\mathrm{serie}} = \frac{R}{2L}$, $\alpha_{\mathrm{par}} = \frac{1}{2RC}$, $\zeta = \frac{\alpha}{\omega_n}$, $Q = \frac{1}{2\zeta}$.
   - Polinomio característico y raíces en plano $s$: $s_{1,2} = -\zeta\omega_n \pm \omega_n\sqrt{\zeta^2 - 1}$ (subamortiguado $\zeta<1$, crítico $\zeta=1$, sobreamortiguado $\zeta>1$, no amortiguado $\zeta=0$).
   - Función de transferencia $H(s) = \frac{Y(s)}{U(s)}$, respuesta al escalón, sobreimpulso $M_p = e^{-\pi\zeta/\sqrt{1-\zeta^2}}$, tiempo de establecimiento $t_s$, ancho de banda y pico de resonancia $M_r$.
3. **Figura / Diagrama Maestro Agnóstico (`figures/tikz/`):** Composición maestra vectorial en TikZ + CircuiTikZ + PGFPlots (`standalone`, monocromática, rigor IEEE, ortogonalidad Manhattan y capas PGF aisladas) integrando en un plano limpio: el circuito RLC paramétrico (serie y su dual paralelo), el mapa de polos en el plano complejo $s$ (trayectoria de raíces en función de $\zeta$), la familia normalizada de respuestas temporales ($\omega_n t$) para los 3 regímenes ($\zeta<1$, $\zeta=1$, $\zeta>1$), la curva de magnitud Bode normalizada ($\omega/\omega_n$) y las ecuaciones canónicas agnósticas.
4. **Gemelos Digitales y Pruebas Paramétricas (`simulations/`):** Gemelos digitales en `simulations/spice/` (netlists SPICE `.cir` paramétricos `.param` con barrido de $R, L, C$ verificando los 3 regímenes y resonancia AC) y `simulations/matlab/` (scripts MATLAB `.m` + verificación simbólica/numérica probando que distintos circuitos físicos con el mismo $(\zeta, \omega_n)$ colapsan a la misma curva normalizada). Todas las tablas/métricas del PDF deben provenir de salidas reales ejecutadas, probando el agnosticismo con múltiples juegos de parámetros.
5. **Empaquetado ISO 32000-1 (`appendices/A_digital_twins.tex`):** Embeber físicamente todos los scripts/netlists en `main.pdf` vía `embedfile` y compilar sin errores ni `overfull` críticos, purgando archivos temporales (`.aux`, `.log`, `.synctex.gz`).

### Protocolo Obligatorio BRÚJULA v4.0 (`S0..S8`)
1. Ejecuta `E:\alons\Downloads\JardinZen_Digital\bf.cmd preflight` y `E:\alons\Downloads\JardinZen_Digital\bf.cmd status` para localizar la corrida ya registrada del tiquete `TATTO-03`.
2. Sigue estrictamente la secuencia `S0 -> S1 -> S2 -> S3 -> S4 -> S5 (auditoría adversarial multi-proveedor) -> S6 (ejecución frugal dentro de E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\03_circuito_segundo_orden_rlc) -> S7 (verificación, compilación real de main.pdf, inspección visual de la figura compilada y guía HITL)`.
3. **NO auto-apruebes `S7`** ni ejecutes `bf approve`; al completar `S7` con `main.pdf` compilado, tests verdes y revisión visual sin colisiones, detente en el gate HITL entregando la evidencia verificada y los comandos exactos para que Alonso apruebe `S7` y cierre `S8` (commit + push a `https://github.com/alonsoalvaradohr/tatto-03-circuito-segundo-orden-rlc`).
```
