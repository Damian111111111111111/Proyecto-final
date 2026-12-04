# TACO LOCO — Proyecto final
Sitio web multipágina de una taquería online, realizado con HTML semántico, CSS, Bootstrap y JavaScript.

## Estructura
- `index.html`: página principal y catálogo.
- `pages/carrito.html`: carrito de compras.
- `pages/contacto.html`: formulario de contacto.
- `css/styles.css`: estilos propios y diseño adaptable.
- `js/script.js`: catálogo, filtros, Fetch API, carrito y formulario.
- `img/`: ilustraciones SVG locales.

## Funcionalidades
- 16 productos en cuatro categorías: tacos y platos, bebidas, postres, snacks y extras.
- Filtros por categoría.
- Agregar productos, modificar cantidades y eliminar del carrito.
- Persistencia del carrito con `localStorage`.
- Cálculo automático del subtotal.
- Fetch API a TheMealDB con manejo de errores.
- Formulario conectado a Formspree.

## Cómo probar
1. Descomprimir el ZIP.
2. Abrir la carpeta en Visual Studio Code.
3. Ejecutar `index.html` con Live Server.
4. Agregar productos y entrar al carrito para comprobar que se conservan.

## Aclaraciones
Los precios en pesos argentinos son ilustrativos. La confirmación del pedido es demostrativa y no procesa pagos. El formulario usa el endpoint Formspree proporcionado para el proyecto; el servicio puede solicitar activar/verificar el formulario. El catálogo funciona aunque la API externa no esté disponible.
