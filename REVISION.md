# Revisión del PR `pista-4` → `main`

**Estado: 🔴 Request changes (se piden cambios)**

El cambio en `clave.txt` es correcto (`4: SHIP`), pero el mensaje del commit es
`cosas`, que no explica **qué** se cambia ni **por qué**. Dentro de un mes nadie
sabrá qué hace este commit leyendo `git log`.

Cambio solicitado:

- Reescribe el mensaje para que sea descriptivo, por ejemplo:
  `pista 4: añade SHIP en la línea 4 de clave.txt`
- Recuerda: verbo en presente + qué cambia + dónde.
