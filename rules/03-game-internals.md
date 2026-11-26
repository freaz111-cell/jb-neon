# GAME INTERNALS & OVERLAY ARCHITECTURE

Standards für Spiel-Engines, World-To-Screen Projektion und DirectX Overlays.

## 1 · DirectX 11 / ImGui Overlay
- Transparentes Overlay-Fenster mit Win32 Extended Styles:
  `WS_EX_TOPMOST | WS_EX_TRANSPARENT | WS_EX_LAYERED`
- DWM Glass-Composition aktivieren via `DwmExtendFrameIntoClientArea`.
- SwapChain initialisieren (`DXGI_SWAP_CHAIN_DESC`), RenderTargetView binden.
- Saubere ImGui DirectX 11 Initialisierung (`ImGui_ImplWin32_Init`, `ImGui_ImplDX11_Init`).
- ResizeBuffers Handling bei Fensteränderungen des Zielspiels.

## 2 · 4x4 ViewMatrix & World-To-Screen (W2S)
Projektion von 3D-Weltkoordinaten in 2D-Bildschirmkoordinaten:

$$\begin{pmatrix} x_{clip} \\ y_{clip} \\ z_{clip} \\ w_{clip} \end{pmatrix} = M_{view\_proj} \begin{pmatrix} x_{world} \\ y_{world} \\ z_{world} \\ 1 \end{pmatrix}$$

- **Kamera-Clipping-Prüfung:**
  Wenn $w_{clip} < 0.001f$, befindet sich der Punkt hinter der Kamera $\rightarrow$ `return false;`.
- **NDC Transformation:**
  $$x_{ndc} = \frac{x_{clip}}{w_{clip}}, \quad y_{ndc} = \frac{y_{clip}}{w_{clip}}$$
- **Viewport Mapping:**
  $$x_{screen} = \left(\frac{x_{ndc} + 1.0f}{2.0f}\right) \cdot \text{Width}$$
  $$y_{screen} = \left(\frac{1.0f - y_{ndc}}{2.0f}\right) \cdot \text{Height}$$

## 3 · Engine Schemas & Traversal
- **Unreal Engine 4/5:**
  `GWorld` $\rightarrow$ `OwningGameInstance` $\rightarrow$ `LocalPlayers[0]` $\rightarrow$ `PlayerController` $\rightarrow$ `AcknowledgedPawn`.
  Actors-Liste via `PersistentLevel->Actors`. Position via `RootComponent->RelativeLocation`.
- **Unity IL2CPP:**
  Offsets aus Dumper (GameAssembly.dll). Static Singletons via Modulbasis + RVA.
- **Source 2:**
  Schema-System Offsets, `CEntitySystem` Entity-Loop, ViewMatrix aus `client.dll`.
