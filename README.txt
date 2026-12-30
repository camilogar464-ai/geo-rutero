GEO RUTERO - Proyecto estático para Vercel

CONTENIDO
- index.html: aplicación web actual.

DESPLIEGUE RÁPIDO
1. Entra a https://vercel.com/new
2. Selecciona "Deploy" / "Import" según la opción disponible.
3. Si te permite desplegar desde una carpeta, arrastra esta carpeta o su contenido.
4. Si solicita un repositorio Git, crea uno nuevo en GitHub, sube index.html y conéctalo a Vercel.
5. Vercel detecta que es un sitio estático; no requiere framework ni comando de build.

IMPORTANTE SOBRE LOS DATOS
Esta versión conserva el comportamiento original: los registros se guardan en el almacenamiento local del navegador
(localStorage). Publicarla en Vercel NO hace que los registros se compartan entre celulares.
Para que Camilo y Luis Fernando vean y editen la misma lista, hay que conectar una base de datos compartida
(por ejemplo Supabase), configurar sus credenciales y aplicar reglas de acceso. No introducir claves secretas
en el HTML público.
