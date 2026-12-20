# TIQUETE BRÚJULA v4.0: `TATTO-08` — Demostración Formal del Análisis de Fourier (Series y Transformada)

| Campo | Valor |
| :--- | :--- |
| **ID de Tiquete** | `TATTO-08` |
| **Proyecto** | `08_demostracion_fourier` |
| **Dominio** | Física Matemática / Análisis Armónico y Señales |
| **Repositorio Local** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\08_demostracion_fourier` |
| **Repositorio GitHub** | `https://github.com/alonsoalvaradohr/tatto-08-demostracion-fourier` |
| **Referencia Canónica** | `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`) |
| **Hard-Harness** | BRÚJULA v4.0 (`S0..S8`, auditoría adversarial `S5` obligatoria, gate HITL `S7`) |

---

## 1. Objetivo y Filosofía (Análogo al Proyecto 01)
Crear un dossier científico-técnico completo, autocontenido, paramétricamente agnóstico y reproducible en **LuaLaTeX** (`main.pdf`), respaldado por fuentes primarias (`KnowledgeBase/`), una figura maestra vectorial determinista (`figures/tikz/`) y scripts ejecutables de verificación simbólica/numérica (`simulations/`) embebidos dentro del propio PDF mediante **ISO 32000-1 (`embedfile`)**.

---

## 2. Cuerpo Analítico y Ecuaciones Objetivo (100% Agnósticas)
- Ortogonalidad en $L^2([-T/2, T/2])$: $\frac{1}{T}\int_{-T/2}^{T/2} e^{i n \omega_0 t} e^{-i m \omega_0 t}\,dt = \delta_{nm}$, con $\omega_0 = \frac{2\pi}{T}$.
- Serie de Fourier (trigonométrica y exponencial compleja): $f(t) = \sum_{n=-\infty}^{\infty} c_n e^{i n \omega_0 t}$, $c_n = \frac{1}{T}\int_{-T/2}^{T/2} f(t) e^{-i n \omega_0 t}\,dt$.
- Paso al límite $T\to\infty$ ($\Delta\omega = \frac{2\pi}{T} \to d\omega$) hacia la Transformada de Fourier: $\hat{f}(\omega) = \int_{-\infty}^{\infty} f(t) e^{-i\omega t}\,dt$ y síntesis $f(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} \hat{f}(\omega) e^{i\omega t}\,d\omega$.
- Teoremas fundamentales: Convergencia (condiciones de Dirichlet y fenómeno de Gibbs), Convolución $\widehat{f*g} = \hat{f}\cdot\hat{g}$, Diferenciación $\widehat{f^{(k)}}(\omega) = (i\omega)^k \hat{f}(\omega)$ e Identidad de Parseval-Plancherel $\int_{-\infty}^{\infty}|f(t)|^2 dt = \frac{1}{2\pi}\int_{-\infty}^{\infty}|\hat{f}(\omega)|^2 d\omega$.

---

## 3. Especificación de la Figura / Diagrama Maestro Agnóstico
Gráfico maestro vectorial en TikZ + PGFPlots (`standalone`, monocromático, cero colisiones, capas PGF `background`/`main`/`foreground`) ilustrando en una sola composición agnóstica la dualidad tiempo-frecuencia: descomposición de una señal periódica en armónicos $c_n e^{in\omega_0 t}$ en proyección isométrica tiempo-frecuencia-amplitud, transición visual del espectro discreto ($T$ finito) al espectro continuo ($T\to\infty$), fenómeno de Gibbs en sumas parciales $S_N(t)$, conservación energética de Parseval y bloque formal de ecuaciones.

---

## 4. Gemelos Digitales y Pruebas de Agnosticismo Paramétrico
Verificación simbólica y numérica en `simulations/python/` (Python + SymPy + NumPy/FFT) y `simulations/matlab/` (MATLAB `.m`): verificar simbólicamente la ortogonalidad, el teorema de convolución y transformadas canónicas (pulso rectangular-sinc, gaussiana, exponencial bilateral); validar numéricamente convergencia $L^2$, sobreimpulso exacto de Gibbs ($\approx 8.95\%$) e identidad de Parseval bajo múltiples períodos $T$ y señales parametrizadas.

---

