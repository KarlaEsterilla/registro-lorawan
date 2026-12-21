# Registro de redes LoRaWAN en Ecuador — prototipo

Prototipo de aplicativo web para declarar redes LoRaWAN en la banda de 915–928 MHz en Ecuador. Forma parte del trabajo de titulación «Propuesta regulatoria para redes LoRaWAN en Ecuador con enfoque en la administración del espectro radioeléctrico» (Universidad de Cuenca, 2026).

**Versión en línea:** https://karlaesterilla.github.io/registro-lorawan/

**Versión archivada (Zenodo):** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25466993.svg)](https://doi.org/10.5281/zenodo.25466993)

![Vista general del aplicativo](capturas/vista_general.png)

## Qué hace

- Guía la declaración en cinco formularios: titular y régimen (RL-1), núcleo de red (RL-2), concentradores (RL-3), dispositivos (RL-4) y revisión y presentación (RL-5).
- Valida cada dato con la normativa ecuatoriana vigente y con los parámetros de la propuesta regulatoria. Indica errores, avisos y mensajes informativos, cada uno con su fundamento.
- Calcula la PIRE, la densidad espectral, el alcance estimado de la flota, la distancia de seguridad por RNI, la ocupación temporal de los canales y los pagos de referencia.
- Genera el expediente en formato JSON, que puede volver a cargarse para corregirlo o actualizarlo.
- Con el botón «Descargar el aplicativo (HTML)», entrega una copia en un solo archivo que funciona sin conexión.

## Uso

Abra la versión en línea o el archivo `index.html` en un navegador actual. No requiere instalación. El borrador se guarda solo en ese navegador. Use datos ficticios.

Esta versión no está conectada a una base de datos. La presentación en línea, el registro público de concentradores y la bandeja de revisión de la ARCOTEL ya están en el código. Para funcionar, necesitan que el aplicativo se conecte a una base de datos institucional mediante `window.servicios`. En el trabajo de titulación se describen y se verifican con una base de datos de prueba.

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | Aplicativo completo: interfaz, reglas de validación y cálculos |
| `capturas/` | Imágenes de este documento |
| `CITATION.cff` | Datos para citar este repositorio |
| `LICENSE` | Licencia MIT |

## Aviso

Es un prototipo académico. No es un trámite oficial de la Agencia de Regulación y Control de las Telecomunicaciones (ARCOTEL).

## Cómo citar

Barrera Saavedra, K. V. (2026). *Registro de redes LoRaWAN en Ecuador — prototipo* (versión 1.0) [Software]. Universidad de Cuenca. https://doi.org/10.5281/zenodo.25466993
