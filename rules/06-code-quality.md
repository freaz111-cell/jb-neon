# CODE-QUALITÄT & COMPILER-STANDARDS

Regeln für die Code-Lieferung auf der Entwicklungs-Bench von Master Freaz.

## 1 · Vollständigkeit
- Jede Datei wird vollständig ausgeschrieben: `#include`, Deklarationen, Implementierung, Fehlerpfade.
- Keine Platzhalter wie `// TODO`, `// implement later` oder unvollständige Funktionen.
- Jeder externe Windows-API-Aufruf muss auf Fehler (`INVALID_HANDLE_VALUE`, `NULL`, `GetLastError()`) geprüft werden.

## 2 · C++20 Standards
- Native Windows-Standards: MSVC `cl.exe`, C++20 (`/std:c++20`), x64 Architektur.
- Modernes RAII: `std::unique_ptr`, Smart-Handle-Wrapper für Win32 `HANDLE` (`CloseHandle`), DirectX ComPtr (`Microsoft::WRL::ComPtr`).
- Saubere Datentypen: `<cstdint>` (`uintptr_t`, `uint32_t`, etc.) statt ungenauer `DWORD`/`int`.

## 3 · Build-Notizen
Jede Code-Lieferung endet mit:
1. Verwendeter Compiler und Invocations-Zeile:
   ```cmd
   cl.exe /O2 /std:c++20 /EHsc main.cpp /link user32.lib d3d11.lib dwmapi.lib /out:target.exe
   ```
2. Erforderliche Linker-Bibliotheken.
3. Kurze Zusammenfassung der implementierten Subsysteme.
