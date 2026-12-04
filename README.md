# STUDIA AI — primera versión móvil

## Qué incluye
- Interfaz móvil adaptable, con estilo cálido y premium.
- Guardar apuntes escritos o pegados, por asignatura.
- Crear tarjetas manualmente y generar tarjetas sencillas desde frases de apuntes.
- Cuestionarios básicos de opción múltiple a partir de los apuntes.
- Feedback visual al acertar o fallar y resumen de progreso.
- Persistencia local en el dispositivo y soporte PWA básico.

## Cómo probarla
1. Descomprime el ZIP.
2. Abre `index.html` en un navegador moderno para una prueba rápida.
3. Para instalarla como PWA, súbela a un hosting HTTPS (por ejemplo, un hosting estático) y abre la URL en el móvil.
4. En iPhone: abre la web con Safari → Compartir → Añadir a pantalla de inicio.
5. En Android: menú del navegador → Instalar aplicación / Añadir a pantalla de inicio.

## Límites importantes de esta versión
- No incluye todavía un modelo de IA real ni conexión a un servidor.
- La creación de preguntas es una función local sencilla, no sustituye un generador semántico.
- No importa directamente PDF/DOCX; por ahora puedes pegar el texto.
- Los datos quedan guardados en el almacenamiento local del navegador y no se sincronizan entre dispositivos.
- No es todavía un paquete nativo listo para App Store.

## Camino hacia App Store
Para publicar una app nativa iOS hay que convertir el proyecto en una app iOS (por ejemplo con Capacitor), preparar iconos/capturas, configurar identificadores y firma, probar con TestFlight y enviar a revisión de Apple. La compilación y firma iOS normalmente requiere Xcode en macOS y una cuenta de desarrollador de Apple. Antes de publicar, habrá que añadir backend seguro para IA, cuentas/sincronización, política de privacidad, borrado/exportación de datos y pruebas de accesibilidad.

## Siguiente versión recomendada
1. Importación real de PDF y DOCX.
2. Backend seguro para IA (la clave API nunca debe ir dentro de la app).
3. Resúmenes y cuestionarios generados con IA y referencias al documento original.
4. Sincronización de apuntes entre dispositivos y copias de seguridad.
5. Empaquetado iOS/Android con Capacitor.
