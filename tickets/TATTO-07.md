# TIQUETE BRÚJULA v4.0: `TATTO-07` — Demostración Formal de la Aceleración y Fuerza de Coriolis

| Campo | Valor |
| :--- | :--- |
| **ID de Tiquete** | `TATTO-07` |
| **Proyecto** | `07_demostracion_coriolis` |
| **Dominio** | Física Matemática / Mecánica Clásica en Marcos Rotatorios |
| **Repositorio Local** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\07_demostracion_coriolis` |
| **Repositorio GitHub** | `https://github.com/alonsoalvaradohr/tatto-07-demostracion-coriolis` |
| **Referencia Canónica** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`) |
| **Hard-Harness** | BRÚJULA v4.0 (`S0..S8`, auditoría adversarial `S5` obligatoria, gate HITL `S7`) |

---

## 1. Objetivo y Filosofía (Análogo al Proyecto 01)
Crear un dossier científico-técnico completo, autocontenido, paramétricamente agnóstico y reproducible en **LuaLaTeX** (`main.pdf`), respaldado por fuentes primarias (`KnowledgeBase/`), una figura maestra vectorial determinista (`figures/tikz/`) y scripts ejecutables de verificación simbólica/numérica (`simulations/`) embebidos dentro del propio PDF mediante **ISO 32000-1 (`embedfile`)**.

---

## 2. Cuerpo Analítico y Ecuaciones Objetivo (100% Agnósticas)
- Teorema de transporte (operador derivada temporal entre marco inercial $I$ y rotatorio $R$): $\left(\frac{d\mathbf{A}}{dt}\right)_I = \left(\frac{d\mathbf{A}}{dt}\right)_R + \boldsymbol{\omega} \times \mathbf{A}$.
- Transformación de velocidades: $\mathbf{v}_I = \mathbf{v}_R + \boldsymbol{\omega} \times \mathbf{r} + \mathbf{v}_O$.
- Derivación exacta de aceleraciones: $\mathbf{a}_I = \mathbf{a}_O + \mathbf{a}_R + 2(\boldsymbol{\omega}\times\mathbf{v}_R) + \boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r}) + \dot{\boldsymbol{\omega}}\times\mathbf{r}$.
- Ecuación de movimiento en marco rotatorio (fuerzas ficticias): $m\mathbf{a}_R = \mathbf{F}_{\mathrm{real}} - m\mathbf{a}_O - \underbrace{2m(\boldsymbol{\omega}\times\mathbf{v}_R)}_{\mathbf{F}_{\mathrm{Coriolis}}} - \underbrace{m\boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r})}_{\mathbf{F}_{\mathrm{centr\acute{\imath}fuga}}} - \underbrace{m(\dot{\boldsymbol{\omega}}\times\mathbf{r})}_{\mathbf{F}_{\mathrm{Euler}}}$.

---

## 3. Especificación de la Figura / Diagrama Maestro Agnóstico
Diagrama maestro vectorial en TikZ (`standalone`, monocromático, proyección 3D limpia con coordenadas exactas `calc`, cero colisiones, capas PGF `background`/`main`/`foreground`) mostrando simultáneamente: el marco inercial $O(X,Y,Z)$ y el marco rotatorio $O'(x',y',z')$ girando con $\boldsymbol{\omega}(t)$, la descomposición vectorial de $\mathbf{r}$, $\mathbf{v}_R$, $2\boldsymbol{\omega}\times\mathbf{v}_R$, $\boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r})$, y una vista comparativa en capa `background` de la trayectoria rectilínea inercial vs. la trayectoria curvada aparente en el disco rotatorio (y hemisferio/péndulo de Foucault), junto a la cadena de ecuaciones agnósticas.

---

## 4. Gemelos Digitales y Pruebas de Agnosticismo Paramétrico
Verificación simbólica y numérica en `simulations/python/` (Python + SymPy vectorial + SciPy ODE) y `simulations/matlab/` (MATLAB `.m`): derivar simbólicamente $\frac{d^2}{dt^2}(\mathbf{R}(t)\mathbf{r}_R(t))$ con matriz de rotación ortogonal $\mathbf{R}(t)\in SO(3)$ demostrando exactitud algebraica de los 4 términos, y simular trayectorias paramétricas para múltiples $\boldsymbol{\omega}$ y condiciones iniciales verificando coincidencia exacta entre integrar en marco inercial + rotar vs. integrar en marco rotatorio con fuerzas ficticias.

---

## 5. Fuentes Primarias Iniciales Recomendadas (`KnowledgeBase/`)
- Taylor, J. R. — *Classical Mechanics* (Cap. 9: Mecánica en marcos no inerciales)
- Goldstein, Poole & Safko — *Classical Mechanics* (Cap. 4: Cinemática de cuerpos rígidos)
- Marion & Thornton — *Classical Dynamics of Particles and Systems*

---

## 6. Criterios de Aceptación (Gate `S7` HITL)
1. `KnowledgeBase/` poblado con catálogo de fuentes verificadas y notas técnicas.
2. `figures/tikz/` compila en modo `standalone` bajo LuaLaTeX con 0 colisiones visuales (inspección visual del PDF/PNG renderizado) y capas PGF separadas.
3. Scripts en `simulations/` se ejecutan sin errores y prueban agnosticismo paramétrico bajo múltiples juegos de parámetros; las métricas en tablas de `main.pdf` coinciden 1:1 con salidas reales.
4. `main.tex` compila limpiamente en LuaLaTeX a `main.pdf` con artefactos embebidos (`embedfile`), *overfull/underfull* < 5% y cero archivos temporales residuales.
5. Ciclo BRÚJULA `S0..S7` cumplido (incluyendo auditoría adversarial `S5`), listo para aprobación humana `bf approve TATTO-07` y `S8` commit + push a `https://github.com/alonsoalvaradohr/tatto-07-demostracion-coriolis`.

