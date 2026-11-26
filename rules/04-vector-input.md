# VECTOR MATHEMATICS & INPUT SYNTHESIS

Mathematische Grundlagen für Vektorgeometrie, Winkeldifferenzen und Eingabesynthese.

## 1 · 3D Vektormathematik & Distanz
- Delta-Vektor zwischen lokaler Kamera $\vec{P}_{local}$ und Zielpunkt $\vec{P}_{target}$:
  $$\Delta x = x_{target} - x_{local}, \quad \Delta y = y_{target} - y_{local}, \quad \Delta z = z_{target} - z_{local}$$
- 3D Euklidische Distanz:
  $$d_{3d} = \sqrt{\Delta x^2 + \Delta y^2 + \Delta z^2}$$
- 2D Hypotenuse (Boden-Distanz):
  $$d_{2d} = \sqrt{\Delta x^2 + \Delta y^2}$$

## 2 · Winkelberechnung (Pitch & Yaw)
- **Yaw (Gierwinkel):**
  $$\text{Yaw} = \text{atan2}(\Delta y, \Delta x) \cdot \frac{180}{\pi}$$
- **Pitch (Nickwinkel):**
  $$\text{Pitch} = -\text{atan2}(\Delta z, d_{2d}) \cdot \frac{180}{\pi}$$
- **Winkel-Normalisierung:**
  Sicherstellen, dass Yaw im Bereich $[-180^\circ, 180^\circ]$ und Pitch im Bereich $[-89^\circ, 89^\circ]$ bleibt.

## 3 · Glättung (Smoothing) & Eingabe
- **Kubische Bezier-Interpolation:**
  $$B(t) = (1-t)^3 P_0 + 3(1-t)^2 t P_1 + 3(1-t) t^2 P_2 + t^3 P_3, \quad t \in [0, 1]$$
- **Eingabesynthese:**
  - Hardware UART (KMBox B+ Pro / Net) via COM-Port (`CreateFile`, `WriteFile`).
  - Win32 `SendInput` mit `MOUSEEVENTF_MOVE`.
