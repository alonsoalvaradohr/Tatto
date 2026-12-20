# GOAL.md

## 1. META PRINCIPAL DEL ECOSISTEMA (OVERALL GOAL)
**Objetivo Estratégico:** Operar el monorepo `Tatto` como un entorno unificado de **síntesis documental, formalización matemática, graficación vectorial determinista y validación computacional reproducible** para proyectos de electrónica, ingeniería de control y física matemática.

Cada subproyecto alojado en `Tatto` debe producir un **dossier técnico modular y auto-contenido** compilado en **LuaLaTeX** (`main.pdf`), respaldado por:
- **Artefactos gráficos vectoriales deterministas** (`TikZ` / `CircuiTikZ` / `PGFPlots`) compilables de forma independiente (`standalone`), con rigor geométrico y separación explícita de capas PGF.
- **Formalización analítica simbólica y agnóstica** (sin magnitudes arbitrarias quemadas en el modelo teórico ni en los diagramas canónicos).
- **Gemelos digitales o scripts de verificación reproducibles** (SPICE, MATLAB/Simscape o Python/SymPy/SciPy según el dominio) embebidos en el PDF final bajo el estándar **ISO 32000-1** (`embedfile`).

## 2. CRITERIOS DE ÉXITO POR PROYECTO (VERIFIABLE END STATE)
Un subproyecto dentro de `Tatto/<proyecto>/` se considerará `DONE` única y exclusivamente cuando el **Auditor Agent** emita `[FINAL_PASS]` verificando las siguientes cinco métricas agnósticas:

- **Métrica 1 (Fase 0 — Base de Conocimiento):** Existencia verificable de `<proyecto>/KnowledgeBase/` poblado con fuentes primarias autoritativas y catalogadas (manuales oficiales, literatura técnica, notas de aplicación o referencias matemáticas verificadas).
- **Métrica 2 (Determinismo Geométrico y Normativo):** El 100% de las figuras vectoriales en `<proyecto>/figures/tikz/` compilan limpiamente en modo `standalone`, respetan la normativa de su dominio (p. ej., IEEE Std 315 en circuitos, bloques ortogonales en control, notación tensorial/vectorial canónica en física), mantienen trazado limpio sin colisiones y separan anotaciones/instrumentación en capas PGF (`background` / `main` / `foreground`).
- **Métrica 3 (Agnosticismo Paramétrico y Rigor Simbólico):** Ningún modelo teórico ni diagrama canónico contiene constantes numéricas quemadas que destruyan la generalidad de la ley física o topología. La parametrización numérica se confina a bancos de prueba explícitos.
- **Métrica 4 (Validación Computacional / Simbólica):** Existencia de al menos un artefacto ejecutable en `<proyecto>/simulations/` (netlist `.cir`, script `.m` o verificación numérica/simbólica `.py`) con correspondencia biunívoca 1:1 con el modelo documentado, capaz de ejecutarse sin errores ni contradicciones con las tablas o gráficas del dossier.
- **Métrica 5 (Arquitectura Modular y Empaquetado Vivo):** `<proyecto>/main.tex` compila limpiamente con **LuaLaTeX** integrando preámbulos modulares, capítulos (`wrapper + body`), figuras `standalone` y anexos embebidos (`ISO 32000-1`), manteniendo desbordamientos controlados (*overfull/underfull* < 5%).

## 3. RESTRICCIONES RÍGIDAS (HARD CONSTRAINTS)
- **Aislamiento de Sistema de Archivos (Sandbox):** Lectura externa permitida únicamente para investigación de fuentes técnicas. **TODA ESCRITURA, MODIFICACIÓN, MOVIMIENTO O BORRADO QUEDA ESTRICTAMENTE CONFINADA A LA RAÍZ DEL REPOSITORIO:** `E:\OneDrive\08_Boveda_Historica_y_Archivos_Previos\Proyectos_Historicos_y_Disenos\Tatto`.
- **Aislamiento entre Proyectos:** Cada proyecto es autónomo dentro de su propia carpeta numerada (`01_*`, `02_*`, etc.) y debe mantener rutas relativas internas autocontenidas.
- **Flujo Atómico por Capítulo/Módulo:** `Investigación -> Documentación -> Ejecución Vectorial (TikZ) -> Validación Computacional -> Auditoría`.
- **Compuerta Anti-Alucinación:** Prohibido fabricar métricas, citas, teoremas o resultados de simulación no verificados. Toda cifra en tablas del dossier debe coincidir con la salida real del código en `simulations/`.

## 4. CONDICIONES DE PARADA Y PIVOTE (STOP & PIVOT CONDITIONS)
- **Stop (Success):** Todos los artefactos del proyecto objetivo existen, son coherentes entre sí y el Auditor emite `[FINAL_PASS]`.
- **Pivot (Recovery):** Ante `Fatal Error` o `Capacity Exceeded` en LuaLaTeX, modularizar la figura en `standalone`, habilitar externalización TikZ si aplica, purgar archivos auxiliares (`.aux`, `.log`, `.synctex.gz`) y reintentar. Si un subcomponente acumula 3 rechazos `[FAIL]`, escalar al Orquestador para pivote arquitectónico o arbitraje humano.