## 5. Fuentes Primarias Iniciales Recomendadas (`KnowledgeBase/`)
- Stein & Shakarchi — *Fourier Analysis: An Introduction* (Princeton Lectures)
- Bracewell, R. N. — *The Fourier Transform and Its Applications*
- Oppenheim, Willsky & Nawab — *Signals and Systems*

---

## 6. Criterios de Aceptación (Gate `S7` HITL)
1. `KnowledgeBase/` poblado con catálogo de fuentes verificadas y notas técnicas.
2. `figures/tikz/` compila en modo `standalone` bajo LuaLaTeX con 0 colisiones visuales (inspección visual del PDF/PNG renderizado) y capas PGF separadas.
3. Scripts en `simulations/` se ejecutan sin errores y prueban agnosticismo paramétrico bajo múltiples juegos de parámetros; las métricas en tablas de `main.pdf` coinciden 1:1 con salidas reales.
4. `main.tex` compila limpiamente en LuaLaTeX a `main.pdf` con artefactos embebidos (`embedfile`), *overfull/underfull* < 5% y cero archivos temporales residuales.
5. Ciclo BRÚJULA `S0..S7` cumplido (incluyendo auditoría adversarial `S5`), listo para aprobación humana `bf approve TATTO-08` y `S8` commit + push a `https://github.com/alonsoalvaradohr/tatto-08-demostracion-fourier`.

---

## 7. Comando de Registro BRÚJULA v4.0 (`bf start`)
```powershell
E:\alons\Downloads\JardinZen_Digital\bf.cmd start --ticket TATTO-08 --kind BEHAVIORAL_CODE --repo "E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\08_demostracion_fourier" --observed "Andamiaje inicial en 08_demostracion_fourier; 0 capitulos, 0 figuras standalone, 0 simulaciones ejecutadas y sin main.pdf compilado." --desired "Dossier tecnico autocontenido TATTO-08 (Demostración Fourier) compilado en LuaLaTeX (main.pdf) con KnowledgeBase verificada, demostracion simbolica agnostica, figura maestra vectorial standalone sin colisiones, simulaciones ejecutadas y embebidas ISO 32000-1." --allow "GOAL.md" "PLAN.md" "README.md" "TICKET.md" "main.tex" "KnowledgeBase/" "preamble/" "chapters/" "appendices/" "figures/" "simulations/" "attachments/" --test-cmd "lualatex --interaction=nonstopmode main.tex"
```

---

## 8. Prompt de Arranque para Chat Independiente
```text
Actúa bajo el Hard-Harness **BRÚJULA v4.0** (lee obligatoriamente `C:\Users\alons\.gemini\config\skills\brujula-local-agent\SKILL.md` antes de ejecutar cualquier herramienta de escritura) para ejecutar de principio a fin el tiquete **TATTO-08**: **Demostración Formal del Análisis de Fourier (Series y Transformada)**.

### Contexto y Repositorio Exclusivo
- **Repositorio local (tu único sandbox de escritura):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\08_demostracion_fourier`
- **Repositorio GitHub propio:** `https://github.com/alonsoalvaradohr/tatto-08-demostracion-fourier`
- **Tiquete completo en disco:** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\08_demostracion_fourier\TICKET.md` (léelo primero junto con `GOAL.md`, `PLAN.md` y `AGENTS.md`).
- **Referencia arquitectónica canónica (SOLO LECTURA):** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\01_circuito_transformador_regulador_lineal` (`main.pdf`, `main.tex`, `preamble/`, `chapters/06_integrated_system_body.tex`, `appendices/A_digital_twins.tex`, `figures/tikz/master_integrated_system.tex`). Replicar exactamente esta filosofía, nivel de rigor, modularidad LuaLaTeX, estética monocromática vectorial, validación cruzada y embebido ISO 32000-1.

