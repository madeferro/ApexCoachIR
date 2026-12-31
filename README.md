# ApexCoachIR

**Tu entrenador de frenada y gas para iRacing.** Compara en directo tu conducción con una vuelta de referencia
(de un piloto más rápido o tuya) y te dice **cuándo frenar, cuánto pisar y cuándo acelerar**, con avisos en
pantalla y sonidos.

> Programa gratuito para Windows · en pruebas (beta) · no oficial: no está afiliado a iRacing ni a Garage 61.

![ApexCoachIR en una vuelta real](img/demo.gif)

*Una vuelta real en Monza (Ferrari 296 GT3): cuenta atrás de frenada, resumen de curva, telemetría y delta.*

## ⬇️ Descargar

1. Ve a **[Releases](https://github.com/madeferro/ApexCoachIR/releases/latest)** y baja `ApexCoachIR-Setup-….exe`.
2. Ábrelo e instala (no pide permisos de administrador).
3. Windows puede avisar de «aplicación desconocida»: pulsa **Más información → Ejecutar de todas formas**.
   Sale porque el programa no está firmado (cuesta dinero cada año), no porque tenga nada raro.

Las siguientes versiones te las ofrece el propio programa al abrirlo: **Descargar e instalar** y listo. Tus
ajustes y sesiones se conservan.

![Ventana principal](img/ventana.png)

## Qué hace

- **Referencia para ti:** te avisa si en tu carpeta hay otra vuelta que se parece más a cómo conduces.

**Lo que ves (overlays):**
- **Cuenta atrás de frenada 3-2-1-¡FRENA!** antes de cada frenada de la referencia.
- **Resumen de curva:** al salir de cada curva, cuánto ganas o pierdes y por qué, separado en frenada,
  vértice y salida. El fallo principal sale en grande. Va en su propia ventana.
- **Telemetría:** tu freno y tu gas frente a los de la referencia, y lo que viene en los próximos 200 m:
  sus marchas y los metros que faltan para frenar. Al salir de cada curva se congela para que la mires.
- **Delta** con la vuelta de referencia.
- **Radar:** por qué lado tienes un coche y cuánto está metido (y un «2» si hay dos en ese lado).
- **Barras de freno y de gas**, **volante** y avisos de **subviraje** y **sobreviraje**, cada uno con su interruptor.

**Lo que oyes:**
- Pitidos de la cuenta atrás.
- **«Fiuuu»** justo antes de que acelere la referencia.
- **Pitidos al frenar**, de freno o de velocidad: «ti-ti-ti» si te pasas, «uuuiii» si te quedas corto.
- Pitidos de subviraje y de sobreviraje, y **voz** que te dice qué corregir en cada curva y
  cuánto pierdes («Frenas muy pronto. Pierdes medio segundo»), y te lo recuerda la vuelta siguiente.
- **Ingeniero de carrera** (si lo activas): en carrera te dice cuándo parar, si llegas con la gasolina y si la parada está mal puesta. Y te avisa de coches parados o accidentes delante, y a cuántos metros.

**Tu mejor referencia:** un botón junta tu mejor pasada de cada curva, de todas tus sesiones con ese coche y circuito, en
una vuelta que puedes usar como referencia. Y en «Progreso» ves cómo cambia cada curva de un día a otro.

**Después de la sesión:** informe por curvas y una **ventana de análisis** con todas tus vueltas frente a la
referencia (delta, velocidad, freno, gas y volante).

| Resumen de curva | Telemetría |
|---|---|
| ![Resumen de curva](img/resumen.png) | ![Telemetría](img/telemetria.png) |

![Delta](img/delta.png)

![Radar](img/radar.png)

*Radar: la barra se llena según lo metido que está el coche de al lado.*

![Análisis](img/analisis.png)

## Cómo empezar

1. **Consigue una vuelta de referencia** de tu coche y circuito. Lo más fácil: en
   [Garage 61](https://garage61.net) busca una vuelta rápida y descarga su **telemetría en CSV**. También vale un
   `.ibt` de iRacing o los `.olap/.blap` de la carpeta *lapfiles*.
2. En ApexCoachIR pulsa **Cargar vuelta de referencia…** y elígela. El programa te dice de qué coche es y te avisa
   si no es el que llevas.
3. Pulsa **▶ INICIAR** y sal a pista. Los overlays se colocan con **Mover overlays con el ratón**.

Cada opción tiene un **«?»** al lado que explica qué hace. Para ajustes avanzados está el **Modo experto**.

## Requisitos

- Windows 10 u 11 (64 bits) e iRacing.
- La voz va dentro del programa. Si prefieres la de Windows en español y no suena, un botón explica cómo activarla.

## Problemas y sugerencias

Abre un *issue* en este repositorio contando qué pasó, con qué coche y circuito, y si puedes adjunta el archivo
`errors.log` de la carpeta `%APPDATA%\ApexCoachIR`.

## Licencia

Gratis para uso personal. No está permitido redistribuirlo, venderlo ni modificarlo sin permiso: comparte el
enlace a esta página. Ver [LICENSE](LICENSE). Incluye componentes de terceros con sus propias licencias (carpeta
`licenses` de la instalación).
