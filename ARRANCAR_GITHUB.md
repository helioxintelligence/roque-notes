# 🔑 Arreglar el token de GitHub (roque-notes)

## Por qué falla

El remote tiene el token **dentro de la URL**, hardcodeado:

```
https://helioxintelligence:ghp_XXXX@github.com/helioxintelligence/roque-notes.git
```

Cuando el token caduca, **todos los push fallan** y el remote sigue apuntando al viejo.

**Mala práctica**: el token queda escrito en `.git/config` y en cualquier log.

---

## Solución definitiva: credential helper + token en fichero protegido

### Paso 1 — Generar el token

1. https://github.com/settings/tokens
2. **Generate new token (classic)**
3. Note: `roque-vps` · Expiration: `No expiration` · **Scope: `repo`**
4. Copiar el `ghp_...`

### Paso 2 — Guardarlo FUERA del repo

```bash
# Crear el fichero con permisos 600 (solo el usuario lo lee)
printf 'https://helioxintelligence:TU_TOKEN_AQUI@github.com\n' > ~/.git-credentials
chmod 600 ~/.git-credentials

# Activar el helper
git config --global credential.helper store
```

### Paso 3 — Limpiar la URL del remote (quitar el token viejo)

```bash
cd /opt/data/roque-notes
git remote set-url origin https://github.com/helioxintelligence/roque-notes.git
```

Comprobar que ya no hay token en la URL:
```bash
git remote -v
# debe mostrar: https://github.com/helioxintelligence/roque-notes.git
```

### Paso 4 — Probar

```bash
cd /opt/data/roque-notes
git push origin main
```

### Paso 5 — Verificar que subió

```bash
git log --oneline origin/main..HEAD
# sin salida = todo subido ✅
```

---

## Verificación automática (sin exponer el token)

```bash
cd /opt/data/roque-notes
git remote -v | grep -q 'ghp_' && echo "❌ token en URL" || echo "✅ URL limpia"
git log --oneline origin/main..HEAD | wc -l
```

---

## Riesgo si no se arregla

- **Los cambios se quedan solo en el VPS.** Si el VPS muere, se pierde el vault.
- **No puedes ver las notas en el móvil** desde la app de Obsidian.
- **Los backups no existen.**

---

## Alternativa sin token: SSH

Si prefieres no manejar tokens:

```bash
ssh-keygen -t ed25519 -C "roque-vps"
cat ~/.ssh/id_ed25519.pub
# → pegar en https://github.com/settings/keys
cd /opt/data/roque-notes
git remote set-url origin git@github.com:helioxintelligence/roque-notes.git
git push origin main
```

**SSH no caduca** y no hay secretos escritos. Es la opción más estable a largo plazo.
