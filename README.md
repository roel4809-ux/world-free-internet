# WORLD FREE INTERNET — versión inicial

## Qué hace
- Muestra un mapa basado en OpenStreetMap.
- Busca objetos registrados con etiquetas `internet_access` o `wifi` en el área visible.
- Usa la ubicación del teléfono solo después de que el usuario dé permiso.
- No recopila contraseñas, no intenta acceder a redes privadas y no crea conexión por sí misma.

## Limitaciones importantes
- La base de datos comunitaria es incompleta y puede estar desactualizada.
- Un registro no garantiza que el Wi-Fi siga activo, sea gratuito o permita navegación.
- La consulta requiere que el teléfono ya tenga alguna conexión a Internet.
- Los satélites no pueden usarse como fuente gratuita de Internet sin compatibilidad, cobertura, equipo y autorización del proveedor.
- La aplicación es una primera prueba, no ofrece Internet ilimitado ni cobertura mundial garantizada.

## Cómo publicarla gratis desde Android
1. Abre GitHub en el navegador y crea una cuenta si aún no tienes una.
2. Crea un repositorio público llamado `world-free-internet`.
3. Sube los cuatro archivos de esta carpeta manteniendo sus nombres y estructura.
4. En el repositorio entra en Settings → Pages.
5. En Build and deployment selecciona Deploy from a branch, elige `main` y `/ (root)`, y guarda.
6. GitHub Pages mostrará la dirección HTTPS de la aplicación. Ábrela en Chrome y usa el menú ⋮ → Añadir a pantalla principal.

La ubicación suele requerir HTTPS. Si la consulta Overpass falla por límites temporales, inténtalo más tarde.
