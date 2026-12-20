# TICKET TATTO-05C — Control PID 2-DOF + Anti-Windup: Máxima Tipografía + 7 Ecuaciones Individuales (300 dpi PNG)

- **BRÚJULA Run ID:** `RUN-20261219-f5c5b920`
- **Proyecto:** `05_diagrama_control_pid`
- **Alcance estricto:**
  - `figures/tikz/pid_forearm_{clean,math_clean,overlay}.{tex,pdf}`
  - `figures/renders/pid_forearm_{clean,math_clean,overlay}.png` (300 dpi)
  - `figures/tikz/equations/eq_01..07.{tex,pdf}`
  - `figures/renders/equations/eq_01..07.png` (300 dpi)
- **Criterios Cero Tolerancia:**
  1. Máximo tamaño tipográfico posible sin colisiones en `pid_forearm_clean` (bloques, sumadores, signos, etiquetas, puentes ortogonales y bloque de saturación) ni en `pid_forearm_math_clean` (7 ecuaciones a $-45^\circ$).
  2. MediaBox 1:1 idéntico al Proyecto 01 (`1516.535 x 892.913 pt`, $\Delta = 0.000\text{ pt}$) y registro de superposición exacto (`0.000 pt`, `outer sep=0`).
  3. 0 px de solapamiento entre capas, 0 px entre pares de ecuaciones, márgenes holgados en los 4 bordes y tinta monocromática pura (`0 G / 0 g`, `max_RGB_spread = 0`).
  4. 7 imágenes PNG individuales a 300 dpi (horizontal $0^\circ$, 1 por ecuación) con correspondencia algebraica 1:1.
  5. Cero archivos temporales residuales y dossier `main.pdf` intacto.
