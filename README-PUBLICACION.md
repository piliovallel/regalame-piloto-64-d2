# Regalame 6.4 D22
ANTES de subir: en Cloudflare D1 (regalame-piloto-64-d2) > Console, ejecutar:
CREATE TABLE IF NOT EXISTS pilot_rsvps (list_id TEXT NOT NULL, name_key TEXT NOT NULL, guest_name TEXT NOT NULL, attending INTEGER NOT NULL CHECK(attending IN (0,1)), updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP, PRIMARY KEY (list_id, name_key));
CREATE TABLE IF NOT EXISTS pilot_accounts (username TEXT PRIMARY KEY, auth_hash TEXT NOT NULL, vault TEXT NOT NULL, revision INTEGER NOT NULL DEFAULT 1, list_ids TEXT NOT NULL DEFAULT '[]', fails INTEGER NOT NULL DEFAULT 0, locked_until INTEGER NOT NULL DEFAULT 0);
Luego subir estos cinco archivos a la raiz del repositorio.