---

## 7. Comando de Registro BRÚJULA v4.0 (`bf start`)
```powershell
E:\alons\Downloads\JardinZen_Digital\bf.cmd start --ticket TATTO-07 --kind BEHAVIORAL_CODE --repo "E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\07_demostracion_coriolis" --observed "Andamiaje inicial en 07_demostracion_coriolis; 0 capitulos, 0 figuras standalone, 0 simulaciones ejecutadas y sin main.pdf compilado." --desired "Dossier tecnico autocontenido TATTO-07 (Demostración Coriolis) compilado en LuaLaTeX (main.pdf) con KnowledgeBase verificada, demostracion simbolica agnostica, figura maestra vectorial standalone sin colisiones, simulaciones ejecutadas y embebidas ISO 32000-1." --allow "GOAL.md" "PLAN.md" "README.md" "TICKET.md" "main.tex" "KnowledgeBase/" "preamble/" "chapters/" "appendices/" "figures/" "simulations/" "attachments/" --test-cmd "lualatex --interaction=nonstopmode main.tex"
```

---

## 8. Prompt de Arranque para Chat Independiente
```text
Actúa bajo el Hard-Harness **BRÚJULA v4.0** (lee obligatoriamente `C:\Users\alons\.gemini\config\skills\brujula-local-agent\SKILL.md` antes de ejecutar cualquier herramienta de escritura) para ejecutar de principio a fin el tiquete **TATTO-07**: **Demostración Formal de la Aceleración y Fuerza de Coriolis**.

### Contexto y Repositorio Exclusivo
- **Repositorio local (tu único sandbox de escritura):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\07_demostracion_coriolis`
- **Repositorio GitHub propio:** `https://github.com/alonsoalvaradohr/tatto-07-demostracion-coriolis`
- **Tiquete completo en disco:** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\07_demostracion_coriolis\TICKET.md` (léelo primero junto con `GOAL.md`, `PLAN.md` y `AGENTS.md`).
- **Referencia arquitectónica canónica (SOLO LECTURA):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`, `figures/tikz/master_integrated_system.tex`). Replicar exactamente esta filosofía, nivel de rigor, modularidad LuaLaTeX, estética monocromática vectorial, validación cruzada y embebido ISO 32000-1.

