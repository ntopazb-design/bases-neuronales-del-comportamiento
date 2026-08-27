# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es esto

Material didáctico para un curso de **Bases Neuronales del Comportamiento**. Cada archivo `.html` es
una pieza interactiva independiente que explica un mecanismo de neurofisiología. Todo — interfaz,
rótulos y comentarios del código — está **en español**.

No es una aplicación web: no hay build, ni servidor, ni dependencias, ni tests.

## Cómo se ejecuta

```powershell
Start-Process "La Sinapsis en Acción.html"    # se abre en el navegador por defecto
```

Se abren con `file://` directamente desde el disco. No hay nada que compilar ni instalar.

## Restricción de diseño que lo explica casi todo

**Cero dependencias externas, todo en un solo archivo.** Nada de CDN, ni `<script src>`, ni fuentes
remotas. Dos razones que no se pueden negociar:

1. Las piezas se abren desde el disco en un aula que puede no tener internet. Un CDN caído deja la
   clase sin material.
2. Si alguna se publica como Artifact, la CSP bloquea cualquier host externo.

Por eso el CSS y el JS van embebidos, y todo el dibujo es Canvas 2D a mano. Si algo parece pedir una
librería, la respuesta casi siempre es escribir la primitiva. Solo ante un techo real (millares de
partículas, física de fluidos) valdría la pena plantear PixiJS, y sería un cambio a discutir antes.

## Las piezas

| Archivo | Qué explica | Tema |
|---|---|---|
| `Laboratorio del Axon.html` | Potencial de acción tipo Hodgkin-Huxley. Compuertas m/h/n, potenciales de Nernst calculados desde concentraciones que el usuario cambia, osciloscopio, gráfica de conductancias, axón con mielina y nodos. | Claro |
| `La Sinapsis Paso a Paso.html` | Secuencia narrada de 8 etapas agrupadas en 3 actos (eléctrico → químico → eléctrico), con mapa localizador que recuadra qué trozo del circuito se amplía. | Claro |
| `La Sinapsis en Acción.html` | Botones sinápticos, receptores y corriente postsináptica excitatoria o inhibitoria. Escena luminosa con panel de detalle de un receptor y registro de voltaje. **Es la pieza en desarrollo activo.** | Oscuro |

`index.html` es la portada del sitio: no simula nada, solo presenta las tres piezas con un diagrama SVG
en línea cada una. Es la página que sirve GitHub Pages, y por eso su nombre sí importa.

`Potencial de Accion.py` está vacío (2 bytes). No hay componente de Python; ignóralo o bórralo.

## La sección de fundamento teórico

Las tres piezas terminan con `<section class="theory" id="teoria">`: siete tarjetas `.th` numeradas con el
texto de estudio, más un enlace `.toteoria` en la cabecera que baja hasta ahí. Es material narrativo a
propósito — **sin ecuaciones**, porque el formalismo ya está en los simuladores y aquí lo que falta es el
porqué. La séptima tarjeta lleva además `.wide`, ocupa la fila entera y es la que cierra atando el mecanismo
con la conducta.

El CSS de la sección vive al final del bloque `<style>` de cada archivo, en dos variantes: una para las dos
piezas claras (usa `--surface`, `--track`, `--shadow`) y otra para la oscura (usa `--panel` y baja el cuerpo
de texto a `--ink-2`, porque el blanco puro en párrafos largos sobre negro deslumbra). El color de acento de
la tarjeta ancha se pasa inline con `style="--accent:var(--na)"`.

Los enlaces entre piezas van **percent-encoded** (`La%20Sinapsis%20en%20Acci%C3%B3n.html`): así funcionan
igual abiertos desde `file://` que servidos desde Pages.

## Convenciones compartidas entre piezas

- **El CSS es la única fuente de verdad del color.** Los tokens viven en `:root`; el JS los lee una
  sola vez con `readPalette()` a un objeto `PAL`, y `hexA(hex, alpha)` los convierte a rgba. No
  hardcodees colores en el JS.
- **Un ion es del mismo color en todas las piezas.** Las dos piezas claras comparten exactamente
  `--na:#D9542A --k:#6A4FC4 --cl:#1F7A64 --ca:#C0335C`. La oscura usa variantes aclaradas de los
  mismos tonos (`--ion-na:#E0522A`, `--ion-cl:#2FA88E`) porque sobre negro los originales se apagan.
  Mantén la identidad del tono al añadir algo.
- **Inconsistencia viva a sabiendas:** el neurotransmisor es azul (`--nt:#1B7FA8`) en *Paso a Paso* y
  magenta/violeta (`--nt-exc`/`--nt-inh`) en *En Acción*. Se separó en la oscura para no confundirlo
  con los iones. Si se unifican, hay que tocar las dos.
