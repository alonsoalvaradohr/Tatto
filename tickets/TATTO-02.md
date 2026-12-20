# TIQUETE BRÚJULA v4.0: `TATTO-02` — Circuito Integrado Temporizador LM555 (Arquitectura Interna a Nivel Silicio)

| Campo | Valor |
| :--- | :--- |
| **ID de Tiquete** | `TATTO-02` |
| **Proyecto** | `02_circuito_integrado_lm555` |
| **Dominio** | Electrónica Analógica-Digital |
| **Repositorio Local** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\02_circuito_integrado_lm555` |
| **Repositorio GitHub** | `https://github.com/alonsoalvaradohr/tatto-02-lm555` |
| **Referencia Canónica** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`) |
| **Hard-Harness** | BRÚJULA v4.0 (`S0..S8`, auditoría adversarial `S5` obligatoria, gate HITL `S7`) |

---

## 1. Objetivo y Filosofía (Análogo al Proyecto 01)
Crear un dossier científico-técnico completo, autocontenido, paramétricamente agnóstico y reproducible en **LuaLaTeX** (`main.pdf`), respaldado por fuentes primarias (`KnowledgeBase/`), una figura maestra vectorial determinista (`figures/tikz/`) y scripts ejecutables de verificación simbólica/numérica (`simulations/`) embebidos dentro del propio PDF mediante **ISO 32000-1 (`embedfile`)**.

---

## 2. Cuerpo Analítico y Ecuaciones Objetivo (100% Agnósticas)
- Divisor resistivo interno: $V_{\mathrm{TH}} = \frac{2}{3}V_{CC}$, $V_{\mathrm{TR}} = \frac{1}{3}V_{CC}$ (con pin CTRL abierto).
- Dinámica RC de carga/descarga: $v_C(t) = V_{\infty} + (V_0 - V_{\infty}) e^{-t/\tau}$, con $\tau_{\mathrm{ch}} = (R_A + R_B)C$ y $\tau_{\mathrm{dis}} = R_B C$.
- Modo Monoestable: $T_{\mathrm{pulse}} = R_A C \ln(3) \approx 1.0986\,R_A C$.
- Modo Astable: $t_H = (R_A + R_B)C \ln(2)$, $t_L = R_B C \ln(2)$, $f = \frac{1}{(R_A + 2R_B)C \ln(2)}$, $D = \frac{R_A + R_B}{R_A + 2R_B}$.
- Lógica del Flip-Flop SR, etapa de descarga $Q_{\mathrm{dis}}$ y driver de salida tótem-pole (análisis de saturación y márgenes de corriente).

---

## 3. Especificación de la Figura / Diagrama Maestro Agnóstico
Esquemático maestro unificado en CircuiTikZ (`standalone`, estándar IEEE Std 315, monocromático, 100% ortogonal Manhattan, cero colisiones, capas PGF `background`/`main`/`foreground`) que desglose el LM555 a **nivel silicio discreto (transistores BJT reales)**: divisor $3\times R$ interno, comparador de umbral (par diferencial + espejo), comparador de disparo (par diferencial PNP), Flip-Flop SR a nivel transistor, transistor de descarga $Q_{\mathrm{dis}}$, etapa de salida push-pull/tótem-pole y red externa paramétrica ($R_A, R_B, C, V_{CC}$), acompañado de formas de onda analíticas en capa `background` ($v_C(t)$, $v_{\mathrm{out}}(t)$, umbrales $\frac{1}{3}V_{CC}$ y $\frac{2}{3}V_{CC}$) y bloque de ecuaciones agnósticas integradas.

---

## 4. Gemelos Digitales y Pruebas de Agnosticismo Paramétrico
Gemelos digitales 1:1 en `simulations/spice/` (netlist SPICE3f5/NGSPICE a nivel transistor BJT del núcleo interno LM555 + testbenches paramétricos `.param` para astable y monoestable bajo múltiples combinaciones de $V_{CC}, R_A, R_B, C$, con `.options method=gear` y `uic`) y `simulations/matlab/` (modelo diferencial DAE `ode23t` o Simscape + script de barrido paramétrico demostrando invariancia del factor $\ln(2)$ y $\ln(3)$ y correlación < 5% con teoría y SPICE).

---

## 5. Fuentes Primarias Iniciales Recomendadas (`KnowledgeBase/`)
- Datasheets originales TI LM555 / NE555 / Signetics (esquemático equivalente a nivel transistor, Hans Camenzind 1971)
- Hans Camenzind — *Designing Analog Chips* (capítulo de temporizadores y comparadores)
- Manuales CTAN CircuiTikZ 1.8.5 y PGF/TikZ (ver referencia canónica en `01_circuito_transformador_regulador_lineal/KnowledgeBase/`)

---

## 6. Criterios de Aceptación (Gate `S7` HITL)
1. `KnowledgeBase/` poblado con catálogo de fuentes verificadas y notas técnicas.
2. `figures/tikz/` compila en modo `standalone` bajo LuaLaTeX con 0 colisiones visuales (inspección visual del PDF/PNG renderizado) y capas PGF separadas.
3. Scripts en `simulations/` se ejecutan sin errores y prueban agnosticismo paramétrico bajo múltiples juegos de parámetros; las métricas en tablas de `main.pdf` coinciden 1:1 con salidas reales.
4. `main.tex` compila limpiamente en LuaLaTeX a `main.pdf` con artefactos embebidos (`embedfile`), *overfull/underfull* < 5% y cero archivos temporales residuales.
5. Ciclo BRÚJULA `S0..S7` cumplido (incluyendo auditoría adversarial `S5`), listo para aprobación humana `bf approve TATTO-02` y `S8` commit + push a `https://github.com/alonsoalvaradohr/tatto-02-lm555`.

