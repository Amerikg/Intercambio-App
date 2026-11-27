# Cambios Realizados - Intercambio-App

## 1. ✅ Correo de Martha agregado manualmente
- **Archivo**: `Integrantes.txt`
- **Cambio**: Se agregó el correo `martha@email.com` al lado del nombre de Martha en la Familia 6
- **Estado**: Completado

## 2. ✅ Links como hipervínculos en "Ideas a regalar" y "Lo que nos gusta"
- **Archivo**: `app.js`
- **Cambio**: Se agregó la función `linkifyText()` que:
  - Detecta URLs en el texto (http:// o https://)
  - Convierte automáticamente en hipervínculos clickeables
  - Los links se abren en nueva pestaña (`target="_blank"`)
  - Se aplicó a ambos campos: "Le gusta" (tastes) e "Ideas para regalar" (wishlist)
- **Estado**: Completado

## 3. ⚠️ Eliminar reglas de Sofia y Leo
- **Archivo**: Base de datos Supabase (tablas `draw_giver_rules` y `draw_receiver_rules`)
- **Acción requerida**: Se debe acceder a Supabase SQL Editor y ejecutar:
  ```sql
  -- Eliminar reglas donde Sofia o Leo son quienes regalan
  DELETE FROM public.draw_giver_rules 
  WHERE giver_id IN (
    SELECT id FROM public.participants WHERE name IN ('Sofia', 'Leo')
  );
  
  -- Eliminar reglas donde Sofia o Leo son quienes reciben
  DELETE FROM public.draw_receiver_rules 
  WHERE recipient_id IN (
    SELECT id FROM public.participants WHERE name IN ('Sofia', 'Leo')
  );
  ```
- **Estado**: Pendiente (requiere acceso a Supabase)

## Resumen
Los cambios en archivos locales han sido completados. La eliminación de reglas de Sofia y Leo debe hacerse directamente en la consola SQL de Supabase.
