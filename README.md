# Plan de asientos (Hillsong Buenos Aires)

Sitio estático: `index.html` + `supabase.js` (librería de Supabase 2.49.4, copiada acá para no depender de un CDN).

## Base de datos
Proyecto Supabase `seating-plan` (sa-east-1).
- `seats` (plan, seat, name, group, updated_by, updated_at). `plan` = `AAAA-MM-DD_HHMM`, p.ej. `2026-12-20_1030`. `seat` = fila + sección + número, p.ej. `1A03`, `10B11`.
- `people` (name): lista de personas para sugerir.
- Tiempo real activado en las dos tablas. Cualquiera con el link puede leer y editar (sin login).

La URL y la clave pública están en `window.SEATING_CONFIG`, en el `<head>` de `index.html`. La clave publicable es pública por diseño; la seguridad la dan las políticas RLS.

## Publicar en Vercel
Opción A (sin instalar nada): subí esta carpeta a un repo de GitHub y en vercel.com > Add New > Project > importá el repo. Framework preset: "Other". Sin build command. Output directory: la raíz.
Opción B (CLI): `npm i -g vercel` y dentro de la carpeta `vercel --prod`.
