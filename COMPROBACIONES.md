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

## Presupuesto
- Prototipo, ítems con precio: **$ 749.391** (imprescindible $ 633.012,50; opcional $ 116.378,50).
- Falta cotizar: impresión 3D o servicio de impresión.
- IA, plan pago de ejemplo: aprox. $ 4.108 por mes (supuesto de 300 consultas). Plan gratuito: $ 0, solo con datos inventados.
- Electrónica de la gota para la alternativa económica: $ 91.930,50.
- Producto final integrado: sin total.
- La Raspberry Pi 5 subió respecto de la versión anterior ($ 298.791).
- Solo algunos precios se verificaron abriendo la tienda (amplificador, Raspberry Pi 5, cooler, fuente, cable de video y filamento). El resto se vio en el buscador. Varios figuran sin stock o con compra mínima o en pack: está anotado en cada ítem.

## Créditos
elvarofficial/teardown y whaleyxbt/claude-motion (MIT). Modelo 3D con three.js (MIT).

## Rediseño de celular y escritorio

Cambios: cabecera compacta con menú de accesibilidad identificado (tamaño de letra, alto contraste, reducir movimiento), modelo ocupando la mayor parte del espacio, explicaciones debajo del modelo, una sola barra de recorrido (anterior, siguiente, pausa, repetir, salir), navegación con íconos y nombres, zonas seguras de iPhone y Android, panel colapsable y Modo presentación en escritorio.

Verificado en navegador simulado (Chromium con renderizado por software):
- Sin desbordamiento horizontal en 320, 360, 390 y 412 px (celular), 768 px (tableta), 844×390 (celular apaisado), 1024, 1366 y 1920 px.
- Sin errores de consola en el recorrido, el menú de accesibilidad, el despiece y las funciones.
- Capturas en `capturas/`: recorrido automático, vista explosionada, funciones, menú de accesibilidad y modo presentación.

No verificado: celulares reales, Safari en iPhone, Firefox y proyectores físicos. La pantalla completa del navegador depende del permiso del dispositivo; en su defecto se usa una vista ampliada dentro de la página.
