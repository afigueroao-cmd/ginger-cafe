# 🎮 Ginger Café Gamer - eCommerce Static Template

Plantilla básica de un sitio web de comercio electrónico desarrollada con HTML estático. El proyecto simula un cibercafé y tienda de suministros para gamers, pensado como una práctica introductoria para conocer la estructura de un sitio web, organizar sus archivos y reconocer el esquema principal de una página de inicio (`index.html`).

![Vista previa de Ginger Café Gamer](img/logo.png)

## Estructura de la página principal

El archivo `index.html` contiene el desarrollo visible de la plantilla y se organiza de la siguiente manera:

| Sección       | Elementos principales                                                      | Función                                                        |
| :------------ | :------------------------------------------------------------------------- | :------------------------------------------------------------- |
| **head**      | Codificación UTF-8, configuración responsive y título.                     | Define información básica del documento.                       |
| **header**    | Logo de **Ginger Café Gamer**.                                             | Presenta la identidad visual de la tienda.                     |
| **nav**       | Enlaces a Inicio, Catálogo Especial, Quiénes Somos, Contacto y Tu Carrito. | Muestra las áreas previstas para la navegación del sitio.      |
| **main**      | Sección de bienvenida y breve introducción.                                | Contiene el mensaje principal y el propósito del local.        |
| **Productos** | Tabla con imágenes y enlaces de acción.                                    | Presenta los 16 suministros y artículos destacados de ejemplo. |
| **footer**    | Aviso de derechos reservados de 2026.                                      | Cierra la página con información institucional.                |

## Estructura de archivos

```text
ecommerce-static/
|-- index.html          # Página de inicio implementada
|-- about.html          # Página prevista: acerca del local
|-- products.html       # Página prevista: catálogo de productos
|-- contact.html        # Página prevista: contacto
|-- cart.html           # Página prevista: carrito de compras
|-- 404.html            # Página prevista para errores
|-- css/
|   `-- styles.css      # Archivo preparado para estilos CSS
|-- js/
|   `-- main.js         # Archivo preparado para lógica JavaScript
|-- img/
|   |-- logo.png        # Logotipo de Ginger Café Gamer
|   |-- banner.jpg      # Recurso reservado para banner principal
|   `-- products/       # Imágenes del catálogo mostrado en inicio (prod1 a prod16)
`-- pages/
    |-- help.html       # Página prevista: ayuda
    |-- privacy.html    # Página prevista: privacidad
    `-- terms.html      # Página prevista: términos
```
