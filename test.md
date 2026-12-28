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

## Bases que vienen de R5: modelo inferido encima de los paquetes (1.0.261, Mercurio)

Bandeja `20261225-2122` (`v12_qa/propuestas/mercurio/paridad/bases-que-vienen-de-r5.md`). `r5iv12` (hasta 1.0.x; 1.1.1 ya
no lo hace con V12 instalado) terminaba con `dbm.inferModel`, que deja en `sys_model_log` un modelo inferido de toda la
base encima de los de los paquetes. `dbm.installModel` compara contra él y rechaza 12 paquetes por marcas que la
inferencia ve distintas (`isKey` de un único no nulo sin llave primaria, `isUnique` de una llave, `isRequired`), sin
error visible: `updatev12` seguía y Mercurio quedaba sin `sys_user_fields`.

- `v12.install.lib.dk`, `concilia_modelo_inferido`: antes de instalar el modelo, si hay un modelo inferido después del
  primer `.ddm` instalado, devuelve al modelo guardado las marcas `isKey`, `isUnique`, `isRequired` e
  `isAutoIncrement` de cada columna como las declaró el último paquete que la instaló con éxito, y agrega un renglón
  `<paquete>.ddm (concilia el modelo inferido)`. Tipos y tamaños no se tocan. Solo MySQL.
- Si un paquete no se instala, `v12.install.lib.dk` deja el error en un archivo de marca y `installv12` dice
  «installv12: ERROR en <paquete>/_install/install.dkl: …», sigue con los demás y sale con 1. `updatev12` lo anota
  («RESULTADO: ERROR, no se instalaron: …») y, en consola, sale con error.
- T041: al importar `blockdocumentos.csv`, `FUltimo` no baja (las filas heredadas con `sys_recver` 0 o nulo volvían a 0).

| Caso | Qué hacer | Resultado esperado |
|---|---|---|
| R5-1 | Base con historia + `sys_recver` nulo + `r5iv12` 1.0.12; actualizar como `updatev12` (un `installv12` por paquete) | Los 35 paquetes salen con 0 e instalan su modelo; «Modelo inferido: 29 marcas devueltas…» una vez; 6 columnas nuevas; nada de menos |
| R5-2 | La misma base después de una actualización fallida con el instalador anterior (23 de 35 al día) | Los 12 que faltaban se instalan; nada de menos |
| R5-3 | Repetir la actualización | Nada que instalar; si se fuerza, «Modelo inferido» ya no cambia nada |
| R5-4 | Base sin modelo inferido encima | Mismo DDL, byte a byte, que el instalador anterior; misma estructura y mismos renglones |
| R5-5 | Una incompatibilidad real (marca cambiada en el modelo guardado de una base normal), `installv12 packs=pos,ventas` | pos: «installv12: ERROR en pos/_install/install.dkl…»; ventas se instala; salida 1 |
| R5-6 | Bloques de `blockdocumentos` con `sys_recver` nulo y `FUltimo` > 0; instalar `dbext` | «FUltimo del bloque N se conserva en …»; la siguiente remisión sigue el folio |
| R5-7 | SQL Server | `concilia_modelo_inferido` no hace nada (motor de la conexión distinto de MY_SQL) |