### Meta del Dossier (TATTO-08)
Construir un dossier técnico-científico autocontenido (`main.tex` -> `main.pdf` en LuaLaTeX) completamente análogo al Proyecto 01:
1. **Base de Conocimiento (`KnowledgeBase/`):** Investigar y catalogar fuentes primarias autoritativas del tema (`CATALOG_PRIMARY_SOURCES.md` + notas técnicas de síntesis).
2. **Formalización Matemática Agnóstica (`chapters/`):** Demostrar rigurosamente, justificar e interpretar:
   - Ortogonalidad en $L^2([-T/2, T/2])$: $\frac{1}{T}\int_{-T/2}^{T/2} e^{i n \omega_0 t} e^{-i m \omega_0 t}\,dt = \delta_{nm}$, con $\omega_0 = \frac{2\pi}{T}$.
   - Serie de Fourier (trigonométrica y exponencial compleja): $f(t) = \sum_{n=-\infty}^{\infty} c_n e^{i n \omega_0 t}$, $c_n = \frac{1}{T}\int_{-T/2}^{T/2} f(t) e^{-i n \omega_0 t}\,dt$.
   - Paso al límite $T\to\infty$ ($\Delta\omega = \frac{2\pi}{T} \to d\omega$) hacia la Transformada de Fourier: $\hat{f}(\omega) = \int_{-\infty}^{\infty} f(t) e^{-i\omega t}\,dt$ y síntesis $f(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} \hat{f}(\omega) e^{i\omega t}\,d\omega$.
   - Teoremas fundamentales: Convergencia (condiciones de Dirichlet y fenómeno de Gibbs), Convolución $\widehat{f*g} = \hat{f}\cdot\hat{g}$, Diferenciación $\widehat{f^{(k)}}(\omega) = (i\omega)^k \hat{f}(\omega)$ e Identidad de Parseval-Plancherel $\int_{-\infty}^{\infty}|f(t)|^2 dt = \frac{1}{2\pi}\int_{-\infty}^{\infty}|\hat{f}(\omega)|^2 d\omega$.
3. **Figura / Diagrama Maestro Agnóstico (`figures/tikz/`):** Gráfico maestro vectorial en TikZ + PGFPlots (`standalone`, monocromático, cero colisiones, capas PGF `background`/`main`/`foreground`) ilustrando en una sola composición agnóstica la dualidad tiempo-frecuencia: descomposición de una señal periódica en armónicos $c_n e^{in\omega_0 t}$ en proyección isométrica tiempo-frecuencia-amplitud, transición visual del espectro discreto ($T$ finito) al espectro continuo ($T\to\infty$), fenómeno de Gibbs en sumas parciales $S_N(t)$, conservación energética de Parseval y bloque formal de ecuaciones.
4. **Gemelos Digitales y Pruebas Paramétricas (`simulations/`):** Verificación simbólica y numérica en `simulations/python/` (Python + SymPy + NumPy/FFT) y `simulations/matlab/` (MATLAB `.m`): verificar simbólicamente la ortogonalidad, el teorema de convolución y transformadas canónicas (pulso rectangular-sinc, gaussiana, exponencial bilateral); validar numéricamente convergencia $L^2$, sobreimpulso exacto de Gibbs ($\approx 8.95\%$) e identidad de Parseval bajo múltiples períodos $T$ y señales parametrizadas. Todas las tablas/métricas del PDF deben provenir de salidas reales ejecutadas, probando el agnosticismo con múltiples juegos de parámetros.
5. **Empaquetado ISO 32000-1 (`appendices/A_digital_twins.tex`):** Embeber físicamente todos los scripts/netlists en `main.pdf` vía `embedfile` y compilar sin errores ni `overfull` críticos, purgando archivos temporales (`.aux`, `.log`, `.synctex.gz`).

### Protocolo Obligatorio BRÚJULA v4.0 (`S0..S8`)
1. Ejecuta `E:\alons\Downloads\JardinZen_Digital\bf.cmd preflight` y `E:\alons\Downloads\JardinZen_Digital\bf.cmd status` para localizar la corrida ya registrada del tiquete `TATTO-08`.
2. Sigue estrictamente la secuencia `S0 -> S1 -> S2 -> S3 -> S4 -> S5 (auditoría adversarial multi-proveedor) -> S6 (ejecución frugal dentro de E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto\08_demostracion_fourier) -> S7 (verificación, compilación real de main.pdf, inspección visual de la figura compilada y guía HITL)`.
3. **NO auto-apruebes `S7`** ni ejecutes `bf approve`; al completar `S7` con `main.pdf` compilado, tests verdes y revisión visual sin colisiones, detente en el gate HITL entregando la evidencia verificada y los comandos exactos para que Alonso apruebe `S7` y cierre `S8` (commit + push a `https://github.com/alonsoalvaradohr/tatto-08-demostracion-fourier`).
```
