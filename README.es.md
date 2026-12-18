# XTOOL X100PAD2 — Recuperación e Ingeniería Inversa

[English](README.md) | **Español**

> Proyecto personal de ingeniería inversa: devolver a pleno funcionamiento una tableta de diagnóstico automotriz **XTOOL X100PAD2 abandonada** por el fabricante. Documenta la **reparación legítima de mi propio hardware** — la metodología y el resultado, **no** un exploit listo para usar.

---

## Contexto

La **XTOOL X100PAD2** es una tableta de diagnóstico automotriz basada en Android (corrección de odómetro / tablero de instrumentos, programación de llaves/inmovilizador, diagnóstico multimarca). Tras dejar de recibir soporte, sus **funciones premium dejaron de funcionar offline**: al abrir el odómetro / cluster o una marca premium aparecía **`License exception`**, y el equipo se reportaba como *"no activado"* — aun siendo mi propio hardware, totalmente pagado.

Sin vías oficiales disponibles, dediqué **~4 meses** a hacerle ingeniería inversa para entender *por qué* se bloqueaba y recuperarlo.

## El reto

- Motor nativo en **C++ (cocos2d-x)**, distribuido como librería compartida ARM (Thumb-2, PIC) **sin símbolos** (stripped) de ~15 MB.
- Android 4.4 (KitKat), ARMv7, con root.
- La lógica de licencia/activación es **nativa**, no Java — hubo que rastrearla por desensamblado, no solo por el bytecode de la app.

## Herramientas y metodología

A lo largo del proyecto usé, entre muchas otras:

- **Ghidra** y **radare2** para desensamblado / decompilación
- **capstone** / **keystone** para análisis de bajo nivel y ensamblado
- **ADB** + logcat para observación dinámica en el equipo real
- Análisis estático **y** dinámico para contrastar hallazgos
- Una **app complementaria de Android** que desarrollé como parte del flujo de trabajo

El trabajo fue iterativo: mapear el binario, encontrar el código que decide la activación, confirmar la hipótesis contra datos reales y verificar el arreglo en el equipo.

## Qué encontré (a alto nivel)

- El serial de la tableta (`X100PAD2-NNNNN`) **no** se guarda en un archivo plano — se **deriva del VCI** (la interfaz de comunicación con el vehículo, por Bluetooth) mediante un **desafío/respuesta cifrado**.
- El motor pide una **identidad de 16 bytes** al VCI y la **descifra en dos pasadas** para recuperar el serial ASCII **y** el byte de tipo de equipo.
- Las **funciones premium** (odómetro / cluster, inmovilizador, marcas premium) están protegidas por una **licencia atada criptográficamente a ese serial**. Offline, cualquier discordancia del serial produce **`License exception`**.
- **Reproduje el descifrado** de forma independiente y recuperé el serial correcto a partir de los bytes de identidad — confirmando exactamente cómo funciona el candado.

> **Omitido a propósito:** las claves de descifrado, los offsets exactos, el binario parcheado y cualquier receta paso a paso. Este repositorio es un **caso de estudio de la metodología y el resultado**, no una herramienta para piratear software ni clonar equipos licenciados.

## Resultado

- El motor ahora reporta el serial licenciado correcto (verificado en el log del sistema).
- **El odómetro / tablero de instrumentos, el inmovilizador y la lista completa de marcas vuelven a funcionar, totalmente offline.**
- El equipo se mantiene sin conexión para preservar la reparación (una actualización de la app la sobrescribiría).

## Evidencia

| Antes | Después |
|---|---|
| ![No activado](images/01_before_not_activated.png) | ![Menú desbloqueado](images/04_after_menu_unlocked.png) |
| *"Este dispositivo aún no está activado…"* bloqueando el menú de marcas | Menú completo de marcas/cluster accesible, sin diálogo |

**`License exception` en un módulo premium (antes):**

![License exception](images/02_before_license_exception.png)

**Pantalla de activación mostrando el serial de hardware real (`X100PAD2-22807`):**

![Serial de hardware](images/03_activation_hardware_serial.png)

**Prueba — el motor derivando el serial licenciado (log del sistema):** ver [`images/logcat_serial.txt`](images/logcat_serial.txt)

```
D/XTOOL debug: series = X100PAD2-22676, type = 0x3c
I/CrashReport: [cocos2d-x] set user ID: X100PAD2-22676
```

## Ética y alcance

- Esto es **reparación de mi propio equipo, totalmente pagado**, abandonado por el fabricante.
- No se publica software del fabricante, claves, binarios parcheados ni instrucciones paso a paso de elusión.
- Compartido únicamente como **portafolio técnico / aprendizaje**.

## Aviso

Material con fines educativos y de documentación. Los nombres de productos y marcas son propiedad de sus respectivos dueños. Usa hardware de tu propiedad y cumple las leyes de tu país.

---

*Autor: [imTraed](https://github.com/imTraed)*
