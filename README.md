# BERMEJO ONE + CLARIA Pocket

«La inclusión trasciende las pantallas»

Simulador 3D de un concepto educativo que continúa [Bermejo Accesible](https://beludellamea-cmyk.github.io/BERMEJOACCESIBLE/).
Trabajo «Adiós a la pantalla: mi proyecto será el mundo» · ISFDyT República Federal de Alemania · El Colorado, Formosa.

**No es un producto fabricado.** Las demostraciones son simuladas: no usan cámara, micrófono ni IA reales.

**Avatar del profesor.** En la escena «La gota va con vos» (2/15) aparece un avatar 3D estilizado, generado con IA y hecho solo con código, inspirado en nuestro profesor y usado con su permiso. Está identificado como tal en pantalla y no clona su voz: en el diálogo con CLARIA, el profe y CLARIA hablan con voces sintéticas genéricas (la del profe es argentina, grave y ronca, ficticia; la de CLARIA es la voz robótica por defecto del equipo, con un audio robótico de respaldo), que suenan solo con «Voz: sí» y tienen subtítulos. Para desactivarlo, poné `AVATAR_PROFE = false` en `avatar.js` del código fuente y volvé a armar el simulador; la escena vuelve a la figura genérica.

## Cómo usarlo

Descargá `index.html` y abrilo en un navegador actual. Funciona sin internet.

## Archivos

- `index.html`: simulador (incluye el avatar de la escena «La gota va con vos»).
- `COMPROBACIONES.md`: qué se probó, qué falta y las limitaciones.
- `GUIA_ENTREGA.md`: requisitos del instructivo, rúbrica y borrador de exposición.
- `PRESUPUESTO_BermejoOne.csv`: componentes y precios consultados el 01/12/2026, estimaciones marcadas (confirmar antes de usar).
- `capturas/`: capturas del diseño y del avatar (`avatar_profe_escritorio.png`, `avatar_profe_celular.png`, `avatar_profe_dialogo_escritorio.png`, `avatar_profe_dialogo_celular.png`).

## Créditos

Herramientas de armado: [elvarofficial/teardown](https://github.com/elvarofficial/teardown) y [whaleyxbt/claude-motion](https://github.com/whaleyxbt/claude-motion) (MIT). Modelo 3D con [three.js](https://github.com/mrdoob/three.js) (MIT).
