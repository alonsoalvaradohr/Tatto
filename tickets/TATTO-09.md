# TIQUETE BRÚJULA v4.0: `TATTO-09` — Movimiento Armónico Simple (MAS): Formalización Dinámica y Geométrica

| Campo | Valor |
| :--- | :--- |
| **ID de Tiquete** | `TATTO-09` |
| **Proyecto** | `09_movimiento_armonico_simple` |
| **Dominio** | Física Matemática / Mecánica y Oscilaciones |
| **Repositorio Local** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\09_movimiento_armonico_simple` |
| **Repositorio GitHub** | `https://github.com/alonsoalvaradohr/tatto-09-movimiento-armonico-simple` |
| **Referencia Canónica** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`) |
| **Hard-Harness** | BRÚJULA v4.0 (`S0..S8`, auditoría adversarial `S5` obligatoria, gate HITL `S7`) |

---

## 1. Objetivo y Filosofía (Análogo al Proyecto 01)
Crear un dossier científico-técnico completo, autocontenido, paramétricamente agnóstico y reproducible en **LuaLaTeX** (`main.pdf`), respaldado por fuentes primarias (`KnowledgeBase/`), una figura maestra vectorial determinista (`figures/tikz/`) y scripts ejecutables de verificación simbólica/numérica (`simulations/`) embebidos dentro del propio PDF mediante **ISO 32000-1 (`embedfile`)**.

---

## 2. Cuerpo Analítico y Ecuaciones Objetivo (100% Agnósticas)
- Ecuación diferencial canónica agnóstica: $\ddot{x}(t) + \omega_0^2 x(t) = 0$ (con equivalencia universal masa-resorte $\omega_0 = \sqrt{k/m}$, péndulo simple linealizado $\omega_0 = \sqrt{g/\ell}$ y oscilador LC $\omega_0 = 1/\sqrt{LC}$).
- Solución general paramétrica: $x(t) = A\cos(\omega_0 t + \phi) = C_1\cos(\omega_0 t) + C_2\sin(\omega_0 t) = \operatorname{Re}\!\left\{\tilde{A} e^{i\omega_0 t}\right\}$.
- Cinemática de fase: $v(t) = -\omega_0 A \sin(\omega_0 t + \phi)$, $a(t) = -\omega_0^2 x(t)$ (cuadratura de fase $\pi/2$ y oposición $\pi$).
- Conservación energética y retrato de fase elíptico: $E = T + U = \frac{1}{2}m\dot{x}^2 + \frac{1}{2}kx^2 = \frac{1}{2}kA^2 \implies \left(\frac{x}{A}\right)^2 + \left(\frac{\dot{x}}{\omega_0 A}\right)^2 = 1$.

---

## 3. Especificación de la Figura / Diagrama Maestro Agnóstico
Composición maestra vectorial en TikZ + PGFPlots (`standalone`, monocromático, cero colisiones, capas PGF `background`/`main`/`foreground`) que unifique en una sola figura agnóstica: (1) el modelo físico paramétrico (masa-resorte $(m,k)$ con desplazamiento $x(t)$ y fuerza restauradora $-kx$), (2) el círculo fasorial de radio $A$ proyectando directamente sobre las ondas sincronizadas $x(t), v(t), a(t)$ en función de $\omega_0 t$, (3) el retrato de fase elíptico $(x, \dot{x}/\omega_0)$ y (4) el intercambio complementario de energías $T(t), U(t)$ con $E=\mathrm{cte}$, junto al bloque de ecuaciones canónicas.

---

## 4. Gemelos Digitales y Pruebas de Agnosticismo Paramétrico
Verificación simbólica y numérica en `simulations/python/` (Python + SymPy + SciPy integrador simpléctico/RK45) y `simulations/matlab/` (MATLAB `.m`): verificar analíticamente la solución general, el Wronskiano y la invariancia de $E$, y validar numéricamente la equivalencia isomorfa entre 3 realizaciones físicas (mecánica, péndulo pequeñas oscilaciones y LC) demostrando deriva energética $< 10^{-8}$.

---

## 5. Fuentes Primarias Iniciales Recomendadas (`KnowledgeBase/`)
- French, A. P. — *Vibrations and Waves* (MIT Introductory Physics Series)
- Taylor, J. R. — *Classical Mechanics* (Cap. 5: Oscilaciones)
- Strogatz, S. H. — *Nonlinear Dynamics and Chaos* (retratos de fase)

---

## 6. Criterios de Aceptación (Gate `S7` HITL)
1. `KnowledgeBase/` poblado con catálogo de fuentes verificadas y notas técnicas.
2. `figures/tikz/` compila en modo `standalone` bajo LuaLaTeX con 0 colisiones visuales (inspección visual del PDF/PNG renderizado) y capas PGF separadas.
3. Scripts en `simulations/` se ejecutan sin errores y prueban agnosticismo paramétrico bajo múltiples juegos de parámetros; las métricas en tablas de `main.pdf` coinciden 1:1 con salidas reales.
4. `main.tex` compila limpiamente en LuaLaTeX a `main.pdf` con artefactos embebidos (`embedfile`), *overfull/underfull* < 5% y cero archivos temporales residuales.
5. Ciclo BRÚJULA `S0..S7` cumplido (incluyendo auditoría adversarial `S5`), listo para aprobación humana `bf approve TATTO-09` y `S8` commit + push a `https://github.com/alonsoalvaradohr/tatto-09-movimiento-armonico-simple`.

