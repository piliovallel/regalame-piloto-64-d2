# Regálame 6.4 D5 — importación de enlaces Lider
Actualización sobre D4 sin cambios de dirección, Worker, base D1 ni tasas. Sin pagos reales.
## Base de datos
No hacer cambios. D5 reutiliza la base actual y conserva las listas, regalos, aportes e invitaciones.
## Publicación
1. Descomprime el ZIP y sube sus cinco archivos a la raíz del repositorio existente `regalame-piloto-64-d2` (Add file → Upload files). No descomprimas el tar interno.
2. Haz commit en main (por ejemplo «Regálame 6.4 D5 – Importador Lider»).
3. Espera el build en Cloudflare.
- Build command (sin cambios): `tar -xzf regalame-source.tar.gz && npm run typecheck && npm run build`
- Deploy command (sin cambios): `npx wrangler@4.177.0 deploy`
- URL publicada: https://regalame-piloto-64-d2.piliovallel.workers.dev/regalame
- No ejecutar scripts antiguos ni migraciones.
## Prueba manual
Desde el enlace privado de una lista de prueba, abre Agregar regalo → Por link y pega el enlace completo:
https://www.lider.cl/ip/Refrigerador-Side-by-Side-No-Frost-555-Litros-MDRS710FGE50IN-Midea/00694046194209
El piloto inicia la búsqueda al pegar un enlace válido. También puedes pulsar Importar automáticamente. Revisa y edita los campos antes de guardar.
Si la tienda no permite acceder a sus datos, verás el nombre sugerido desde el enlace y la tienda Lider; ingresa el precio y demás datos manualmente, sin perder el enlace. No se inventan precio, descripción ni foto. El precio de catálogo puede cambiar. La foto puede depender de disponibilidad del CDN oficial.
La consulta real desde el Worker publicado, Safari móvil y Chrome móvil queda pendiente de verificar. Usa únicamente datos ficticios para las listas.
