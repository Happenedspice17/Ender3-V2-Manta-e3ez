<div align="center">

<img src="docs/assets/banner.svg" alt="Ender 3 V2 Klipper" width="100%">

### Configuración Klipper de una Ender 3 V2 con placa BTT Manta E3EZ y extrusor Micro Swiss NG

![Estado](https://img.shields.io/badge/estado-archivado_·_impresora_vendida_nov_2026-6b7280?style=for-the-badge)
![Klipper](https://img.shields.io/badge/Klipper-Mainsail_+_Moonraker-B12F36?style=for-the-badge)
![MCU](https://img.shields.io/badge/MCU-STM32G0B1-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Licencia](https://img.shields.io/badge/licencia-GPL_v3-blue?style=for-the-badge)

</div>

> 🗄️ **Repo de referencia.** La impresora se vendió en noviembre de 2026; la config ya no se mantiene (último cambio: 1 abr 2024). Sirve como base para otra cartesiana con Klipper.

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Resumen de la máquina](#-resumen-de-la-máquina)
- [Cómo reutilizarla](#-cómo-reutilizarla)
- [Estructura](#-estructura)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
Los archivos de `~/printer_data/config` de la Ender 3 V2 con Klipper: máquina, macros de inicio/fin, mallado adaptativo (KAMP), servidor Moonraker y cámara (crowsnest).

```mermaid
flowchart LR
  M[Mainsail] <--> R[Moonraker<br/>moonraker.conf]
  R <--> K[Klipper<br/>printer.cfg]
  K --> P[macros.cfg]
  K --> A[KAMP_Settings.cfg]
  K -- USB --> B[Manta E3EZ<br/>STM32G0B1 · 4× TMC2209]
  C[crowsnest.conf] --> M
```

## 🛠️ Resumen de la máquina
| Parámetro | Valor |
|---|---|
| Cinemática | cartesiana · `max_velocity` 300 · `max_accel` 5000 |
| Área (X × Y × Z) | 245 × 235 × 250 mm |
| Drivers | TMC2209 en X, Y, Z y extrusor |
| Extrusor | Micro Swiss NG · `rotation_distance` 8 |
| Termistores | EPCOS 100K B57560G104F (hotend y cama) |
| Sonda | BLTouch (offset −48, −10) · malla 5×5 bicúbica |
| Input shaper | X mzv 87.6 Hz · Y mzv 42.2 Hz |
| Macros | `START_PRINT`, `END_PRINT`, PID del hotend (215/220 °C) y cama (65 °C) |

## ♻️ Cómo reutilizarla
1. Copia los `.cfg`/`.conf` a `~/printer_data/config/` de la nueva máquina.
2. Cambia `serial:` en `[mcu]` por el de tu placa (`ls /dev/serial/by-id/`).
3. Ajusta límites, `rotation_distance`, offsets de la sonda y `z_offset` (`PROBE_CALIBRATE`).
4. Repite PID e input shaper: los valores de arriba son de esta impresora.

## 🗂️ Estructura
```
printer.cfg        máquina: MCU, steppers, TMC2209, calentadores, sonda, malla, shaper
macros.cfg         START_PRINT, END_PRINT y PID
KAMP_Settings.cfg  mallado adaptativo y Smart Park
moonraker.conf     servidor, update_manager, timelapse
crowsnest.conf     cámara
tools/mapa.py      mapa del repo para Claude (MAPA.md)
```

## 🤖 Para Claude y otras IAs
Lee [`MAPA.md`](MAPA.md) y [`CLAUDE.md`](CLAUDE.md). Repo archivado: no lo actualices salvo que se pida.

## 📄 Licencia
[GPL v3](LICENSE).
