# TPC & WKMONTAJES

Aplicación web inicial para gestionar montajes de cocina con Supabase.

## Incluye
- Acceso y registro mediante Supabase Auth.
- Panel con pendientes, incidencias y finalizadas.
- Alta, edición, cambio de estado, búsqueda y eliminación con confirmación.
- Adjuntos en Storage privado (PDF e imágenes).
- Diseño responsive y base PWA con manifest y service worker.

## Configuración
El proyecto usa el proyecto Supabase `ikntxjhplnykjziqmrzu`. La clave publishable está en el cliente y no es una clave secreta. No introducir nunca una service_role key en el navegador.

Para usarlo, despliega la rama `main` en Vercel y crea una cuenta de usuario desde la pantalla inicial. Comprueba en Supabase Auth que el método Email esté habilitado y configura las URLs permitidas para el dominio final de Vercel.

## Estructura
- `index.html`: aplicación.
- `manifest.webmanifest`: metadatos de instalación.
- `sw.js`: caché básica de recursos estáticos.

Esta es una primera versión funcional de base; conviene probar registro, políticas RLS, subida de archivos y experiencia móvil antes de usarla con datos reales de clientes.