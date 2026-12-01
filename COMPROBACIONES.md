# BERMEJO ONE + CLARIA Pocket · Comprobaciones (30/11/2026)

Versión para tu revisión. No se hizo el video.

## Qué cambió
- **Diseño:** estudio de luces nuevo para los reflejos, champagne cepillado, sombras, modelos más grandes, líneas guía en el despiece, destello al conectar la gota y cámara que deriva suave en el recorrido.
- **Información:** el recorrido tiene 15 pasos, desde el botón hasta la respuesta, con rótulos numerados sobre cada componente.
- **Uso:** escenas de la gota como colgante y de la base en un aula. Las figuras no tienen rasgos.
- **Accesibilidad:** letra más grande, menú «Accesibilidad», pausar y repetir, un botón por parte (con micrófono) y pestañas sin desplazamiento horizontal.
- **Costos:** panel «¿Cuánto sale?» con prototipo, alternativa económica, producto final, IA mensual y validaciones pendientes.

## Probado
Chromium automatizado, sin internet, con gráficos por software.

| Prueba | Resultado |
|---|---|
| Un solo index.html (aprox. 860 KB), sin pedidos externos | Correcto |
| Errores de consola en los recorridos de prueba | Ninguno |
| Vistas, despiece, corte, botones de partes con acercamiento de cámara | Correcto |
| Comprender, Crear, CLARIA, Juegos, acople y recarga | Correcto (simulados) |
| Escenas de colgante y aula | Correcto |
| Pausar el recorrido y una demostración: el tiempo se detiene y luego sigue | Correcto |
| Privacidad: bloquea las funciones que usan cámara o micrófono | Correcto |
| Ancho de celular simulado 390, 320 y horizontal 844 px | Sin desplazamiento horizontal |
| Alto contraste, menos movimiento, letra grande, voz | Se activan sin errores |

## Falta probar
- Un celular real (Android y iPhone) y una netbook escolar: fluidez, tacto y pellizco. Las sombras y los reflejos nuevos exigen más al equipo; si va lento, el simulador intenta bajar la calidad solo.
- Safari y Firefox.
- La voz: no se pudo escuchar. Depende de que haya una voz en español instalada.
- Lector de pantalla y contraste medido con herramienta.

## Limitaciones
- No es un producto fabricado. Las respuestas están guionadas; no hay IA, cámara ni micrófono reales.
- La proyección no es un holograma ni es táctil por sí sola.
- El realismo es de un modelo hecho con código en el navegador, no un render fotográfico.
- Pictogramas de ejemplo, no ARASAAC.
- Medidas, peso y autonomía (3 a 4 h) son estimaciones.

## Presupuesto (actualizado el 01/12/2026)
Fuente: `PRESUPUESTO_BermejoOne.csv`, precios consultados el 01/12/2026, sin envío.
- Prototipo estimado con impresión 3D tercerizada: **$ 890.252**. Es una estimación, no un precio de fabricación.
  - Imprescindibles: $ 742.137. Opcionales: $ 148.115.
  - Rango según la impresión 3D: $ 841.252 a $ 939.252.
  - Con impresión propia (PLA del instituto, $ 18.000): $ 813.252. Reemplaza la impresión tercerizada, no se suman.
- Versión económica (electrónica de la gota, cables y reserva): **$ 157.736**. Usa equipos del instituto.
- IA, plan pago de ejemplo: **≈ $ 5.624 por mes** (US$ 3,45: 150 min de entrada y 150 min de salida al mes). Plan gratuito: $ 0, solo con datos inventados. El tipo de cambio de $ 1.630 por dólar es ilustrativo y no está verificado.
- Producto final integrado: sin total. La referencia del motor de proyección (TI DLPDLCR2000EVM) es de US$ 152,46 en listado internacional, fuera del total.

Precios publicados, de catálogo o de listado: el CSV indica el estado de cada uno. Las estimaciones (impresión 3D y reserva de insumos) son supuestos marcados como tales. No se comprobó el stock ni la compra en cada tienda.

## Créditos
elvarofficial/teardown y whaleyxbt/claude-motion (MIT). Modelo 3D con three.js (MIT).

## Rediseño de celular y escritorio

Cambios: cabecera compacta con menú de accesibilidad identificado (tamaño de letra, alto contraste, reducir movimiento), modelo ocupando la mayor parte del espacio, explicaciones debajo del modelo, una sola barra de recorrido (anterior, siguiente, pausa, repetir, salir), navegación con íconos y nombres, zonas seguras de iPhone y Android, panel colapsable y Modo presentación en escritorio.

Verificado en navegador simulado (Chromium con renderizado por software):
- Sin desbordamiento horizontal en 320, 360, 390 y 412 px (celular), 768 px (tableta), 844×390 (celular apaisado), 1024, 1366 y 1920 px.
- Sin errores de consola en el recorrido, el menú de accesibilidad, el despiece y las funciones.
- Capturas en `capturas/`: recorrido automático, vista explosionada, funciones, menú de accesibilidad y modo presentación.

No verificado: celulares reales, Safari en iPhone, Firefox y proyectores físicos. La pantalla completa del navegador depende del permiso del dispositivo; en su defecto se usa una vista ampliada dentro de la página.