---

## 7. Comando de Registro BRÚJULA v4.0 (`bf start`)
```powershell
E:\alons\Downloads\JardinZen_Digital\bf.cmd start --ticket TATTO-02 --kind BEHAVIORAL_CODE --repo "E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\02_circuito_integrado_lm555" --observed "Andamiaje inicial en 02_circuito_integrado_lm555; 0 capitulos, 0 figuras standalone, 0 simulaciones ejecutadas y sin main.pdf compilado." --desired "Dossier tecnico autocontenido TATTO-02 (LM555 Nivel Silicio) compilado en LuaLaTeX (main.pdf) con KnowledgeBase verificada, demostracion simbolica agnostica, figura maestra vectorial standalone sin colisiones, simulaciones ejecutadas y embebidas ISO 32000-1." --allow "GOAL.md" "PLAN.md" "README.md" "TICKET.md" "main.tex" "KnowledgeBase/" "preamble/" "chapters/" "appendices/" "figures/" "simulations/" "attachments/" --test-cmd "lualatex --interaction=nonstopmode main.tex"
```

---

## 8. Prompt de Arranque para Chat Independiente
```text
Actúa bajo el Hard-Harness **BRÚJULA v4.0** (lee obligatoriamente `C:\Users\alons\.gemini\config\skills\brujula-local-agent\SKILL.md` antes de ejecutar cualquier herramienta de escritura) para ejecutar de principio a fin el tiquete **TATTO-02**: **Circuito Integrado Temporizador LM555 (Arquitectura Interna a Nivel Silicio)**.

### Contexto y Repositorio Exclusivo
- **Repositorio local (tu único sandbox de escritura):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\02_circuito_integrado_lm555`
- **Repositorio GitHub propio:** `https://github.com/alonsoalvaradohr/tatto-02-lm555`
- **Tiquete completo en disco:** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\02_circuito_integrado_lm555\TICKET.md` (léelo primero junto con `GOAL.md`, `PLAN.md` y `AGENTS.md`).
- **Referencia arquitectónica canónica (SOLO LECTURA):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`, `figures/tikz/master_integrated_system.tex`). Replicar exactamente esta filosofía, nivel de rigor, modularidad LuaLaTeX, estética monocromática vectorial, validación cruzada y embebido ISO 32000-1.

