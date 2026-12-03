# Dog Fashion Studio (Beta)

Herramienta 3D para diseñar y confeccionar ropa para perros, inspirada en el flujo de CLO3D:
**patrón 2D → mallado → colocación alrededor del perro → cosido → simulación textil → exportación para producción.**

**Abrir la app:** https://ysbr27.github.io/dog-fashion-studio/

Funciona en el navegador (computadora, tablet, celular y visores VR con WebXR) sin instalar nada. Los proyectos se guardan en el navegador y se pueden descargar como archivo `.dfs.json`.

## Qué incluye

- **36 razas** ajustables y **perfil de medidas reales** (cuello, pecho, abdomen, lomo, altura, pata). El modelo se ajusta a las medidas y los patrones se trazan a partir de secciones reales del cuerpo.
- **10 prendas construidas con patrones**: camiseta, sudadera con capucha de 2 piezas, suéter de cuello alto, chaqueta con cierre, chaleco con cremallera en el lomo, abrigo (panel + pechera + correa), impermeable, pijama de 4 perneras, bandana y capa.
- **Costuras reales** entre piezas (con igual número de puntos a ambos lados), cremalleras, botones y velcro que se pueden abrir y cerrar.
- **Simulación textil XPBD** en un Web Worker: estiramiento anisótropo urdimbre/trama, flexión, gravedad, viento, colisión con el cuerpo, colisión entre capas, fricción, límite de estiramiento, alfileres y arrastre de la tela.
- **Editor de patrones 2D**: mover puntos, curvas/esquinas, añadir/quitar puntos, coser/descoser, tipo de costura, márgenes, escalar, duplicar en espejo, colocación en el cuerpo y actualización en vivo de la prenda 3D.
- **Materiales con propiedades físicas** (algodón, lana, poliéster, nylon, polar, punto, mezclilla, cuero sintético, impermeable, licra, satén, tul translúcido) y editor de estampados, logos, texto, texturas de tejido y colores.
- **Mapa de ajuste** (estiramiento de la tela por zonas) y estadísticas de consumo de tela.
- **Exportación**: GLB, OBJ (+MTL+textura), FBX 7.4, patrón PDF a escala 1:1 (A4/Carta, con cuadro de control), DXF en mm por capas, medidas CSV, render PNG y archivo de proyecto.
- **Estudio VR** (WebXR) integrado: perro a tamaño real, agarrar la tela con el mando, cambiar color y tela, ver el mapa de ajuste y volver al editor guardando.

## Arquitectura

Un solo `index.html` sin dependencias externas (solo fuentes de Google Fonts):

- `<script id="dfs-core">`: anatomía (campo de distancia del perro), medidas, patronaje paramétrico, mallador Delaunay restringido, ensamblado y colocación, solver XPBD y el host de simulación. El mismo código se ejecuta en un **Web Worker** (o en el hilo principal si el navegador no permite workers).
- Script principal: interfaz, renderizado WebGL 2 (render bajo demanda, LOD del modelo, instancing para cierres), editor 2D, exportadores y WebXR.

© 2026 ysbr27. Todos los derechos reservados. Este código se publica solo para alojar la app; no se concede permiso para copiarlo, modificarlo ni redistribuirlo.
