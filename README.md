# bim-timber-web

**BIM Timber Studio · Edición Madera**, publicada en <https://bim.vectorgeoespacial.com>.

Modelado BIM paramétrico de casas de madera que corre entero en el navegador:
entramado pieza a pieza (estándares CORMA, maestro y kits propios), cubicación,
planos, hojas y DXF. No hay servidor ni base de datos: los proyectos quedan en
el equipo de cada persona.

Esta carpeta es el resultado de compilar la suite (`npm run build:web:publicar`
en `bim-timber-studio`). No se edita a mano: para publicar una versión nueva se
reemplaza su contenido por el de la compilación nueva y se sube otra vez.

| Archivo | Para qué |
|---|---|
| `index.html`, `app.js`, `styles.css`, `manifold.wasm` | La aplicación |
| `CNAME` | Dominio propio en GitHub Pages (`bim.vectorgeoespacial.com`) |
| `.nojekyll` | GitHub Pages sirve los archivos tal cual |
| `_headers` | Encabezados para Netlify o Cloudflare Pages (GitHub los ignora) |
| `version.txt` | Versión y marca de compilación |

© Vector Geoespacial. Licencias de terceros en `app.js.LEGAL.txt`.
