# TIQUETE BRÚJULA v4.0: `TATTO-10` — Ecuaciones de Euler-Lagrange y Principio Variacional de Hamilton

| Campo | Valor |
| :--- | :--- |
| **ID de Tiquete** | `TATTO-10` |
| **Proyecto** | `10_ecuaciones_euler_lagrange` |
| **Dominio** | Física Matemática / Mecánica Analítica y Cálculo Variacional |
| **Repositorio Local** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\10_ecuaciones_euler_lagrange` |
| **Repositorio GitHub** | `https://github.com/alonsoalvaradohr/tatto-10-ecuaciones-euler-lagrange` |
| **Referencia Canónica** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`) |
| **Hard-Harness** | BRÚJULA v4.0 (`S0..S8`, auditoría adversarial `S5` obligatoria, gate HITL `S7`) |

---

## 1. Objetivo y Filosofía (Análogo al Proyecto 01)
Crear un dossier científico-técnico completo, autocontenido, paramétricamente agnóstico y reproducible en **LuaLaTeX** (`main.pdf`), respaldado por fuentes primarias (`KnowledgeBase/`), una figura maestra vectorial determinista (`figures/tikz/`) y scripts ejecutables de verificación simbólica/numérica (`simulations/`) embebidos dentro del propio PDF mediante **ISO 32000-1 (`embedfile`)**.

---

## 2. Cuerpo Analítico y Ecuaciones Objetivo (100% Agnósticas)
- Funcional de Acción de Hamilton: $S[\mathbf{q}] = \int_{t_1}^{t_2} L(q_1,\dots,q_n,\dot{q}_1,\dots,\dot{q}_n,t)\,dt$, con $L = T - V$.
- Principio de Acción Estacionaria ($\delta S = 0$ bajo variaciones $\delta q_i(t) = \varepsilon \eta_i(t)$ con $\eta_i(t_1)=\eta_i(t_2)=0$) y lema fundamental del cálculo de variaciones.
- Ecuaciones de Euler-Lagrange (conservativas y con fuerzas generalizadas / restricciones holonómicas): $\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{q}_i}\right) - \frac{\partial L}{\partial q_i} = Q_i^{\mathrm{nc}} + \sum_{k=1}^{m}\lambda_k \frac{\partial f_k}{\partial q_i}$.
- Transformada de Legendre hacia la formulación Hamiltoniana ($p_i = \frac{\partial L}{\partial \dot{q}_i}$, $H = \sum_i p_i \dot{q}_i - L$) y Teorema de Noether (simetrías continuas $\leftrightarrow$ cantidades conservadas).

---

## 3. Especificación de la Figura / Diagrama Maestro Agnóstico
Composición maestra vectorial en TikZ + PGFPlots (`standalone`, monocromático, cero colisiones, capas PGF `background`/`main`/`foreground`) representando pictóricamente el cálculo variacional en el espacio de configuración $(t, q_i)$: extremos fijos $(t_1, q(t_1))$ y $(t_2, q(t_2))$, trayectoria extremal verdadera $q^*(t)$ ($\delta S = 0$) frente a familia de trayectorias perturbadas $q^*(t)+\varepsilon\eta(t)$, espacio tangente $(q_i, \dot{q}_i)$ (fibrado tangente $TQ$), paisaje funcional $S[q]$ en torno al punto estacionario, y la cadena simbólica completa Hamilton $\to$ Euler-Lagrange $\to$ Noether/Hamilton.

---

## 4. Gemelos Digitales y Pruebas de Agnosticismo Paramétrico
Verificación simbólica y numérica en `simulations/python/` (Python + SymPy Mechanics/Calculus of Variations + SciPy) y `simulations/matlab/` (MATLAB `.m`): derivar simbólicamente las ecuaciones de movimiento automáticamente a partir de un Lagrangiano genérico $L(q,\dot{q},t)$ y probar el agnosticismo aplicándolo a 3 sistemas clásicos (péndulo doble, partícula en superficie con restricción holonómica vía multiplicador $\lambda$ y circuito electromecánico/RLC lagrangiano), verificando $\delta S = O(\varepsilon^2)$ numéricamente.

---

## 5. Fuentes Primarias Iniciales Recomendadas (`KnowledgeBase/`)
- Goldstein, Poole & Safko — *Classical Mechanics* (Caps. 1–2: Principio de Hamilton y Ecuaciones de Lagrange)
- Landau & Lifshitz — *Mechanics* (Vol. 1, Cap. 1: Ecuaciones de movimiento)
- Arnold, V. I. — *Mathematical Methods of Classical Mechanics*

---

## 6. Criterios de Aceptación (Gate `S7` HITL)
1. `KnowledgeBase/` poblado con catálogo de fuentes verificadas y notas técnicas.
2. `figures/tikz/` compila en modo `standalone` bajo LuaLaTeX con 0 colisiones visuales (inspección visual del PDF/PNG renderizado) y capas PGF separadas.
3. Scripts en `simulations/` se ejecutan sin errores y prueban agnosticismo paramétrico bajo múltiples juegos de parámetros; las métricas en tablas de `main.pdf` coinciden 1:1 con salidas reales.
4. `main.tex` compila limpiamente en LuaLaTeX a `main.pdf` con artefactos embebidos (`embedfile`), *overfull/underfull* < 5% y cero archivos temporales residuales.
5. Ciclo BRÚJULA `S0..S7` cumplido (incluyendo auditoría adversarial `S5`), listo para aprobación humana `bf approve TATTO-10` y `S8` commit + push a `https://github.com/alonsoalvaradohr/tatto-10-ecuaciones-euler-lagrange`.

