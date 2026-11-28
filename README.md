# VIctory on Intel Arc B580 (Adapted Fork)

> **Адаптированная сборка для видеокарт Intel Arc B580 (Xe2 / Battlemage, 12 ГБ VRAM).**
> Базируется на ветке `VIctory-NVIDIA` (`foxhound`), доработанной для стабильной работы на архитектуре Intel XPU / Wave32 без сброса видеодрайвера (`0x887A0005` / `0x887A0006`).

### Что изменено под Intel Arc B580:
- **Отключён memory-mapped кэш `ID3D12PipelineLibrary`** (`VICTORY_NO_PIPELINE_LIBRARY=1` в `pipeline/library.rs`) — устраняет падение драйвера Intel при фоновой перезаписи файла пайплайнов.
- **Ограничено число потоков компиляции шейдеров до 2** (`pipeline/make.rs`) — предотвращает зависание компилятора драйвера Intel (`igc64.dll`) на тяжёлых Mesh-шейдерах.
- **Запрещён прямой UAV для буфера глубины без colour twin** (`descriptor/host.rs`) — устраняет ошибку недопустимой команды DX12 (`0x887A0006`) на картах Intel Arc.

### Быстрый запуск на Intel Arc B580:
1. Увеличьте таймаут драйвера в реестре Windows (`TdrDelay = 20`, `TdrDdiDelay = 20`) и отключите энергосбережение шины PCI Express.
2. Прогрейте шейдеры один раз перед игрой:
```powershell
\$env:VICTORY_HOST_WAVE = '32'
.\target\release\victory.exe warm
```
3. Запустите игру в профиле Series S с рабочими флагами для B580:
```powershell
\$env:RUST_LOG = 'error'
powershell -ExecutionPolicy Bypass -Command "& '.\scripts\play-nvidia.ps1' -Exe 'ПУТЬ_К_GAME_SCARLETT_MASTER.EXE' -SeriesS -Dlss off -NoFrameGenReady -More @{VICTORY_HOST_WAVE='32'; VICTORY_NO_PIPELINE_LIBRARY='1'; VICTORY_LEAVE_OUT='02384a60fda6f2d0,731a39171b568298,8c8f0165ddd5199d,4cde906781d9b043'}"
```

---

## English Documentation

> **Adapted build for Intel Arc B580 GPUs (Xe2 / Battlemage, 12 GB VRAM).**
> Based on the `VIctory-NVIDIA` (`foxhound`) fork, modified for stable execution on Intel XPU / Wave32 architecture without GPU driver resets (`0x887A0005` / `0x887A0006`).

### Key Changes for Intel Arc B580:
- **Disabled memory-mapped `ID3D12PipelineLibrary` cache** (`VICTORY_NO_PIPELINE_LIBRARY=1` in `pipeline/library.rs`) — prevents Intel driver crashes during background pipeline library file remapping.
- **Limited background shader compilation workers to 2** (`pipeline/make.rs`) — avoids overloading Intel's shader compiler (`igc64.dll`) with heavy Mesh Shaders.
- **Blocked direct UAV creation on depth textures without a colour twin** (`descriptor/host.rs`) — fixes DX12 invalid command crashes (`0x887A0006`) on Intel Arc.

### Quick Start on Intel Arc B580:
1. Increase Windows TDR timeout in Registry (`TdrDelay = 20`, `TdrDdiDelay = 20`) and disable PCI Express Link State Power Management.
2. Warm up shader pipelines once before playing:
```powershell
\$env:VICTORY_HOST_WAVE = '32'
.\target\release\victory.exe warm
```
3. Launch the game in Series S profile with Intel Arc flags:
```powershell
\$env:RUST_LOG = 'error'
powershell -ExecutionPolicy Bypass -Command "& '.\scripts\play-nvidia.ps1' -Exe 'PATH_TO_GAME_SCARLETT_MASTER.EXE' -SeriesS -Dlss off -NoFrameGenReady -More @{VICTORY_HOST_WAVE='32'; VICTORY_NO_PIPELINE_LIBRARY='1'; VICTORY_LEAVE_OUT='02384a60fda6f2d0,731a39171b568298,8c8f0165ddd5199d,4cde906781d9b043'}"
```

---

