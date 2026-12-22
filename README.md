<p align="center">
  <img src="assets/banner.png" alt="Anemos ANY1: electric fixed-wing tilt-rotor VTOL UAV" width="100%">
</p>

# Anemos Aircraft

**Anemos Aircraft** is a student aircraft design team at Selçuk University in Konya, Türkiye ([anemosaircraft.com](https://anemosaircraft.com)). We design, build, and flight-test small electric fixed-wing VTOL UAVs that take off and land vertically without a runway and cruise on a wing.

This repository holds the public overview of **ANY1**. Our public brand assets live in [`Anemos-Aircraft/brand-public`](https://github.com/Anemos-Aircraft/brand-public).

---

## Anemos ANY1

ANY1 is a modular electric tilt-tricopter VTOL UAV developed for **TEKNOFEST 2027** (*Uluslararası İHA — Serbest Görev*).

- **Airframe & propulsion:** Two front wing-mounted rotors tilt from vertical (hover) to horizontal (cruise). A third fixed lift motor on the carbon tail boom ahead of the V-tail operates only during hover and transition; in forward flight it stops and aligns with the airflow. Landing gear is a fixed tricycle configuration.
- **Mission & payload:** Post-wildfire hotspot monitoring using nadir LWIR thermal and RGB cameras, combined with off-grid `LoRa` crew safety alerts. A modular payload bay at the centre of gravity supports swapping mission and mapping payloads.

## Technical Specifications

| Parameter | Value |
|---|---|
| Configuration | Electric tilt-tricopter VTOL, V-tail on carbon boom, fixed tricycle landing gear |
| Wingspan | `2.944 m` (`2 944 mm`) |
| Overall length | `1.562 m` (`1 562 mm`) |
| Wing area / Airfoil | `0.589 m²` (`SD7062`) |
| Take-off mass | `MTOW ≤ 10 kg` |
| Payload bay | Swappable bay on centre of gravity, up to `1.0 kg` |
| Cruise speed | `19 m/s` (`68 km/h`) |
| Endurance | `60+ min` target (`80–88 min` cruise analysis at `8.1 kg`; `120+ min` target for the long-range mapping configuration) |
| Propulsion | `3 ×` brushless electric motors, `17″` carbon propellers |
| Battery | `12S` Li-ion |
| Avionics & flight control | `ArduPilot`, onboard mission computer, CAN bus, `LoRa 869 MHz` crew link, `Remote ID` |
| Operating envelope | Wind up to `13 m/s`, field elevation up to `1 500 m`, `−10…+40 °C`, `IP53` |
| Field assembly | Target `≤ 15 min` from a transport case with basic hand tools; field fasteners are marked red, the battery cover opens without tools |
| Nose camera | Behind a window flush with the fuselage skin |
| Competition | `TEKNOFEST 2027` (`Uluslararası İHA — Serbest Görev`) |

> **Note:** Figures reflect design-stage engineering estimates; final specifications will be confirmed through ground and flight testing.

## Brand Kit & Media

Logos (`SVG`/`PNG`/`PDF`), brandbook v1.0, color tokens, SIL OFL fonts, templates, and wallpapers are published in [`Anemos-Aircraft/brand-public`](https://github.com/Anemos-Aircraft/brand-public). For press inquiries and media materials, see [anemosaircraft.com/press](https://anemosaircraft.com/press/).

---

**Website:** [anemosaircraft.com](https://anemosaircraft.com) · **Contact:** [team@anemosaircraft.com](mailto:team@anemosaircraft.com)
