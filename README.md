# Guía del firmware Mini-Radio (V4) para ATS-Mini

Guía de usuario en español del firmware personalizado para el receptor de bolsillo
**ATS-Mini** (ESP32-S3 + SI4735/SI4732): escucha de **FM · AM · SSB** y decodificación de
**RTTY · CW · SSTV · WeFax** directamente desde la antena telescópica.

Revisada el **21 de diciembre de 2026** con la última versión publicada del firmware (noviembre de 2026).
El autor puso en pausa el desarrollo en diciembre de 2026.

> **Nota:** esta es una versión traducida y reorganizada de la guía original de H.J. Berndt:
> <http://www.hjberndt.de/dvb/pocketSI4735DualCoreDecoder.html>

## 🌐 Web

Publicada con GitHub Pages: <http://eduardominguez.es/hjberndt-ats-mini-spanish/>

## Contenido

- `index.html` — la guía completa (web estática).
- `styles.css` — estilos de la página (tema claro y oscuro).
- `img/` — imágenes y capturas.

## Temas que cubre

- **Empezar:** instalación, versiones disponibles y primeros pasos.
- **Escuchar:** FM, AM/onda corta, SSB y formas de sintonizar (Fast Tune, NumPad, SEEK).
- **Decodificar:** RTTY, Morse, imágenes SSTV, mapas WeFax y balizas IBP.
- **Explorar y conectar:** cascadas, escáneres, espectro de audio, EiBi, analizador tinySA,
  archivos y control remoto por USB o BLE.
- **Referencia:** menú, códigos Backlight, valores SoftMute, solución de problemas e historial.

## Fuentes

- [Página original de H.J. Berndt](http://www.hjberndt.de/dvb/pocketSI4735DualCoreDecoder.html) (alemán)
- [Wellenplan](https://valentinvieriu.github.io/wellenplan/receivers/ats-mini-berndt/) (inglés)
- [ATS Mini Berndt Web Flasher](https://ats-mini-berndt-web-flasher.netlify.app/documentation/) (inglés y francés)

## Uso local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
python3 -m http.server 8000
# luego abre http://localhost:8000
```

## Licencia

Guía de usuario no oficial de la comunidad, traducida y reorganizada a partir del
[original de H.J. Berndt](http://www.hjberndt.de/dvb/pocketSI4735DualCoreDecoder.html).
ATS-Mini y los chips SI4735/SI4732 pertenecen a sus respectivos fabricantes.
