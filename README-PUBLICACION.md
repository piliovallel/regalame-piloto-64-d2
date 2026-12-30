# Regálame 6.4 D3 — actualización del piloto existente
Mantiene el Worker `regalame-piloto-64-d2`, la dirección publicada y la base D1 actual. Sin pagos reales. La versión antigua Regalame 6.0 no cambia.

## Antes de subir archivos a GitHub
En D1, seleccionar EXCLUSIVAMENTE `regalame-piloto-64-d2`. En Console ejecutar:
```sql
PRAGMA table_info(pilot_lists);
```
Si `recipient_name` y `celebration_date` no existen, ejecutar por separado:
```sql
ALTER TABLE pilot_lists ADD COLUMN recipient_name TEXT CHECK(recipient_name IS NULL OR length(recipient_name) BETWEEN 1 AND 60);
ALTER TABLE pilot_lists ADD COLUMN celebration_date TEXT CHECK(celebration_date IS NULL OR length(celebration_date)=10);
```
Confirmar nuevamente con PRAGMA. Si existe alguno, ejecutar SOLO el que falta. No borrar tablas ni ejecutar las migraciones 0001/0002 de nuevo: el esquema anterior se creó manualmente. Se conservan las listas y aportes de D2. Las filas históricas tienen los dos campos nuevos nulos.

## Publicación
Subir los cinco archivos, descomprimidos del ZIP, a la raíz del mismo repositorio existente `regalame-piloto-64-d2`. No abrir/regenerar el tar ni cambiar el nombre del Worker. El commit a main activa la publicación automáticamente. No ejecutar los scripts antiguos incluidos para otras versiones.
- Build command (sin cambios): `tar -xzf regalame-source.tar.gz && npm run typecheck && npm run build`
- Deploy command (sin cambios): `npx wrangler@4.177.0 deploy`
- Root directory: /
- Para revisar demos históricas localmente, usar `npm run dev` o `npm run build -- --mode demo`. El build normal (production) oculta las rutas de demo, excepto las invitaciones históricas.
- No ingresar datos personales ni dinero real durante el piloto.