- Canvas: `fit()` dimensiona según `devicePixelRatio` (topado a 2) y fija la transformada; un solo
  `requestAnimationFrame`. Rótulos con el helper `txt()` y fuente mono.
- El JS se organiza en secciones con banda `/* ═══ N · NOMBRE ═══ */`.

## Arquitectura de `La Sinapsis en Acción.html`

La más compleja, y donde están las trampas.

- **Dos lienzos.** El visible, más uno oculto a media resolución (`GLOW_S = 0.5`) donde solo se pinta
  lo que emite luz. Se desenfoca y se suma con `globalCompositeOperation = 'lighter'`: eso es el
  bloom. Al dibujar algo luminoso hay que pintarlo en ambos.
- **`buildLayout()` regenera toda la geometría al redimensionar.** De aquí salió el peor bug de la
  pieza: las partículas guardaban una *referencia* al objeto receptor y tras un resize apuntaban a
  receptores muertos, así que los poros no volvían a abrirse en toda la sesión. **Guarda índices, no
  referencias**, a cualquier cosa que `buildLayout()` recree.
- **Estado derivado, no contadores.** `rec.bound` se recuenta cada fotograma desde las moléculas
  acopladas. Un contador con `++`/`--` se desincroniza en cuanto algo reconstruye la geometría o una
  partícula muere sin pasar por su rama de desacople.
- **Los ritmos se miden en tiempo, no en fotogramas.** Un `Math.random() < 0.14` por frame hacía que
  la cantidad de iones dependiera de lo rápida que fuera la máquina. Hoy cada poro lleva un
  `rec.busyUntil = t + 130`; si necesitas una probabilidad, escálala por `dt/1000`.
- `stepParticles()` integra a subpasos fijos para no depender de la tasa de refresco.

## Reglas del dominio que ya costaron una corrección

No son detalles cosméticos: cada una salió de un error real en el dibujo.

- **El neurotransmisor nunca entra en la célula.** Se acopla a la cara *externa* del receptor, el
  poro se abre, y por ahí pasan **los iones**. Hay una barrera dura que lo impide por construcción.
- **Los iones ya están fuera.** El Na⁺ y el Cl⁻ flotan en el líquido extracelular antes de que pase
  nada; el poro no los fabrica, los deja pasar. Un receptor AMPA ignora el Cl⁻ que tiene al lado.
- **Un potencial postsináptico por liberación de vesícula**, no por apertura de poro. Atado a la
  apertura, un tren rápido daba un solo PEPS y no se veía la suma temporal.
- **Anatomía:** las sinapsis excitatorias se posan sobre espinas dendríticas; las inhibitorias sobre
  el tronco, más cerca del soma.
- **A tamaño pequeño distingue el color, no la forma.** Un hexágono y un círculo de 10 px son el
  mismo borrón. La forma solo empieza a leerse en el panel de detalle, que está ampliado.

## Cómo verificar un cambio

No hay tests. Mirar la pantalla no basta: varios bugs de esta pieza eran invisibles a simple vista y
otros solo lo parecían. El método que funciona es renderizar en un navegador headless y **leer el
estado o los píxeles**, no juzgar por capturas.

```powershell
mkdir "$env:TEMP\synverify"; cd "$env:TEMP\synverify"
npm init -y; npm install playwright; npx playwright install chromium
```

Con eso se puede: contar errores de JS (`pageerror`), sondear el modelo desde `page.evaluate`
(`parts`, `amb`, `SYN`, `events`, `trace`), y muestrear colores reales con `getImageData`.

Dos avisos que salieron de esta misma verificación:

- **Los recortes pequeños engañan.** Objetos de 5 px en una captura de 1200 px desaparecen al
  reducirla. Para juzgar una forma, dibújala ampliada ×5 con las funciones reales de dibujo sobre un
  canvas temporal.
- **Headless va a ~10 fps** por renderizado en software. Eso estira los tiempos simulados y falsea
  cualquier medida que dependa del reloj. Para comprobar el modelo eléctrico, evalúalo aislado del
  dibujo (empujar sucesos a `events` y llamar a `vmAt()` directamente).

## Git y publicación

Rama por defecto `master`. Mensajes de commit en español. `.claude/settings.local.json` está
ignorado a propósito: los permisos aprobados sobre la marcha son de esta máquina; la configuración
estable vive en `.claude/settings.json`, que sí se versiona.

El sitio se publica en **GitHub Pages** desde la raíz de `master`: un `git push` es todo el despliegue,
tarda un par de minutos en propagarse. `.nojekyll` está ahí para que Pages sirva los archivos tal cual —
sin él, Jekyll se pone a procesar nombres con espacios y acentos y no hay forma de predecir el resultado.

Los nombres de archivo con espacios y tildes se conservan a propósito: son los que ve el alumno cuando
descarga la pieza. En la web quedan percent-encoded y funcionan igual.
