# Curso CSS en mosaicos

Curso interactivo de CSS en español, con interfaz de mosaicos tipo
Windows 8: cada caja es una lección. Al abrirla se encuentra la
explicación, un ejemplo de código, una demo interactiva (botones que
cambian el CSS en vivo) y un quiz. Al acertar, el mosaico se marca ✓
y la barra de progreso avanza; el avance se guarda en el navegador.

Es un prototipo: cada lección puede crecer (más ejemplos, más
preguntas, retos) reto a reto al retomar el curso HTML/CSS. El
archivo principal es `index.html`, listo para publicarse en GitHub
Pages cuando el autor lo decida.

---

## Índice

1. [Descripción general](#1-descripción-general)
2. [Objetivos](#2-objetivos)
3. [Contenido del curso](#3-contenido-del-curso)
4. [Características de la aplicación](#4-características-de-la-aplicación)
5. [Guía de uso](#5-guía-de-uso)
6. [Arquitectura del proyecto](#6-arquitectura-del-proyecto)
7. [Interfaz y salidas visuales](#7-interfaz-y-salidas-visuales)
8. [Instalación y ejecución](#8-instalación-y-ejecución)
9. [Compatibilidad](#9-compatibilidad)
10. [Limitaciones conocidas](#10-limitaciones-conocidas)
11. [Posibles extensiones](#11-posibles-extensiones)
12. [Referencias](#12-referencias)
13. [Licencia](#13-licencia)
14. [Créditos](#14-créditos)
15. [Proyectos relacionados](#15-proyectos-relacionados)
16. [Registro de cambios](#16-registro-de-cambios)

---

## 1. Descripción general

**Curso CSS en mosaicos** es una aplicación web autocontenida para
aprender CSS3 desde cero hasta lo moderno, en español y con las manos
en el código: el tablero inicial imita la interfaz de mosaicos de
Windows 8 y cada mosaico abre su lección.

Cada lección trae explicación breve, ejemplo de código, una demo
interactiva donde los botones cambian el CSS en vivo sobre cajas de
ejemplo, y un quiz de una pregunta con retroalimentación inmediata.
Al acertar, el mosaico se marca ✓ y el progreso se guarda en el
navegador, para continuar donde se quedó.

## 2. Objetivos

- **Comprender** cómo apunta un selector y quién gana en la cascada.
- **Dominar** el box model, las unidades y el color.
- **Construir** layouts con Flexbox y Grid, y adaptarlos con diseño
  responsive.
- **Organizar** el CSS con variables y capas `@layer`.
- **Agregar** interacción con movimiento, pseudo-clases y formularios
  accesibles.
- **Conocer** lo moderno: `:has()`, container queries y nesting.
- **Cerrar** con un proyecto final: el propio tablero de mosaicos.

## 3. Contenido del curso

16 lecciones en seis bloques:

- **Fundamentos:** 1 Selectores · 2 Cascada · 3 Box model ·
  4 Unidades y color · 5 Tipografía · 6 Display y posición
- **Layout:** 7 Flexbox · 8 Grid · 9 Responsive
- **Sistema:** 10 Variables · 11 @layer
- **Interacción:** 12 Movimiento · 13 Pseudo-clases · 14 Formularios
- **Moderno:** 15 `:has()`, container queries, nesting
- **Cierre:** 16 Proyecto final: tablero de mosaicos

## 4. Características de la aplicación

- **16 mosaicos-lección** tipo Windows 8, con número, icono, título y
  subtítulo; en escritorio se ven en 6 columnas y en teléfono en 2.
- **Demo interactiva por lección:** botones que aplican valores de CSS
  en vivo sobre cajas A/B/C, para ver el efecto al momento.
- **Quiz por lección** con retroalimentación; al acertar, el mosaico
  se marca ✓.
- **Barra de progreso** guardada en el navegador (`localStorage`).
- Navegación **⌂ Mosaicos** / **Siguiente lección** dentro de cada
  lección.
- Un solo archivo HTML con CSS y JavaScript integrados, sin
  dependencias externas; funciona sin internet.

## 5. Guía de uso

### 5.1 Abrir el tablero

Abre `index.html` y verás los 16 mosaicos. Los ya completados llevan
la marca ✓ y la barra superior muestra el avance.

### 5.2 Estudiar una lección

Haz clic en un mosaico: lees la explicación, revisas el ejemplo de
código y juegas con los botones de la demo para cambiar el CSS en
vivo.

### 5.3 Responder el quiz

Al final de la lección responde la pregunta; si aciertas, el mosaico
queda marcado ✓ y el progreso se guarda. Con **Siguiente lección**
avanzas en orden, o con **⌂ Mosaicos** vuelves al tablero.

## 6. Arquitectura del proyecto

### 6.1 Estructura de archivos

```text
index.html          — archivo principal: curso completo (HTML+CSS+JS)
index.txt           — copia idéntica de index.html, para copiar/pegar
README.md           — este documento y registro de cambios
DOCUMENTACION.md    — reglas de documentación del proyecto
LEEME.txt           — guía corta de uso y lista de archivos
LICENSE             — texto completo de la licencia GPL-3.0
```

### 6.2 Modelo y datos

Las 16 lecciones viven como datos dentro del propio `index.html`
(título, explicación, código, opciones de demo y quiz); la interfaz
se construye desde esos datos. El progreso se guarda en
`localStorage` del navegador, sin servidor ni cuentas.

## 7. Interfaz y salidas visuales

Tablero de mosaicos de colores sobre fondo oscuro, al estilo Windows
8. Cada lección se abre en su propia vista con explicación, bloque de
código, demo con cajas de ejemplo y quiz. El diseño es responsive:
6 columnas en escritorio, 2 en teléfono.

## 8. Instalación y ejecución

No requiere instalación. Abre el archivo principal con doble clic,
sin servidor:

```text
index.html
```

Opcionalmente, sírvelo localmente:

```bash
python -m http.server 8000
# Abre http://localhost:8000
```

Si ves una versión anterior tras actualizar el archivo, recarga con
**Ctrl+F5**.

## 9. Compatibilidad

Navegadores modernos de escritorio y móvil (Chrome, Edge, Firefox,
Safari). Sin conexión a internet: no carga fuentes, librerías ni
imágenes externas. Las lecciones de CSS moderno (`:has()`, container
queries, nesting) se explican aunque el navegador sea anterior.

## 10. Limitaciones conocidas

- Es un **prototipo**: una demo y una pregunta por lección; el
  contenido crecerá reto a reto.
- El progreso se guarda solo en ese navegador y dispositivo; no se
  sincroniza ni hay cuentas.
- No hay editor libre de código todavía: la demo cambia valores con
  botones, no texto escrito por el alumno.

## 11. Posibles extensiones

- **Examen autoevaluable con generador de ejercicios**
  Módulo de evaluación con generación automática de ejercicios en JavaScript y validación inmediata de respuestas, con retroalimentación para el estudiante.
- Más retos por lección, en la línea de la app de retos Grid/Flex/
  @layer.
- Editor de CSS en vivo dentro de cada lección.
- Más preguntas por quiz y repaso de falladas.
- Publicación en GitHub Pages con el mismo `index.html`.
- Versión en inglés para compartir.

## 12. Referencias

- MDN Web Docs. [CSS](https://developer.mozilla.org/es/docs/Web/CSS).
- MDN Web Docs. [Guía de CSS Grid](https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout).
- MDN Web Docs. [Guía de Flexbox](https://developer.mozilla.org/es/docs/Web/CSS/CSS_flexible_box_layout).
- W3C. [CSS Cascading and Inheritance Level 5](https://www.w3.org/TR/css-cascade-5/) (capas `@layer`).

## 13. Licencia

Este proyecto se distribuye bajo la **GNU General Public License
v3.0 (GPL-3.0)**. Puedes usarlo, estudiarlo, modificarlo y
redistribuirlo, siempre que las versiones derivadas se distribuyan
bajo la misma licencia y se conserve el aviso de autoría. El texto
completo de la licencia está en el archivo [`LICENSE`](LICENSE) y en
<https://www.gnu.org/licenses/gpl-3.0.html>.

Este programa se distribuye con la esperanza de que sea útil, pero
**sin ninguna garantía**; sin siquiera la garantía implícita de
comerciabilidad o idoneidad para un propósito particular. Consulta la
licencia para más detalles.

## 14. Créditos

Desarrollado con la asistencia de **Muse, agente de IA**, bajo la
dirección y el criterio del autor.

## 15. Proyectos relacionados

Más proyectos del autor en GitHub: <https://github.com/jcteacher-lab>

- [**Anatomía de un LLM**](https://github.com/jcteacher-lab/anatomia-llm) — diagrama interactivo del Transformer, 31 elementos clicables. [Pruébalo en línea](https://jcteacher-lab.github.io/anatomia-llm/).
- [**Simulador de Función de Transferencia**](https://github.com/jcteacher-lab/transferfunction) — sistemas de control con retroalimentación, bloques arrastrables, Bode y Nyquist. [Pruébalo en línea](https://jcteacher-lab.github.io/transferfunction/).
- [**Simulador del Sistema Solar**](https://github.com/jcteacher-lab/sistemasolar) — cuerpos con elementos orbitales reales y cinturón de asteroides. [Pruébalo en línea](https://jcteacher-lab.github.io/sistemasolar/).
- [**Simulador Interactivo del Perceptrón Mark I**](https://github.com/jcteacher-lab/MarkI) — potenciómetros en 1958, gradiente hoy. [Pruébalo en línea](https://jcteacher-lab.github.io/MarkI/).
- [**EduVideo**](https://github.com/jcteacher-lab/eduvideo) — herramienta didáctica de evaluación de videos educativos. [Pruébalo en línea](https://jcteacher-lab.github.io/eduvideo/).
- [**Simulador de Tiro Parabólico**](https://github.com/jcteacher-lab/tiroparabolico) — trayectoria animada ajustando velocidad y ángulo. [Pruébalo en línea](https://jcteacher-lab.github.io/tiroparabolico/).

## 16. Registro de cambios

Las reglas para documentar cada fix y mejora están en
`DOCUMENTACION.md`; el registro sigue ese formato.

### Fix 1 — 2026-12-27 — Mosaicos cortados y lección 16 invisible

Detectado por Juan en captura de su navegador (Windows, archivo local
`index.html`). No era su navegador: era nuestro CSS.

**Qué fallaba**

1. **Subtítulos salidos por abajo.** Varios mosaicos (p. ej. Lección 4
   «Unidades y color», Lección 6 «Display y posición», Lección 7
   Flexbox) mostraban el subtítulo cortado, invadiendo el mosaico de
   abajo.
2. **Lección 16 sin mosaico visible.** «Proyecto final» se veía como
   texto suelto sobre el fondo, sin caja de color.

**Causa**

1. La cuadrícula fijaba el alto de cada fila en `150px`
   (`grid-auto-rows:150px`; `140px` en teléfono). Cuando el título
   ocupaba dos renglones, número + icono + título + subtítulo ya no
   cabían en esos 150px y el subtítulo desbordaba, porque el mosaico
   no recortaba su contenido.
2. El color de la lección 16 era `#111827`, prácticamente el mismo
   tono oscuro del fondo de la página, así que la caja se confundía
   con el fondo.

**Qué se cambió**

| Elemento | Antes | Después |
|---|---|---|
| Alto de fila (escritorio) | `grid-auto-rows:150px` | `grid-auto-rows:minmax(178px,auto)` |
| Alto de fila (≤600px) | `grid-auto-rows:140px` | `grid-auto-rows:minmax(164px,auto)` |
| Mosaico `.tile` | bloque, `padding:16px` | `display:flex;flex-direction:column;overflow:hidden`, `padding:14px` |
| Icono `.ico` | `font-size:38px`, margen 8px | `font-size:32px`, `line-height:1.1`, margen 6px |
| Título `h2` | `font-size:22px` | `font-size:21px`, `line-height:1.15` |
| Subtítulo `p` | `font-size:14px` | `font-size:13.5px`, `line-height:1.3` |
| Color lección 16 | `#111827` (igual al fondo) | `#7c2d12` (café/naranja oscuro, visible) |

La idea del arreglo: el alto deja de ser fijo y pasa a ser un mínimo
con crecimiento automático (`minmax(...,auto)`), de modo que la fila
crece lo que el contenido necesite en vez de cortarlo; el contenido
interno se compactó un poco para que el caso normal siga viéndose
como mosaico Windows 8, y `overflow:hidden` queda como red de
seguridad para que nada invada el mosaico vecino.

**Verificación**

- HTML y TXT idénticos (`cmp`), ZIP actualizado con ambos y este
  README.
- Respaldo de la versión anterior:
  `Curso_CSS_Mosaicos_respaldo_antes_overflow.html`
  (el archivo principal se renombró después a `index.html`).
- Pendiente: confirmación visual de Juan en su navegador tras
  recargar con Ctrl+F5 (en la VM no hay captura de navegador).

### 2026-12-27 — Funcionalidad futura registrada

Se agregó a «Posibles extensiones» el examen autoevaluable con
generador de ejercicios. Es una funcionalidad futura planteada por
Juan; todavía no está desarrollada.