---

## 7. Comando de Registro BRÚJULA v4.0 (`bf start`)
```powershell
E:\alons\Downloads\JardinZen_Digital\bf.cmd start --ticket TATTO-09 --kind BEHAVIORAL_CODE --repo "E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\09_movimiento_armonico_simple" --observed "Andamiaje inicial en 09_movimiento_armonico_simple; 0 capitulos, 0 figuras standalone, 0 simulaciones ejecutadas y sin main.pdf compilado." --desired "Dossier tecnico autocontenido TATTO-09 (Movimiento Armónico Simple) compilado en LuaLaTeX (main.pdf) con KnowledgeBase verificada, demostracion simbolica agnostica, figura maestra vectorial standalone sin colisiones, simulaciones ejecutadas y embebidas ISO 32000-1." --allow "GOAL.md" "PLAN.md" "README.md" "TICKET.md" "main.tex" "KnowledgeBase/" "preamble/" "chapters/" "appendices/" "figures/" "simulations/" "attachments/" --test-cmd "lualatex --interaction=nonstopmode main.tex"
```

---

## 8. Prompt de Arranque para Chat Independiente
```text
Actúa bajo el Hard-Harness **BRÚJULA v4.0** (lee obligatoriamente `C:\Users\alons\.gemini\config\skills\brujula-local-agent\SKILL.md` antes de ejecutar cualquier herramienta de escritura) para ejecutar de principio a fin el tiquete **TATTO-09**: **Movimiento Armónico Simple (MAS): Formalización Dinámica y Geométrica**.

### Contexto y Repositorio Exclusivo
- **Repositorio local (tu único sandbox de escritura):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\09_movimiento_armonico_simple`
- **Repositorio GitHub propio:** `https://github.com/alonsoalvaradohr/tatto-09-movimiento-armonico-simple`
- **Tiquete completo en disco:** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\09_movimiento_armonico_simple\TICKET.md` (léelo primero junto con `GOAL.md`, `PLAN.md` y `AGENTS.md`).
- **Referencia arquitectónica canónica (SOLO LECTURA):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`, `figures/tikz/master_integrated_system.tex`). Replicar exactamente esta filosofía, nivel de rigor, modularidad LuaLaTeX, estética monocromática vectorial, validación cruzada y embebido ISO 32000-1.

