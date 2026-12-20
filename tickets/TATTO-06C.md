# TICKET TATTO-06C — Ecuaciones Covariantes de Maxwell (Cono de Luz Punteado): Máxima Tipografía + 12 Ecuaciones Individuales (300 dpi PNG)

- **BRÚJULA Run ID:** `RUN-20261219-be809b8d`
- **Proyecto:** `06_ecuaciones_maxwell_diferencial`
- **Alcance estricto:**
  - `figures/tikz/maxwell_lightcone_{math_clean,overlay}.{tex,pdf}` (`maxwell_lightcone_clean.{tex,pdf}` intacto con 0 glifos de texto)
  - `figures/renders/maxwell_lightcone_{clean,math_clean,overlay}.png` (300 dpi)
  - `figures/tikz/equations/eq_01..12.{tex,pdf}`
  - `figures/renders/equations/eq_01..12.png` (300 dpi)
- **Criterios Cero Tolerancia:**
  1. Máximo tamaño tipográfico posible en `maxwell_lightcone_math_clean` sin colisión alguna con el cono punteado (`maxwell_lightcone_clean`), entre ecuaciones ni con los bordes del lienzo `22.0 x 16.0 cm`.
  2. MediaBox 1:1 idéntico (`623.622 x 453.543 pt`, $\Delta = 0.000\text{ pt}$) y registro de superposición exacto (`0.000 pt`, `outer sep=0`).
  3. Tinta monocromática pura (`0 G / 0 g`, `max_RGB_spread = 0`) y 12 PNGs individuales a 300 dpi (horizontal $0^\circ$, 1 por ecuación incluyendo $I_1$ e $I_2$ por separado).
  4. Cero archivos temporales residuales y dossier `main.pdf` intacto.
