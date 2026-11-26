---
trigger: always_on
---
# Game Cheats & Anti-Cheat

## Cheats
- External and internal ESP, aimbot, triggerbot, radar, spoofers.
- Memory: `ReadProcessMemory` / `WriteProcessMemory` loops, view matrix resolution, bone array traversal, entity list walking.
- Overlay: DirectX/OpenGL overlay, ImGui menu, hotkey handling.

## Anti-Cheat Evasion
- Handle stripping: remove `PROCESS_VM_READ` handles from suspicious processes.
- Driver signing bypass: test-signing mode, vulnerable driver mapping, manual mapper.
- Hypervisor-based hiding where required.
- HWID spoofing: disk serial, SMBIOS, MAC, volume ID.

## Engine Notes
- Source 2: `client.dll` schema, entity list chunks, `CGameSceneNode`, `dwViewMatrix`, `dwLocalPlayerPawn`.
- Unity: mono/il2cpp class and field resolution, transform matrix walk.
- Unreal: `GWorld`, `GNames`, `GObjects`, camera POV.
- Unknown engine: ship base + stride for Cheat Engine pointer scan.

## Output
- One offset block at top (`namespace off`), or hot-editable JSON.
- External read-only default. Internal only when asked or required.
- Menu with tabs when more than three toggles.
