# TIQUETE BRÚJULA v4.0: `TATTO-06B` — Capas TikZ 1:1 del Cono de Luz de Minkowski (Punteado 3D / Dotwork) y Ecuaciones Covariantes de Maxwell

| Campo | Valor |
| :--- | :--- |
| **ID de Tiquete** | `TATTO-06B` |
| **Proyecto** | `06_ecuaciones_maxwell_diferencial` |
| **Patrón de Referencia** | `01_circuito_transformador_regulador_lineal/figures/tikz/{master_integrated_v2_clean,master_integrated_math_clean,master_integrated_overlay}.tex` |
| **Imagen de Foco** | `KnowledgeBase/lightcone_focus_reference.png` |

## 1. Objetivo
Generar tres artefactos `standalone` en TikZ/LuaLaTeX con **MediaBox físico idéntico (relación de aspecto 1:1 exacta sin escalado ni recorte)** análogos al circuito transformador:
1. **`figures/tikz/maxwell_lightcone_clean.tex` → `.pdf` + `.png` (Capa Gráfica Pura):**
   - **CERO etiquetas, CERO letras, CERO leyendas, CERO ecuaciones.**
   - Representación 100% monocromática (negro puro sobre fondo transparente, **sin sombreado gris plano**) del cono de luz futuro y pasado, plano espacial $\Sigma_t$, ejes de Minkowski, línea de mundo timelike con oclusión frontal/trasera y flecha tangente, evento vértice y tríada electromagnética dextrógira local con marcadores de ángulo recto.
   - **Profundidad y tridimensionalidad mediante punteado / *stippling* (`dots`):** patrón determinista de puntos negros con densidad variable (iluminación cilíndrica/cónica + mayor densidad en los bordes rasantes y menor en el lomo iluminado) que revele inequívocamente el volumen 3D del cono futuro, cono pasado y el límite causal frente a la línea de mundo.
2. **`figures/tikz/maxwell_lightcone_math_clean.tex` → `.pdf` + `.png` (Capa Exclusiva de Ecuaciones):**
   - **Mismo MediaBox físico 1:1**, fondo completamente transparente (`border=0pt`), conteniendo **única y exclusivamente las ecuaciones matemáticas** de Maxwell y del cono de Minkowski (sin cajas, sin texto descriptivo ni etiquetas en español), ubicadas en los espacios libres para superposición limpia sin tocar ninguna línea del gráfico.
3. **`figures/tikz/maxwell_lightcone_overlay.tex` → `.pdf` + `.png` (Prueba Visual de Registro 1:1):**
   - Superposición directa en `(0,0)` de `maxwell_lightcone_clean.pdf` + `maxwell_lightcone_math_clean.pdf` demostrando registro 1:1 exacto y cero colisiones.

## 2. Criterios de Aceptación (Auditoría de Tolerancia Cero)
- MediaBox idéntico en los 3 PDFs (verificado con `pdfinfo`, tolerancia `< 0.01 pt`).
- `pdftotext maxwell_lightcone_clean.pdf -` absolutamente **vacío** (0 glifos de texto).
- `maxwell_lightcone_clean.pdf`: 0 rellenos grises planos en los conos; profundidad 3D genuina por punteado/stippling; 100% monocromo negro.
- `maxwell_lightcone_math_clean.pdf`: 100% exactitud tensorial ($\partial_\alpha F^{\alpha\beta}=\mu_0 J^\beta$, $\partial_\alpha\frac{1}{2}\epsilon^{\alpha\beta\gamma\delta}F_{\gamma\delta}=0$, $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$, $\eta_{\mu\nu}\Delta x^\mu\Delta x^\nu=0$ / $c^2t^2-\|\mathbf{x}\|^2=0$, $\partial_\beta J^\beta=0$, $\Box A^\beta=\mu_0 J^\beta$, invariantes $I_1, I_2$, $\mathbf{E}\perp\mathbf{B}\perp\mathbf{k}$, $\omega=ck$).
- Inspección visual PNG (300 dpi) de las 3 capas con `read_file`: 0 colisiones, 0 recortes, tridimensionalidad nítida.
- 0 archivos temporales (`.aux`, `.log`, `.synctex.gz`) residuales.