---

## 7. Comando de Registro BRÚJULA v4.0 (`bf start`)
```powershell
E:\alons\Downloads\JardinZen_Digital\bf.cmd start --ticket TATTO-10 --kind BEHAVIORAL_CODE --repo "E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\10_ecuaciones_euler_lagrange" --observed "Andamiaje inicial en 10_ecuaciones_euler_lagrange; 0 capitulos, 0 figuras standalone, 0 simulaciones ejecutadas y sin main.pdf compilado." --desired "Dossier tecnico autocontenido TATTO-10 (Euler-Lagrange) compilado en LuaLaTeX (main.pdf) con KnowledgeBase verificada, demostracion simbolica agnostica, figura maestra vectorial standalone sin colisiones, simulaciones ejecutadas y embebidas ISO 32000-1." --allow "GOAL.md" "PLAN.md" "README.md" "TICKET.md" "main.tex" "KnowledgeBase/" "preamble/" "chapters/" "appendices/" "figures/" "simulations/" "attachments/" --test-cmd "lualatex --interaction=nonstopmode main.tex"
```

---

## 8. Prompt de Arranque para Chat Independiente
```text
Actúa bajo el Hard-Harness **BRÚJULA v4.0** (lee obligatoriamente `C:\Users\alons\.gemini\config\skills\brujula-local-agent\SKILL.md` antes de ejecutar cualquier herramienta de escritura) para ejecutar de principio a fin el tiquete **TATTO-10**: **Ecuaciones de Euler-Lagrange y Principio Variacional de Hamilton**.

### Contexto y Repositorio Exclusivo
- **Repositorio local (tu único sandbox de escritura):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\10_ecuaciones_euler_lagrange`
- **Repositorio GitHub propio:** `https://github.com/alonsoalvaradohr/tatto-10-ecuaciones-euler-lagrange`
- **Tiquete completo en disco:** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\10_ecuaciones_euler_lagrange\TICKET.md` (léelo primero junto con `GOAL.md`, `PLAN.md` y `AGENTS.md`).
- **Referencia arquitectónica canónica (SOLO LECTURA):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`, `figures/tikz/master_integrated_system.tex`). Replicar exactamente esta filosofía, nivel de rigor, modularidad LuaLaTeX, estética monocromática vectorial, validación cruzada y embebido ISO 32000-1.