### Meta del Dossier (TATTO-02)
Construir un dossier técnico-científico autocontenido (`main.tex` -> `main.pdf` en LuaLaTeX) completamente análogo al Proyecto 01:
1. **Base de Conocimiento (`KnowledgeBase/`):** Investigar y catalogar fuentes primarias autoritativas del tema (`CATALOG_PRIMARY_SOURCES.md` + notas técnicas de síntesis).
2. **Formalización Matemática Agnóstica (`chapters/`):** Demostrar rigurosamente, justificar e interpretar:
   - Divisor resistivo interno: $V_{\mathrm{TH}} = \frac{2}{3}V_{CC}$, $V_{\mathrm{TR}} = \frac{1}{3}V_{CC}$ (con pin CTRL abierto).
   - Dinámica RC de carga/descarga: $v_C(t) = V_{\infty} + (V_0 - V_{\infty}) e^{-t/\tau}$, con $\tau_{\mathrm{ch}} = (R_A + R_B)C$ y $\tau_{\mathrm{dis}} = R_B C$.
   - Modo Monoestable: $T_{\mathrm{pulse}} = R_A C \ln(3) \approx 1.0986\,R_A C$.
   - Modo Astable: $t_H = (R_A + R_B)C \ln(2)$, $t_L = R_B C \ln(2)$, $f = \frac{1}{(R_A + 2R_B)C \ln(2)}$, $D = \frac{R_A + R_B}{R_A + 2R_B}$.
   - Lógica del Flip-Flop SR, etapa de descarga $Q_{\mathrm{dis}}$ y driver de salida tótem-pole (análisis de saturación y márgenes de corriente).
3. **Figura / Diagrama Maestro Agnóstico (`figures/tikz/`):** Esquemático maestro unificado en CircuiTikZ (`standalone`, estándar IEEE Std 315, monocromático, 100% ortogonal Manhattan, cero colisiones, capas PGF `background`/`main`/`foreground`) que desglose el LM555 a **nivel silicio discreto (transistores BJT reales)**: divisor $3\times R$ interno, comparador de umbral (par diferencial + espejo), comparador de disparo (par diferencial PNP), Flip-Flop SR a nivel transistor, transistor de descarga $Q_{\mathrm{dis}}$, etapa de salida push-pull/tótem-pole y red externa paramétrica ($R_A, R_B, C, V_{CC}$), acompañado de formas de onda analíticas en capa `background` ($v_C(t)$, $v_{\mathrm{out}}(t)$, umbrales $\frac{1}{3}V_{CC}$ y $\frac{2}{3}V_{CC}$) y bloque de ecuaciones agnósticas integradas.
4. **Gemelos Digitales y Pruebas Paramétricas (`simulations/`):** Gemelos digitales 1:1 en `simulations/spice/` (netlist SPICE3f5/NGSPICE a nivel transistor BJT del núcleo interno LM555 + testbenches paramétricos `.param` para astable y monoestable bajo múltiples combinaciones de $V_{CC}, R_A, R_B, C$, con `.options method=gear` y `uic`) y `simulations/matlab/` (modelo diferencial DAE `ode23t` o Simscape + script de barrido paramétrico demostrando invariancia del factor $\ln(2)$ y $\ln(3)$ y correlación < 5% con teoría y SPICE). Todas las tablas/métricas del PDF deben provenir de salidas reales ejecutadas, probando el agnosticismo con múltiples juegos de parámetros.
5. **Empaquetado ISO 32000-1 (`appendices/A_digital_twins.tex`):** Embeber físicamente todos los scripts/netlists en `main.pdf` vía `embedfile` y compilar sin errores ni `overfull` críticos, purgando archivos temporales (`.aux`, `.log`, `.synctex.gz`).

### Protocolo Obligatorio BRÚJULA v4.0 (`S0..S8`)
1. Ejecuta `E:\alons\Downloads\JardinZen_Digital\bf.cmd preflight` y `E:\alons\Downloads\JardinZen_Digital\bf.cmd status` para localizar la corrida ya registrada del tiquete `TATTO-02`.
2. Sigue estrictamente la secuencia `S0 -> S1 -> S2 -> S3 -> S4 -> S5 (auditoría adversarial multi-proveedor) -> S6 (ejecución frugal dentro de E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\02_circuito_integrado_lm555) -> S7 (verificación, compilación real de main.pdf, inspección visual de la figura compilada y guía HITL)`.
3. **NO auto-apruebes `S7`** ni ejecutes `bf approve`; al completar `S7` con `main.pdf` compilado, tests verdes y revisión visual sin colisiones, detente en el gate HITL entregando la evidencia verificada y los comandos exactos para que Alonso apruebe `S7` y cierre `S8` (commit + push a `https://github.com/alonsoalvaradohr/tatto-02-lm555`).
```