### Meta del Dossier (TATTO-07)
Construir un dossier técnico-científico autocontenido (`main.tex` -> `main.pdf` en LuaLaTeX) completamente análogo al Proyecto 01:
1. **Base de Conocimiento (`KnowledgeBase/`):** Investigar y catalogar fuentes primarias autoritativas del tema (`CATALOG_PRIMARY_SOURCES.md` + notas técnicas de síntesis).
2. **Formalización Matemática Agnóstica (`chapters/`):** Demostrar rigurosamente, justificar e interpretar:
   - Teorema de transporte (operador derivada temporal entre marco inercial $I$ y rotatorio $R$): $\left(\frac{d\mathbf{A}}{dt}\right)_I = \left(\frac{d\mathbf{A}}{dt}\right)_R + \boldsymbol{\omega} \times \mathbf{A}$.
   - Transformación de velocidades: $\mathbf{v}_I = \mathbf{v}_R + \boldsymbol{\omega} \times \mathbf{r} + \mathbf{v}_O$.
   - Derivación exacta de aceleraciones: $\mathbf{a}_I = \mathbf{a}_O + \mathbf{a}_R + 2(\boldsymbol{\omega}\times\mathbf{v}_R) + \boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r}) + \dot{\boldsymbol{\omega}}\times\mathbf{r}$.
   - Ecuación de movimiento en marco rotatorio (fuerzas ficticias): $m\mathbf{a}_R = \mathbf{F}_{\mathrm{real}} - m\mathbf{a}_O - \underbrace{2m(\boldsymbol{\omega}\times\mathbf{v}_R)}_{\mathbf{F}_{\mathrm{Coriolis}}} - \underbrace{m\boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r})}_{\mathbf{F}_{\mathrm{centr\acute{\imath}fuga}}} - \underbrace{m(\dot{\boldsymbol{\omega}}\times\mathbf{r})}_{\mathbf{F}_{\mathrm{Euler}}}$.
3. **Figura / Diagrama Maestro Agnóstico (`figures/tikz/`):** Diagrama maestro vectorial en TikZ (`standalone`, monocromático, proyección 3D limpia con coordenadas exactas `calc`, cero colisiones, capas PGF `background`/`main`/`foreground`) mostrando simultáneamente: el marco inercial $O(X,Y,Z)$ y el marco rotatorio $O'(x',y',z')$ girando con $\boldsymbol{\omega}(t)$, la descomposición vectorial de $\mathbf{r}$, $\mathbf{v}_R$, $2\boldsymbol{\omega}\times\mathbf{v}_R$, $\boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r})$, y una vista comparativa en capa `background` de la trayectoria rectilínea inercial vs. la trayectoria curvada aparente en el disco rotatorio (y hemisferio/péndulo de Foucault), junto a la cadena de ecuaciones agnósticas.
4. **Gemelos Digitales y Pruebas Paramétricas (`simulations/`):** Verificación simbólica y numérica en `simulations/python/` (Python + SymPy vectorial + SciPy ODE) y `simulations/matlab/` (MATLAB `.m`): derivar simbólicamente $\frac{d^2}{dt^2}(\mathbf{R}(t)\mathbf{r}_R(t))$ con matriz de rotación ortogonal $\mathbf{R}(t)\in SO(3)$ demostrando exactitud algebraica de los 4 términos, y simular trayectorias paramétricas para múltiples $\boldsymbol{\omega}$ y condiciones iniciales verificando coincidencia exacta entre integrar en marco inercial + rotar vs. integrar en marco rotatorio con fuerzas ficticias. Todas las tablas/métricas del PDF deben provenir de salidas reales ejecutadas, probando el agnosticismo con múltiples juegos de parámetros.
5. **Empaquetado ISO 32000-1 (`appendices/A_digital_twins.tex`):** Embeber físicamente todos los scripts/netlists en `main.pdf` vía `embedfile` y compilar sin errores ni `overfull` críticos, purgando archivos temporales (`.aux`, `.log`, `.synctex.gz`).

### Protocolo Obligatorio BRÚJULA v4.0 (`S0..S8`)
1. Ejecuta `E:\alons\Downloads\JardinZen_Digital\bf.cmd preflight` y `E:\alons\Downloads\JardinZen_Digital\bf.cmd status` para localizar la corrida ya registrada del tiquete `TATTO-07`.
2. Sigue estrictamente la secuencia `S0 -> S1 -> S2 -> S3 -> S4 -> S5 (auditoría adversarial multi-proveedor) -> S6 (ejecución frugal dentro de E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\07_demostracion_coriolis) -> S7 (verificación, compilación real de main.pdf, inspección visual de la figura compilada y guía HITL)`.
3. **NO auto-apruebes `S7`** ni ejecutes `bf approve`; al completar `S7` con `main.pdf` compilado, tests verdes y revisión visual sin colisiones, detente en el gate HITL entregando la evidencia verificada y los comandos exactos para que Alonso apruebe `S7` y cierre `S8` (commit + push a `https://github.com/alonsoalvaradohr/tatto-07-demostracion-coriolis`).
```
