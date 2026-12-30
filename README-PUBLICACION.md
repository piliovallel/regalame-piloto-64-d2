# Regálame 6.4 D2 — publicación de prueba independiente
Subir los cinco archivos de este paquete, descomprimido, a la raíz del repositorio regalame-piloto-64-d2.
No descomprimir regalame-source.tar.gz en GitHub.
Cloudflare Workers Builds:
- Nombre: regalame-piloto-64-d2
- Rama: main
- Build command: tar -xzf regalame-source.tar.gz && npm run typecheck && npm run build
- Deploy command: npx wrangler@4.177.0 deploy
- Root directory: /
La plataforma instala dependencias automáticamente según package-lock.json.
D1 PILOT_DB: regalame-piloto-64-d2. El esquema ya se creó manualmente en la consola (dos tablas y un índice).
NO aplicar las migraciones de nuevo en esa base: guest_name ya existe. Los archivos de migración originales se conservan en el tar.
No ejecutar los scripts antiguos de publicación incluidos en el tar; apuntan a una versión previa.
Sin cobros ni retiros reales. Utilizar datos ficticios durante la prueba.
Se cambió solo la configuración de destino y los identificadores del limitador; no se cambió la interfaz ni el Worker.
La publicación en Cloudflare y las pruebas entre celulares siguen pendientes.
