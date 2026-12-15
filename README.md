# Sistema de Rescate Animal — Design System

Esta entrega amplía la maqueta estructural HTML5 del Sistema de Rescate Animal mediante una biblioteca visual reutilizable desarrollada con CSS3 puro.

## Archivos
- index.html: página de inicio del sistema con navegación y tarjetas de acceso.
- reportar.html: formulario ciudadano con campos y validación nativa HTML5.
- rescates.html: tabla de consulta con estados visuales y badges.
- style.css: variables, componentes y reglas responsivas compartidas.

## Componentes reutilizables
- Botones primarios, secundarios y de contorno con estados hover, active y focus-visible.
- Formularios con etiquetas, controles, fieldsets, leyendas y estados de foco.
- Tarjetas para las funciones principales y resumen de estados.
- Badges para identificar casos atendidos, en seguimiento y en evaluación.
- Alertas informativas y de éxito.
- Tabla de rescates con encabezados, filas alternas y adaptación horizontal en pantallas estrechas.

## Design tokens
Los colores, tipografía, radios, sombras y espacios se definen como variables CSS en :root. La regla global box-sizing: border-box normaliza el cálculo de dimensiones.

## Ejecución
Mantenga los cuatro archivos en el mismo directorio y abra index.html en un navegador. Utilice el menú para navegar entre las tres páginas.

## Alcance
El proyecto continúa siendo una maqueta demostrativa. El formulario utiliza action="#" y no almacena ni transmite información a un servidor o base de datos. Los casos de rescate mostrados son ejemplos ficticios.
