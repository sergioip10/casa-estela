# Casa Estela

Versión web estática y compartible del proyecto de nuestra casa futura (promoción Estela, Portal 2, P02-B): maqueta 3D interactiva con Three.js fiel a la distribución del plano comercial, plano 2D dibujado desde las mismas coordenadas, tres propuestas de vivienda completa con pros y contras, criterio de coherencia decorativa, checklist de decisiones y presupuesto orientativo por estancia.

## Decorar en pareja

La sección «Decorar» convierte la maqueta en un editor:

- **Arrastrar muebles** con el dedo o el ratón, con colisiones: no atraviesan paredes, pilares ni armarios, ni tapan puertas o pasos. El plano 2D se actualiza a la vez.
- **Tres propuestas aplicables con un toque** (equilibrada, social con cocina premium y cine/descanso), cada una con su color de acento.
- **Catálogo de 24 muebles con medidas reales** para añadir, girar, duplicar y quitar piezas, con deshacer.
- **Guardar diseños con nombre** en el navegador y **compartirlos por enlace**: el diseño viaja dentro de la URL, sin servidor ni cuentas; quien abre el enlace ve exactamente esa distribución y puede seguir editándola.
- **Lista de compra automática** del diseño con rangos orientativos, y avisos útiles como la distancia sofá–tele y el tamaño de tele recomendado.

Es una página única (`index.html`; la librería 3D se carga desde CDN) pensada para abrirla en el móvil. Las superficies son las del plano comercial; la geometría sigue su distribución (zona de noche al norte, salón y cocina abierta al sur, terraza y tendedero en la franja oeste, entrada por el sureste) con medidas aproximadas que habrá que confirmar en obra. Los precios de muebles son rangos orientativos de mercado.