### Meta del Dossier (TATTO-10)
Construir un dossier técnico-científico autocontenido (`main.tex` -> `main.pdf` en LuaLaTeX) completamente análogo al Proyecto 01:
1. **Base de Conocimiento (`KnowledgeBase/`):** Investigar y catalogar fuentes primarias autoritativas del tema (`CATALOG_PRIMARY_SOURCES.md` + notas técnicas de síntesis).
2. **Formalización Matemática Agnóstica (`chapters/`):** Demostrar rigurosamente, justificar e interpretar:
   - Funcional de Acción de Hamilton: $S[\mathbf{q}] = \int_{t_1}^{t_2} L(q_1,\dots,q_n,\dot{q}_1,\dots,\dot{q}_n,t)\,dt$, con $L = T - V$.
   - Principio de Acción Estacionaria ($\delta S = 0$ bajo variaciones $\delta q_i(t) = \varepsilon \eta_i(t)$ con $\eta_i(t_1)=\eta_i(t_2)=0$) y lema fundamental del cálculo de variaciones.
   - Ecuaciones de Euler-Lagrange (conservativas y con fuerzas generalizadas / restricciones holonómicas): $\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{q}_i}\right) - \frac{\partial L}{\partial q_i} = Q_i^{\mathrm{nc}} + \sum_{k=1}^{m}\lambda_k \frac{\partial f_k}{\partial q_i}$.
   - Transformada de Legendre hacia la formulación Hamiltoniana ($p_i = \frac{\partial L}{\partial \dot{q}_i}$, $H = \sum_i p_i \dot{q}_i - L$) y Teorema de Noether (simetrías continuas $\leftrightarrow$ cantidades conservadas).
3. **Figura / Diagrama Maestro Agnóstico (`figures/tikz/`):** Composición maestra vectorial en TikZ + PGFPlots (`standalone`, monocromático, cero colisiones, capas PGF `background`/`main`/`foreground`) representando pictóricamente el cálculo variacional en el espacio de configuración $(t, q_i)$: extremos fijos $(t_1, q(t_1))$ y $(t_2, q(t_2))$, trayectoria extremal verdadera $q^*(t)$ ($\delta S = 0$) frente a familia de trayectorias perturbadas $q^*(t)+\varepsilon\eta(t)$, espacio tangente $(q_i, \dot{q}_i)$ (fibrado tangente $TQ$), paisaje funcional $S[q]$ en torno al punto estacionario, y la cadena simbólica completa Hamilton $\to$ Euler-Lagrange $\to$ Noether/Hamilton.
4. **Gemelos Digitales y Pruebas Paramétricas (`simulations/`):** Verificación simbólica y numérica en `simulations/python/` (Python + SymPy Mechanics/Calculus of Variations + SciPy) y `simulations/matlab/` (MATLAB `.m`): derivar simbólicamente las ecuaciones de movimiento automáticamente a partir de un Lagrangiano genérico $L(q,\dot{q},t)$ y probar el agnosticismo aplicándolo a 3 sistemas clásicos (péndulo doble, partícula en superficie con restricción holonómica vía multiplicador $\lambda$ y circuito electromecánico/RLC lagrangiano), verificando $\delta S = O(\varepsilon^2)$ numéricamente. Todas las tablas/métricas del PDF deben provenir de salidas reales ejecutadas, probando el agnosticismo con múltiples juegos de parámetros.
5. **Empaquetado ISO 32000-1 (`appendices/A_digital_twins.tex`):** Embeber físicamente todos los scripts/netlists en `main.pdf` vía `embedfile` y compilar sin errores ni `overfull` críticos, purgando archivos temporales (`.aux`, `.log`, `.synctex.gz`).

### Protocolo Obligatorio BRÚJULA v4.0 (`S0..S8`)
1. Ejecuta `E:\alons\Downloads\JardinZen_Digital\bf.cmd preflight` y `E:\alons\Downloads\JardinZen_Digital\bf.cmd status` para localizar la corrida ya registrada del tiquete `TATTO-10`.
2. Sigue estrictamente la secuencia `S0 -> S1 -> S2 -> S3 -> S4 -> S5 (auditoría adversarial multi-proveedor) -> S6 (ejecución frugal dentro de E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\10_ecuaciones_euler_lagrange) -> S7 (verificación, compilación real de main.pdf, inspección visual de la figura compilada y guía HITL)`.
3. **NO auto-apruebes `S7`** ni ejecutes `bf approve`; al completar `S7` con `main.pdf` compilado, tests verdes y revisión visual sin colisiones, detente en el gate HITL entregando la evidencia verificada y los comandos exactos para que Alonso apruebe `S7` y cierre `S8` (commit + push a `https://github.com/alonsoalvaradohr/tatto-10-ecuaciones-euler-lagrange`).
```
