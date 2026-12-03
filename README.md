# UI Kit: Sistema de Gestión de Rescates

Design System en CSS3 puro. Actividad 5, Universidad Técnica de Manabí.
Autor: Clarens Wanderley Constante Cano.

## Archivos
- `index.html`: página de demostración de los componentes.
- `style.css`: variables y estilos del Design System.

## Cómo ejecutarlo
Abra `index.html` en el navegador, o use la extensión Live Server de Visual Studio Code.

## Guía de uso
Enlace la hoja de estilos: `<link rel="stylesheet" href="style.css">`

| Componente | Clases |
|---|---|
| Botón primario | `btn btn--primario` |
| Botón secundario | `btn btn--secundario` |
| Botón de peligro | `btn btn--peligro` |
| Botón de ancho completo | añadir `btn--bloque` |
| Campo de formulario | `campo` > `campo__etiqueta` + `campo__control` |
| Ayuda y error | `campo__ayuda`, `campo__error` |
| Tarjeta | `card` > `card__imagen` + `card__cuerpo` > `card__datos` |
| Etiqueta (badge) | `badge estado--alta / media / baja / exito / advertencia / error / info` |
| Mensaje de alerta | `alerta estado--exito / advertencia / error` |
| Distribución | `contenedor`, `seccion`, `grupo`, `grid` |

Ejemplo:

```html
<button type="button" class="btn btn--primario">Registrar rescate</button>
<span class="badge estado--alta">Urgencia alta</span>
```

## Personalización
Cambie los colores, espacios o la tipografía en el bloque `:root` de `style.css`.

## Accesibilidad y diseño adaptable
- Etiquetas `label` asociadas a cada campo y foco visible con teclado.
- La urgencia se indica con texto, no solo con color.
- Enlace para saltar al contenido y soporte de `prefers-reduced-motion`.
- Rejilla flexible que se ajusta a móvil, tableta y escritorio.
