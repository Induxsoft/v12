# Casos de prueba de `v12`

## `deployv12`: archivos que el paquete ya no trae (1.0.260, Mercurio)

Ensayo de la actualización de `main` a Mercurio (bandeja `20261225-2195`, `v12_qa/herramientas/mercurio/reemplazo/ensayo/`).
Descomprimir encima no borraba lo que la versión nueva quitó: tras actualizar quedaban 372 archivos de `main` (189
`model.dk`, `list.dk` o `form.dk` junto al `controller.dk` nuevo), y tras la reversa (zips de `main` con número mayor)
quedaban los `controller.dk` y `vista.json` de Mercurio y 92 pantallas respondían 500.

Ahora, tras desplegar cada zip, se guarda su lista en `_deployed/<fuente>/<zip>.files`; en el siguiente despliegue se
aparta a `_deployed/<fuente>/_quitados/<zip>/<fecha>/` lo que estaba en la lista anterior y ya no viene. Sin lista
anterior se usa `_deploy/quitar/<zip>.txt` (lo que la rama `mercurio` borró de `main`, sin nada que traiga otro zip).

| Caso | Qué hacer | Resultado esperado |
|---|---|---|
| DQ1 | `updatev12` de `main` a Mercurio en una raíz sin `.files` | Los 372 archivos de `_deploy/quitar/` quedan en `_quitados/`; ninguno en la raíz; un `.files` por zip |
| DQ2 | Repetir `updatev12` | No despliega ni aparta nada |
| DQ3 | Reversa: `updatev12` con los zips de `main` con número mayor (y este `deployv12`) | Se apartan los 572 archivos que solo trae Mercurio y vuelven los de `main`; el humo contra `main` sin 500 |
| DQ4 | Un archivo que pasó de un paquete a otro | No se aparta (está en el zip nuevo o en el `.files` del otro) |
| DQ5 | Primer despliegue de un paquete (instalación nueva) | No aparta nada |
