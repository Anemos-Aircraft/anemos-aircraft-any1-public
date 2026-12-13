<p align="center">
  <img src="assets/banner.svg" alt="Anemos Aircraft: electric fixed-wing VTOL UAV" width="100%">
</p>

# Anemos Aircraft

[English](README.md) · [Русский](README.ru.md)

**Anemos Aircraft** is a student aircraft design team at Selçuk University in Konya, Türkiye ([anemosaircraft.com](https://anemosaircraft.com)). We design, build, and flight-test small electric fixed-wing VTOL UAVs that take off and land vertically without a runway and cruise on a wing.

This repository holds the public technical overview of **ANY1**. Our public brand assets and press kit live in [`Anemos-Aircraft/brand-public`](https://github.com/Anemos-Aircraft/brand-public).

---

## Anemos ANY1

ANY1 is a modular electric tilt-tricopter VTOL UAV developed for **TEKNOFEST 2027** (*Uluslararası İHA — Serbest Görev*).

- **Airframe & propulsion:** Two front wing-mounted nacelles tilt via the `TM-2` mechanism from `90°` (hover) and `110°` (vectored yaw/reverse margin) to `0°` (cruise). A third fixed lift motor sits on the carbon tail boom (`Ø25 mm`) ahead of the V-tail and operates only in hover and transition; in forward flight it stops and aligns with the airflow. Landing gear is a fixed tricycle layout (`G`) with a monolithic E-glass leaf spring and a steerable nose wheel.
- **Mission (post-wildfire mop-up & crew safety):** ANY1 surveys burned areas using nadir LWIR thermal (`Tiny1-C`, `256×192`, `f = 4.3 mm`) and RGB cameras, transmits crew safety alerts over `LoRa` (`869.4–869.65 MHz`), and performs brief VTOL drops of autonomous sentinel sensor nodes (`≤ 120 g`, `≥ 48 h` operation) near hazardous hotspots.
- **Modular payload bay:** Mounted near the centre of gravity (`≤ 1.0 kg`, `< 30 s` cassette swap), allowing Stage 2 evolution toward the long-endurance mapping configuration **ANY1-M** (`12S4P`).

## Technical Specifications (G0 Design Freeze)

| Parameter | Value |
|---|---|
| Configuration | Tilt-tricopter VTOL, V-tail on carbon boom (`Ø25 mm`), fixed tricycle gear (`G`) |
| Wingspan | `2.944 m` projected (`2 944 mm`; `3.02 m` unfolded) |
| Wing area / Aspect ratio / MAC | `0.589 m²` (`0.58939 m²`) / `14.70` / `0.2105 m` (`SD7062`, 14%) |
| Overall length | `1.562 m` (`1 562 mm`; fuselage `0.940 m`) |
| Take-off mass (Stage 1, `12S3P`) | `8.14 kg` (`8.142 kg`, 2 sentinel nodes) / `8.32 kg` (`8.322 kg`, 4 sentinel nodes) |
| MTOW limit | `≤ 10.0 kg` (class `İHA1 / M1`) |
| Payload bay | Swappable on CG, up to `1.0 kg` (`0.515 kg` / `0.695 kg` for Mission v2; reload `≤ 30 s`) |
| Cruise speed | `19.0 m/s` TAS (`68.4 km/h`) |
| Speed envelope | Stall `≤ 15.0 m/s` CAS (flaperons `12°`), `V_H ≥ 26.0 m/s` TAS, `V_NE = 28.0 m/s` CAS, `V_D = 35.0 m/s` EAS |
| Cruise endurance (`12S3P`) | `80–88 min` after `180 s` hover with fixed gear (`≥ 60 min` requirement) |
| Stage 2 endurance (`ANY1-M`, `12S4P`) | `≥ 120 min` cruise |
| Propulsion | `3 × T-Motor V505 KV260`, `3 × Flycolor X-Cross HV3 80A` ESC, `17″` carbon propellers (`T-Motor CF 17×5.8` rear) |
| Battery | Stage 1: `12S3P Molicel P50B` (`15 000 mAh`, `628.56 Wh` min / `648 Wh` typ., `2.74 kg`); Stage 2 (`ANY1-M`): `12S4P` (`838.08 Wh` min) |
| Avionics & flight control | `ArduPilot` (`Pixhawk 6C`, QuadPlane), `Raspberry Pi 5`, CAN bus (`3 × CAN-L4-PWM`), `LoRa 869.4–869.65 MHz`, `Remote ID` |
| Operating envelope | Wind up to `13 m/s`, field elevation up to `1 500 m`, `−10…+40 °C`, `IP53` |
| Field assembly | Tool-free in `≤ 15 min` from a `1500 × 600 × 600 mm` transport case |
| Target competition | `TEKNOFEST 2027` (`Uluslararası İHA — Serbest Görev`) |

> **Note:** All figures above reflect the G0 design-freeze baseline (December 2026) and will be verified during ground bench tests and flight trials.

## Brand & Press Kit

Logos (`SVG`/`PNG`/`PDF`), brandbook v1.0, color tokens, SIL OFL fonts, templates, wallpapers, and the ANY1 fact sheet are published in a dedicated repository:

- **GitHub:** [`Anemos-Aircraft/brand-public`](https://github.com/Anemos-Aircraft/brand-public)
- **Web press room:** [anemosaircraft.com/press](https://anemosaircraft.com/press/)

---

**Website:** [anemosaircraft.com](https://anemosaircraft.com) · **Contact:** [team@anemosaircraft.com](mailto:team@anemosaircraft.com)
