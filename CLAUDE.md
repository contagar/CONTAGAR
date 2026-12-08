# CONTAGAR — Sitio web del estudio contable

Ficha del proyecto para Claude.

## Quién y para qué
- Sitio institucional de **CONTAGAR**, el estudio contable de **Paula García Conti** (Contadora
  Pública). Habla en español rioplatense y no es programadora: explicale en términos simples.
- Página única (landing) con: inicio, servicios (contabilidad, impositivo, auditoría,
  asesoramiento financiero, laboral/sueldos, RRHH…), nosotros y contacto.

## Cómo está armado
- `index.html` + `css/style.css` + `js/script.js`.
- `app.py` es un Flask mínimo que solo sirve los archivos estáticos (para publicarlo con
  `Procfile`/gunicorn). No hay base de datos.
- Paleta del sitio: la del Instagram @conta.gar, **azul marino / dorado / crema** (variables en
  `css/style.css`). El logo está pendiente: por ahora se muestra el texto
  "CONTAGAR" (hay una imagen de prueba `paralogo.jpeg`). No cambies el logo sin que Paula elija
  la versión definitiva.

## Reglas
- **Este repositorio es PÚBLICO**: cualquiera puede ver su contenido. Nunca agregues datos de
  clientes, contraseñas, correos privados ni información interna del estudio.
- Textos en español rioplatense, tono profesional y cercano.
- Antes de publicar cambios visibles, mostrale a Paula cómo queda (captura o vista previa).

## Probar
```
pip install -r requirements.txt
python app.py    # http://localhost:5000
```
