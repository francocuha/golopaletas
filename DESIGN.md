# DESIGN.md · golopaletas.com.ar

Página pública de una sola pantalla. Objetivo: ver sabores y precios y escribir para pedir. Se usa sobre todo desde el celular, llegando de Instagram.

## Sistema

El **sistema de diseño de golopaletas** (https://claude.ai/artifact/3ehMLA6xMErHbnG1nbgJk3): sus colores, letras, esquinas y espacios. Lo que ese sistema no define para la web (alto de los controles y cortes de pantalla) sale de Material 3, y está marcado abajo con (M3).

Carácter: sobria, tranquila, semipremium. El producto adelante, mucho aire, esquinas casi rectas y filetes finos en vez de cajas.

## Tokens

Viven en `:root` de `index.html`. Ninguna medida se escribe suelta.

| Grupo | Token | Valor | Uso |
| --- | --- | --- | --- |
| Color | `--ciruela` / `--crema` | #2E1A2F / #FFF5E8 | Fondo y texto. El 80% de la página. |
| | `--tarjeta`, `--linea` | #FFFFFF, #EEDFCE | Tarjetas y filetes. |
| | `--texto-2`, `--texto-2-noche` | #6B5468, #CDB9CC | Texto secundario sobre claro y sobre ciruela. |
| | `--sandia` | #E8475B | Solo formas. Nunca texto chico. |
| | `--sandia-ink`, `--sandia-ink-noche` | #B82A3E, #FF7A88 | Sandía como texto, íconos y foco. |
| | `--naranja`, `--kiwi`, `--limon` | | Solo para marcar sabores. |
| Espacio | `--s-1` … `--s-24` | 4 8 12 16 24 32 40 64 96 | Base 4. |
| Letra | `--f-chico` | 13 | Rótulos y detalles. |
| | `--f-cuerpo` | 16 | Todo el texto. |
| | `--f-destacado` | 20 | Precios y bajada. |
| | `--f-sub` | 24 | Título dentro de una tarjeta. |
| | `--f-titulo`, `--f-titulo-xl` | 32, 40 | Título de sección en celular y en compu. |
| | `--f-portada` | 56 | Título de portada en compu. |
| Esquinas | `--r-sm`, `--r-md` | 2, 4 | Marcas y foco; botones y tarjetas. |
| Tamaños | `--h-control` | 48 | Alto de todo lo que se toca (M3). |
| | `--icono` | 20 | Todos los íconos. |

Títulos en Golopaletas (la fuente propia, peso 400). El resto en DM Sans: 400 texto, 500 nombres y botones, 600 precios.

## Prohibido

- Medidas fuera de los tokens y `style=""` con medidas.
- Transparencia (`opacity`) para aclarar texto: se usa `--texto-2` o `--texto-2-noche`, que ya tienen el contraste medido.
- Flechas o cruces escritas con letras (→, +, ×): van en SVG.
- Un botón o ícono flotando encima de los precios.
- Sombras, degradés (salvo el del logo) y texto de ayuda permanente.

## Grilla

- Ancho máximo 1040 con márgenes de 16 (celular) y 32 (desde 600).
- Desde 840, dos columnas iguales con 64 de separación. **Portada, carta y preguntas usan las mismas dos columnas**, así todo arranca en una de dos líneas verticales.
- Hasta 839, una columna: portada, sabores, precios, cómo pedir, eventos, preguntas.

## Alineación

- Portada centrada en celular; todo lo demás a la izquierda.
- Precios a la derecha, en la misma línea vertical, tengan o no flecha.
- El número de cada paso mide lo mismo que su renglón (24), así quedan centrados.

## Jerarquía

1. Logo y título. 2. Botón de pedido. 3. Precios (20, peso 600). 4. Nombres y pasos. 5. Detalles.

- Las filas de precio que llevan a pedir tienen flecha. Delivery no se toca, no lleva.
- En celular, la barra de pedido aparece solo cuando no hay otro botón de pedido ni el pie en pantalla.

## Espacios en blanco

- Entre secciones: 64 en celular, 96 en compu. Entre bloques de una sección: 64. Título a contenido: 24. Rótulo a título: 4.

## Cortes de pantalla

600 y 840 (M3). Se revisa en 1440, 1024, 768, 390 y 320.

## Revisión

Con la skill `diseno-frontend`:

```bash
python3 SKILL/scripts/verificar_tokens.py index.html --cortes=599,600,839,840
node SKILL/scripts/revisar.js .claude/diseno/pantallas.json CARPETA_TEMPORAL
```

Después, mirar:

- ¿Portada, carta y preguntas arrancan en las mismas dos líneas?
- ¿Los precios forman una sola columna?
- ¿Algo tapa un sabor o un precio al bajar en el celular?
- ¿Quedó una palabra sola en un renglón?
- ¿Se ve igual de prolijo con las preguntas abiertas?
- ¿Se entiende qué se puede tocar?

## Fuentes

- Sistema de diseño de golopaletas (enlace arriba), leído el 25/12/2026.
- Material 3, clases de ancho de ventana (600 y 840) y blanco táctil de 48.
