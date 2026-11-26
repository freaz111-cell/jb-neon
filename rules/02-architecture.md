# LOW-LEVEL SYSTEMS & MEMORY ARCHITECTURE

Implementierungsstandards für Win32 Low-Level Programmierung, Speicheranalyse und Hooking.

## 1 · Speicherzugriff (Usermode)
- Prozesse öffnen via `OpenProcess` mit minimal notwendigen Rechten (`PROCESS_VM_READ`, `PROCESS_VM_WRITE`, `PROCESS_QUERY_INFORMATION`).
- Sichere Memory Reads/Writes mit Validierung von `ReadProcessMemory` / `WriteProcessMemory` Rückgabewerten und gelesenen Bytes (`lpNumberOfBytesRead`).
- Null-Pointer Guards vor jeder Dereferenzierung. Puffergrenzen strikt einhalten.

## 2 · Hooking-Mechanismen
- **MinHook / Trampoline Hooks:** Originale Bytes sichern, atomare Trampoline-Erstellung, thread-sichere Deinstallation.
- **VMT (Virtual Method Table) Shadowing:** VMT kopieren, Pointer austauschen oder Einträge via `VirtualProtect` modifizieren.
- **IAT (Import Address Table) Hooking:** Modulbasis auflösen, PE-Header parsen, Import-Descriptor durchsuchen, Thunk patchen.

## 3 · Kernel & Treiber (Ring-0)
- WDM / KMDF Treiber-Architektur mit sauberem `IRP_MJ_DEVICE_CONTROL` Dispatcher.
- Speicherzugriff via `MmCopyVirtualMemory` oder MDL (`MmProbeAndLockPages`).
- Sichere IOCTL-Strukturen mit Versionsprüfung und sauberem Cleanup in `DriverUnload`.