### Meta del Dossier (TATTO-09)
Construir un dossier técnico-científico autocontenido (`main.tex` -> `main.pdf` en LuaLaTeX) completamente análogo al Proyecto 01:
1. **Base de Conocimiento (`KnowledgeBase/`):** Investigar y catalogar fuentes primarias autoritativas del tema (`CATALOG_PRIMARY_SOURCES.md` + notas técnicas de síntesis).
2. **Formalización Matemática Agnóstica (`chapters/`):** Demostrar rigurosamente, justificar e interpretar:
   - Ecuación diferencial canónica agnóstica: $\ddot{x}(t) + \omega_0^2 x(t) = 0$ (con equivalencia universal masa-resorte $\omega_0 = \sqrt{k/m}$, péndulo simple linealizado $\omega_0 = \sqrt{g/\ell}$ y oscilador LC $\omega_0 = 1/\sqrt{LC}$).
   - Solución general paramétrica: $x(t) = A\cos(\omega_0 t + \phi) = C_1\cos(\omega_0 t) + C_2\sin(\omega_0 t) = \operatorname{Re}\!\left\{\tilde{A} e^{i\omega_0 t}\right\}$.
   - Cinemática de fase: $v(t) = -\omega_0 A \sin(\omega_0 t + \phi)$, $a(t) = -\omega_0^2 x(t)$ (cuadratura de fase $\pi/2$ y oposición $\pi$).
   - Conservación energética y retrato de fase elíptico: $E = T + U = \frac{1}{2}m\dot{x}^2 + \frac{1}{2}kx^2 = \frac{1}{2}kA^2 \implies \left(\frac{x}{A}\right)^2 + \left(\frac{\dot{x}}{\omega_0 A}\right)^2 = 1$.
3. **Figura / Diagrama Maestro Agnóstico (`figures/tikz/`):** Composición maestra vectorial en TikZ + PGFPlots (`standalone`, monocromático, cero colisiones, capas PGF `background`/`main`/`foreground`) que unifique en una sola figura agnóstica: (1) el modelo físico paramétrico (masa-resorte $(m,k)$ con desplazamiento $x(t)$ y fuerza restauradora $-kx$), (2) el círculo fasorial de radio $A$ proyectando directamente sobre las ondas sincronizadas $x(t), v(t), a(t)$ en función de $\omega_0 t$, (3) el retrato de fase elíptico $(x, \dot{x}/\omega_0)$ y (4) el intercambio complementario de energías $T(t), U(t)$ con $E=\mathrm{cte}$, junto al bloque de ecuaciones canónicas.
4. **Gemelos Digitales y Pruebas Paramétricas (`simulations/`):** Verificación simbólica y numérica en `simulations/python/` (Python + SymPy + SciPy integrador simpléctico/RK45) y `simulations/matlab/` (MATLAB `.m`): verificar analíticamente la solución general, el Wronskiano y la invariancia de $E$, y validar numéricamente la equivalencia isomorfa entre 3 realizaciones físicas (mecánica, péndulo pequeñas oscilaciones y LC) demostrando deriva energética $< 10^{-8}$. Todas las tablas/métricas del PDF deben provenir de salidas reales ejecutadas, probando el agnosticismo con múltiples juegos de parámetros.
5. **Empaquetado ISO 32000-1 (`appendices/A_digital_twins.tex`):** Embeber físicamente todos los scripts/netlists en `main.pdf` vía `embedfile` y compilar sin errores ni `overfull` críticos, purgando archivos temporales (`.aux`, `.log`, `.synctex.gz`).

### Protocolo Obligatorio BRÚJULA v4.0 (`S0..S8`)
1. Ejecuta `E:\alons\Downloads\JardinZen_Digital\bf.cmd preflight` y `E:\alons\Downloads\JardinZen_Digital\bf.cmd status` para localizar la corrida ya registrada del tiquete `TATTO-09`.
2. Sigue estrictamente la secuencia `S0 -> S1 -> S2 -> S3 -> S4 -> S5 (auditoría adversarial multi-proveedor) -> S6 (ejecución frugal dentro de E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\09_movimiento_armonico_simple) -> S7 (verificación, compilación real de main.pdf, inspección visual de la figura compilada y guía HITL)`.
3. **NO auto-apruebes `S7`** ni ejecutes `bf approve`; al completar `S7` con `main.pdf` compilado, tests verdes y revisión visual sin colisiones, detente en el gate HITL entregando la evidencia verificada y los comandos exactos para que Alonso apruebe `S7` y cierre `S8` (commit + push a `https://github.com/alonsoalvaradohr/tatto-09-movimiento-armonico-simple`).
```
