# ISS Solar Tracker

Visor 3D de las alas solares de la ISS (SARJ, BGA y potencia por canal) con telemetría pública de NASA en vivo, más un mapa con la posición y la traza orbital.

- **En vivo:** ángulos SARJ/BGA y tensión × corriente de cada canal vía Lightstreamer (`push.lightstreamer.com`, programa `ISSLIVE`). Identificadores tomados del proyecto [ISS Mimic](https://github.com/ISS-Mimic/Mimic).
- **Simulación:** modelo con auto-seguimiento del Sol, ángulo beta ajustable y modo manual (`#sim` en la URL).
- **Posición:** [wheretheiss.at](https://wheretheiss.at/w/developer).

Es un único `index.html`, sin compilación.

## Credits
- Earth imagery: NASA Visible Earth (Blue Marble, Black Marble), via [three-globe](https://github.com/vasturiano/three-globe) (MIT). The ISS model is drawn hugely oversized; altitude/radius ratio is kept real.
- Land outlines for the map: Natural Earth via `world-atlas`.
- Telemetry item IDs: [ISS Mimic](https://github.com/ISS-Mimic/Mimic).
