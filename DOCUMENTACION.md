# Reglas de documentación — Curso CSS en mosaicos

Documento de reglas para documentar este proyecto. Aplica a cada fix,
mejora y lección nueva, desde el Fix 1 (2026-12-27). La idea es que
cualquier persona —Juan dentro de meses, o quien retome el curso—
pueda saber qué fallaba, por qué, qué se cambió y cómo se verificó,
sin tener que reconstruirlo de memoria ni de capturas sueltas.

## 1. Dónde se documenta cada cosa

| Documento | Para qué | Cuándo se toca |
|---|---|---|
| `README.md` | Descripción del curso y **registro de cambios** (changelog) | En cada fix o mejora entregada |
| `LEEME.txt` | Guía corta de uso y lista de archivos | Cuando cambia un archivo o la forma de abrirlo |
| `DOCUMENTACION.md` | Estas reglas | Solo cuando cambie una regla, no en cada fix |
| Respaldo `*_respaldo_antes_*.html` | Versión anterior a un cambio | Antes de aplicar cada fix |

Regla de oro: **los archivos compañeros se mueven en el mismo pase**.
Si cambia el HTML, en la misma entrega se actualizan su copia TXT
(idéntica), el ZIP, el README y el LEEME si aplica. Nunca se entrega
un HTML nuevo con un README viejo.

## 2. Cuándo se documenta

- Todo fix se documenta **en la misma entrega** en que se aplica, no
  después. Si Juan reporta algo con captura, la entrada nace de esa
  captura.
- Toda mejora o lección nueva lleva su entrada en el registro de
  cambios, aunque no corrija un error.
- Lo que solo se propuso y Juan no aprobó **no** entra como hecho; si
  se menciona, se marca «propuesto, pendiente de aprobación».
- Lo pendiente de verificar se declara pendiente. No se escribe
  «verificado» lo que solo se revisó en código.

## 3. Numeración y fecha

- Los fixes se numeran en orden: **Fix 1, Fix 2, Fix 3…**, sin reusar
  números aunque un fix se revierta (la reversión es un fix nuevo que
  cita al anterior).
- Cada entrada lleva fecha `AAAA-MM-DD` y un título corto que nombre
  el síntoma, no la solución: «Mosaicos cortados y lección 16
  invisible», no «Ajuste de CSS».
- El registro va en orden cronológico, lo más nuevo al final, para
  leerse como historia del proyecto.

## 4. Estructura obligatoria de cada entrada de fix

Cada entrada del registro de cambios en `README.md` lleva, en este
orden:

1. **Encabezado:** `### Fix N — AAAA-MM-DD — Título del síntoma`
2. **Cómo se detectó:** quién lo vio, con qué evidencia (captura,
   dispositivo, navegador, archivo local o publicado). Si la primera
   sospecha era otra (p. ej. «¿es mi navegador?»), se dice qué era en
   realidad, sin culpar al navegador sin haberlo comprobado.
3. **Qué fallaba:** el síntoma visible, con ejemplos concretos
   (qué lección, qué texto, qué se cortaba).
4. **Causa:** la razón técnica, en lenguaje claro. Si hay un valor
   responsable, se cita exacto: `grid-auto-rows:150px`.
5. **Qué se cambió:** tabla antes → después con los valores exactos
   de cada propiedad tocada. Nada de «se ajustaron tamaños» sin
   números.
6. **Idea del arreglo:** una o dos frases de por qué esa solución y
   no otra (p. ej. alto mínimo con crecimiento en vez de alto fijo
   más grande).
7. **Verificación:** qué se comprobó y cómo (HTML/TXT idénticos con
   `cmp`, ZIP íntegro, conteos automáticos) y **qué falta** por
   comprobar (p. ej. confirmación visual de Juan tras Ctrl+F5).
8. **Respaldo:** nombre del archivo de la versión anterior.

Plantilla lista para copiar:

```markdown
### Fix N — AAAA-MM-DD — Título del síntoma

Detectado por … (evidencia: captura / dispositivo / archivo).

**Qué fallaba**

1. …
2. …

**Causa**

1. …
2. …

**Qué se cambió**

| Elemento | Antes | Después |
|---|---|---|
| … | `…` | `…` |

La idea del arreglo: …

**Verificación**

- …
- Pendiente: …

Respaldo: `Curso_CSS_Mosaicos_respaldo_antes_….html`.
```

## 5. Reglas de redacción

- En español, tono directo, sin relleno. Frases cortas.
- Valores, nombres de archivo, selectores y colores se escriben
  exactos, entre comillas invertidas: `.tile`, `#7c2d12`,
  `minmax(178px,auto)`.
- Se distingue siempre **síntoma**, **causa** y **cambio**: no se
  mezclan en una sola frase.
- Honestidad de verificación: si no hubo captura de navegador, se
  dice; la comprobación visual final es en el dispositivo de Juan.
- No se reescribe la historia: si una entrada anterior resultó
  incompleta o errónea, se agrega una corrección fechada en la
  entrada nueva, no se borra lo anterior en silencio.
- Cada entrada debe entenderse sola, sin leer el chat donde se pidió.

## 6. Reglas de archivos y entrega

- Antes de aplicar un fix se guarda respaldo con nombre descriptivo:
  `Curso_CSS_Mosaicos_respaldo_antes_<tema>.html`.
- El HTML y su copia TXT deben quedar **idénticos**; se comprueba con
  `cmp` antes de entregar.
- El ZIP se regenera en cada entrega con HTML, TXT, LEEME, README y
  este documento, y se prueba con `unzip -t`.
- Si el cambio puede quedar en caché del navegador, la entrega avisa:
  recargar con **Ctrl+F5**.
- El texto de commit, cuando Juan lo pida, sigue Conventional Commits
  y se limita a los cambios de esa entrega:
  `fix: alto flexible en mosaicos y color visible en proyecto final`,
  con cuerpo que resuma causa y cambio, y crédito a Muse como agente
  de IA cuando el proyecto lo lleve.

## 7. Ejemplo ya documentado

El **Fix 1 — 2026-12-27 — Mosaicos cortados y lección 16 invisible**
en `README.md` es el ejemplo de referencia: síntoma visto en captura,
causa con valores exactos (`150px` fijos; color `#111827` igual al
fondo), tabla antes → después, idea del arreglo, verificación y
pendiente declarado. Los fixes siguientes copian esa forma.
