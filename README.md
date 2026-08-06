# Q.Vita Smart TV - Documentación del Proyecto de Marketing y Páginas de Producto

Este repositorio contiene las páginas web interactivas de marketing para el televisor ficticio Samsung Q.Vita Smart TV. Las páginas han sido mejoradas utilizando HTML5, CSS3 y JavaScript nativo (Vanilla), evitando estrictamente el uso de librerías o frameworks externos para garantizar un alto rendimiento y el cumplimiento de las directrices de la marca Samsung.

## Estructura de Archivos

- `Smart TV_Main Page.html`: Página de inicio promocional principal (versión en inglés).
- `Smart TV_Main Page_Kor.html`: Página de inicio promocional principal (versión en coreano).
- `Smart TV_Detail Page.html`: Página interactiva de detalles de producto y compra (versión en inglés).
- `Smart TV_Detail Page_Kor.html`: Página interactiva de detalles de producto y compra (versión en coreano).

## Mejoras Implementadas

El código ha sido actualizado de plantillas de diseño estáticas a páginas dinámicas interactivas del lado del cliente. A continuación se presenta un desglose de las características implementadas.

### 1. Sistema de Precios Dinámicos
- **Cálculo en Tiempo Real**: La selección de los diferentes tamaños de televisor (65, 75 y 85 pulgadas) recalcula instantáneamente los puntos de precio en pantalla.
- **Fórmulas de Descuento**: Calcula automáticamente los descuentos promocionales establecidos, los descuentos adicionales por pago con tarjeta (como la oferta de Tarjeta Samsung) y el financiamiento correspondiente a 36 meses sin intereses.
- **Transiciones Visuales**: Utiliza transiciones CSS para actualizar las cifras de los precios de forma fluida, evitando saltos bruscos en el diseño del contenido.

### 2. Interfaz de Muestras de Color Premium
- **Muestras Interactivas**: Se reemplazaron los menús desplegables de color estándar por botones circulares interactivos que reflejan las opciones Midnight Black y Platinum Silver.
- **Efectos de Imagen Visuales**: Al seleccionar la opción "Platinum Silver", se aplica un filtro CSS personalizado (ajuste de brillo, contraste y desaturación metálica) sobre la imagen principal del producto.

### 3. Sincronización de Carrito de Compras
- **Indicador de Cabecera**: El icono de carrito en la cabecera cuenta con un distintivo dinámico que muestra la cantidad acumulada de productos.
- **API de Almacenamiento Web**: Utiliza `localStorage` para sincronizar el estado del carrito entre la página de inicio y la página de detalles, actualizándose inmediatamente en todas las pestañas abiertas del navegador.

### 4. Notificaciones Flotantes de Retroalimentación (Toasts)
- **Confirmación de Acción**: Al hacer clic en los botones de "Añadir al Carrito" o "Comprar Ahora", se despliega una notificación flotante en la esquina inferior derecha.
- **Localización**: Los mensajes de notificación están completamente traducidos según la versión de idioma de la página correspondiente.

### 5. Navegación y Menús Desplegables Avanzados
- **Mega Menús en Cabecera**: Al pasar el cursor sobre las opciones de "Mobile" o "TV & AV" (o sus equivalentes en coreano), se desliza un panel de mega menú que detalla subcategorías de productos (como series Galaxy o gamas OLED/QLED).
- **Sugerencias de Búsqueda**: Al enfocar la barra de búsqueda, se despliega una lista de sugerencias con enlaces de modelos pertinentes.

### 6. Secciones Colapsables (Acordeones)
- **Preguntas Frecuentes**: Implementación de un widget de acordeón para las dudas recurrentes de los usuarios.
- **Mecanismo de Transición**: Utiliza transiciones de altura en CSS nativo para expandir y colapsar los paneles de forma fluida, rotando los iconos indicadores (＋/－).

### 7. Navegación de Desplazamiento
- **Botón de Retorno al Inicio**: Un botón flotante aparece en la esquina inferior una vez que el usuario se desplaza más de 400 píxeles hacia abajo, facilitando el retorno suave a la barra de menú superior.

## Verificación y Configuración

Para inspeccionar la aplicación:
1. Abra los archivos `Smart TV_Main Page.html` o `Smart TV_Main Page_Kor.html` en un navegador web estándar (Google Chrome, Microsoft Edge o Safari).
2. Pase el cursor sobre las opciones de navegación en la cabecera para visualizar los paneles del mega menú.
3. Haga clic en el botón de acción del banner principal para acceder a la vista de detalles del producto.
4. Interactúe con las listas de tamaños, las muestras de color, los botones de compra y los acordeones para verificar las actualizaciones dinámicas.
