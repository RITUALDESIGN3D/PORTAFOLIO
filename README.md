[README.md](https://github.com/user-attachments/files/36567773/README.md)
# Ritual Design · Diego Cote

Sitio web de portafolio y ventas de Ritual Design: diseño industrial, impresión 3D e ingeniería inversa.

## Contenido

```
index.html      → todo el sitio (estilos, textos y código en un solo archivo)
models/m0–m7    → modelos 3D del portafolio (convertidos desde los archivos STEP)
.nojekyll       → hace que GitHub Pages publique los archivos tal cual
README.md       → este archivo
```

## Publicar en GitHub Pages

1. Entra a github.com y crea un repositorio nuevo, por ejemplo `ritual-design`. Márcalo como **Public**.
2. En el repositorio, pulsa **Add file → Upload files**.
3. Arrastra **el contenido** de esta carpeta: `index.html`, la carpeta `models`, `.nojekyll` y `README.md`.
   - Si no ves `.nojekyll` (en Mac y Windows los archivos que empiezan con punto se ocultan), no pasa nada: el sitio funciona igual.
4. Pulsa **Commit changes**.
5. Ve a **Settings → Pages**.
6. En **Source** elige **Deploy from a branch**, en Branch elige **main** y la carpeta **/ (root)**, y pulsa **Save**.
7. Espera de 1 a 3 minutos. Tu sitio quedará en:
   `https://TU-USUARIO.github.io/ritual-design/`

Para que la dirección sea `https://TU-USUARIO.github.io/` (sin el nombre del repositorio), crea el repositorio con el nombre exacto `TU-USUARIO.github.io`.

## Editar textos

Todo está en `index.html`. Puedes editarlo directamente en GitHub con el ícono del lápiz y luego pulsar **Commit changes**; el sitio se actualiza en uno o dos minutos.

- Proyectos del portafolio: busca `const projects=[`. Cada proyecto tiene `n` (nombre), `c` (categoría), `d` (descripción) y `s` (datos de la ficha).
- Experiencia: busca `const exp=[`.
- Materiales: busca `const mats=[`.
- Correo de contacto: busca `ritualdesign.3d@outlook.com`.

## Agregar un modelo 3D nuevo

Los modelos están en un formato compacto que se genera a partir de archivos STEP. Para agregar uno, conviértelo igual que los demás (puedo hacerlo yo) y súbelo a `models/` con el siguiente número, por ejemplo `m8.txt`. Luego agrega en `const projects=[` una línea con `f:'m8'`.

## Dominio propio (opcional)

Si compras un dominio (por ejemplo `ritualdesign.com`):

1. En **Settings → Pages → Custom domain** escribe el dominio y pulsa **Save**.
2. En tu proveedor de dominio, crea un registro **CNAME** que apunte `www` a `TU-USUARIO.github.io`.
3. Activa **Enforce HTTPS** cuando GitHub lo permita.
