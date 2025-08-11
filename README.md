# FIFA Save — Alexis (Minimal & Seguro)

Versión local y minimalista para generar y descargar `Save.lua` y `CreditsHub.lua` directamente en tu navegador.

## Características
- **100% local** — no envía datos a servidores externos.
- **Colores minimalistas** y diseño limpio.
- **Inicio de sesión local** usando SHA-256 del password (hash en el archivo HTML).
- **Archivos Lua generados al instante** para descarga.

## Cómo usar
1. **Editar hash de contraseña**:
   - En el archivo `save_minimal_secure_alexis.html`, busca la línea:
     ```js
     const PASSWORD_HASH_HEX = "e3b0c442...";
     ```
   - Sustituye por el SHA-256 de tu contraseña.  
     Para generarlo en terminal (Linux/Mac):  
     ```bash
     echo -n "tu_contraseña" | openssl dgst -sha256
     ```
2. Abre el archivo `save_minimal_secure_alexis.html` en tu navegador.
3. Inicia sesión con tu usuario y contraseña configurada.
4. Descarga los archivos Lua generados.

## Subir a GitHub
```bash
git init
git add save_minimal_secure_alexis.html README.md
git commit -m "Versión minimal y segura (Alexis)"
git branch -M main
git remote add origin https://github.com/tu_usuario/tu_repo.git
git push -u origin main
```

---
**Nota:** Esta solución es local. Para multiusuario o mayor seguridad, se recomienda implementar un backend seguro.
