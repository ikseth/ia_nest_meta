# Change Requests (CR) entre capas del ente

Estado: activo (hogar autoritativo)
Version: 1.9 - 2026-11-30 (CR-0006 y edge CR-0004 entregados, cierre de H12)

Canal formal para que una capa solicite un cambio en el contrato de otra capa de
la que depende (tipicamente hacia el core). Complementa el grafo de dependencias
por SemVer (core ADR 0032), que define de QUIEN depende cada capa pero no COMO
se pide un cambio de vuelta.

Este es el hogar autoritativo del proceso y de los CR emitidos. Un CR es un
artefacto BILATERAL: no pertenece ni a la capa que lo emite ni a la que lo
decide, sino a las dos. Por eso vive en el taller y no en ninguna capa
(meta ADR 0001).

## Regla de oro

La capa de abajo PROPONE; la capa de arriba DISPONE. La capa origen justifica la
NECESIDAD y sugiere una forma; la capa destino decide su contrato, su forma y su
version. La forma sugerida no es vinculante. Solo el resultado reconciliado por
el usuario se registra (coherente con el modo multi-IA).

## Cuando se usa un CR

Cuando una capa necesita una capacidad o un cambio de contrato de una capa de la
que depende, y NO puede resolverlo en su propia capa. Si se puede resolver en la
propia capa (por ejemplo enriquecimiento sobre el core, via 2), no es un CR.

## Anatomia de un CR

Un fichero `CR-NNNN-<slug>.md` con:

- `id`, `fecha`, `capa origen`, `capa destino`, `estado`.
- Caso de uso motor (por que se necesita, con evidencia).
- Que se pide (la capacidad o cambio).
- Forma sugerida (contrato propuesto; NO vinculante).
- Impacto SemVer previsto en la capa destino y version que necesitaria la origen.
- Alternativas consideradas y por que no bastan.
- Tension doctrinal, si la hay (que ADRs toca).

La numeracion `NNNN` es correlativa POR CAPA ORIGEN. Un CR se cita como
`<origen> CR-NNNN` (por ejemplo `extended CR-0001`), igual que los ADR se citan
como `<repo> ADR NNNN`.

## Estados

    propuesto -> aceptado | reformulado | rechazado -> entregado

## Donde vive cada CR

Arbol por capa origen, con el estado proyectado en el directorio:

    docs/change_requests/
      from-<capa-origen>/
        solicitado/     CR abiertos
        resuelto/       CR cerrados

**El campo `estado` del fichero es autoritativo. El directorio es su proyeccion
gruesa**, y responde a la pregunta "que hay abierto" sin leer los ficheros:

- `solicitado/` mientras el estado sea `propuesto`, `aceptado` o `reformulado`.
- `resuelto/` cuando sea `entregado` o `rechazado`.

Mover el fichero es parte de cerrar el CR. Si directorio y campo divergen, manda
el campo y el fichero esta mal colocado.

El arbol por origen responde "que he pedido yo". La pregunta complementaria
-"que me deben decidir a mi"- la responde el indice de abajo, que lleva ambos
ejes. No hay un segundo arbol por destino: duplicaria el estado.

## Flujo

1. La capa origen redacta el CR en este repo, bajo
   `from-<su-capa>/solicitado/`, estado `propuesto`, y anade su linea al indice.
2. La capa origen NOTIFICA a la capa destino por un canal DURADERO (ver abajo).
3. La capa destino DISPONE: si acepta (o reformula), lo convierte en un ADR
   propio + item de su PLAN, con su forma y su version objetivo. Si rechaza, con
   motivo. El CR refleja el resultado en su campo `estado`.
4. Al entregarse (nueva version publicada de la capa destino), la capa origen
   actualiza su manifiesto de dependencias, marca el CR `entregado` y lo mueve a
   `from-<su-capa>/resuelto/`.

## La notificacion tiene que ser duradera

Lo que se exige es que la capa destino reciba el aviso por algo que SOBREVIVA a
la conversacion en que se produjo. El mecanismo concreto es libre. Valen:

- Un issue en el repo de la capa destino. Es la forma preferente cuando esta
  disponible: vive en el repo de quien decide y es visible sin conocer meta.
- Un brief de handoff en `docs/handoff/`, enlazado desde el indice de abajo.
  Sirve tambien cuando hay contexto que entregar y no solo un aviso.

NO vale como unica notificacion un hilo de conversacion con un agente. Se
evapora, y el siguiente agente que abra la capa destino no encuentra rastro: el
CR se quedaria esperando a alguien que no sabe que le esperan.

Esta regla se escribio pidiendo issue de forma obligatoria. Se relajo al primer
uso real, cuando resulto que la herramienta de issues no siempre esta a mano y
el requisito habria quedado incumplido por sistema. Lo que importaba era la
durabilidad, no el formulario.

## Indice de CR

| id | origen | destino | asunto | estado | version objetivo |
|---|---|---|---|---|---|
| [CR-0001](from-ia_nest_extended/resuelto/CR-0001-checkpoint-enriquecimiento-por-subtarea.md) | `ia_nest_extended` | `ia_nest_core` | checkpoint de enriquecimiento por subtarea en `task.run` | entregado | core `v0.4.0` (tramo B), publicada 2026-08-20 |
| [CR-0002](from-ia_nest_extended/resuelto/CR-0002-descubrimiento-de-capacidades.md) | `ia_nest_extended` | `ia_nest_core` | descubrimiento de capacidades en REST (`capability.list`) | entregado | core `v0.4.0` (tramo A), publicada 2026-08-20 |
| [CR-0003](from-ia_nest_extended/resuelto/CR-0003-identificador-de-build-en-la-respuesta.md) | `ia_nest_extended` | `ia_nest_core` | identificador de build en la respuesta, junto a `core_version` | entregado (reformulado, core ADR 0052) | core `v0.4.1`, publicada 2026-10-22 |
| [CR-0004](from-ia_nest_extended/resuelto/CR-0004-render-en-el-catalogo.md) | `ia_nest_extended` | `ia_nest_core` | el catalogo publica como se presenta cada capacidad | entregado (core ADR 0052) | core `v0.4.1`, publicada 2026-10-22 |
| [CR-0005](from-ia_nest_extended/resuelto/CR-0005-trace-en-prompt-stream.md) | `ia_nest_extended` | `ia_nest_core` | `prompt.stream` publica su `trace`, como sus hermanas | entregado (core ADR 0052) | core `v0.4.1`, publicada 2026-10-22 |
| [edge CR-0001](from-ia_nest_edge/resuelto/CR-0001-perfil-del-interlocutor-en-la-identidad.md) | `ia_nest_edge` | `ia_nest_core` | el contexto de identidad dice que clase de interlocutor es | entregado | core `v0.4.2`, publicada 2026-10-29 |
| [edge CR-0002](from-ia_nest_edge/resuelto/CR-0002-extended-compone-el-perfil-del-interlocutor.md) | `ia_nest_edge` | `ia_nest_extended` | extended transporta el perfil del interlocutor y lo compone | entregado | extended `v0.5.4` |
| [edge CR-0003](from-ia_nest_edge/solicitado/CR-0003-modo-iterativo-de-uso-normal.md) | `ia_nest_edge` | `ia_nest_extended` | un modo iterativo de uso normal: `task.stream` enriquecido y re-planificar con enriquecimiento | propuesto | lo que disponga extended (y el core, por su CR) |
| [external_home_assistant CR-0001](from-ia_nest_external_home_assistant/resuelto/CR-0001-herramientas-por-mcp-en-un-dominio.md) | `ia_nest_external_home_assistant` | `ia_nest_core` | el core invoca herramientas de una capa externa por MCP, desde un dominio y con politica por perfil | entregado (reformulado, core ADR 0053) | core `v0.5.0`, publicada 2026-11-06 |
| [CR-0006](from-ia_nest_extended/resuelto/CR-0006-contexto-del-turno-techo-y-efecto.md) | `ia_nest_extended` | `ia_nest_core` | contexto del turno (catalogo y marco), proveedores como techo, efecto lectura u orden, preguntar como resultado declarado (meta ADR 0017 y 0018) | entregado (tramo A core ADR 0054, tramo B core ADR 0055) | core `v0.6.0` (A) y `v0.7.0` (B), publicadas 2026-11-20 y 2026-11-24 |
| [CR-0007](from-ia_nest_extended/solicitado/CR-0007-inventario-de-la-casa-sin-estado.md) | `ia_nest_extended` | `ia_nest_external_home_assistant` | inventario de la casa sin estado y un token que solo lo lea (meta ADR 0018) | propuesto, en espera de meta `H13` (H12P7) | external_home_assistant `v0.2.0` (MINOR), al retomarse |
| [edge CR-0004](from-ia_nest_edge/resuelto/CR-0004-extended-compone-el-marco-de-la-conversacion.md) | `ia_nest_edge` | `ia_nest_extended` | extended transporta cuenta, persona y dispositivo y compone y guarda el marco (meta ADR 0017, H12P3, H12P5) | entregado (extended ADR 0017) | extended `v0.8.0`, publicada 2026-11-24 |

Notificacion a la capa destino:

| id | forma | referencia |
|---|---|---|
| CR-0001 | brief de handoff | [cr_0001_brief_core.md](../handoff/cr_0001_brief_core.md) |
| CR-0001 | respuesta del core | [cr_0001_respuesta_core.md](../handoff/cr_0001_respuesta_core.md) |
| CR-0002 | brief de handoff | [cr_0002_brief_core.md](../handoff/cr_0002_brief_core.md) |
| CR-0002 | respuesta del core | [cr_0002_respuesta_core.md](../handoff/cr_0002_respuesta_core.md) |
| CR-0003 | hallazgos que lo motivan | [avisos_al_core_desde_extended_2026-08-18.md](../handoff/avisos_al_core_desde_extended_2026-08-18.md) |
| CR-0004 | hallazgo que lo motiva | [avisos_al_core_desde_extended_2026-08-18.md](../handoff/avisos_al_core_desde_extended_2026-08-18.md) |
| CR-0005 | verificado por el cable contra v0.4.0 | (sin brief aparte: el caso esta en la ficha) |
| external_home_assistant CR-0001 | issue | ikseth/ia_nest_core#51 (cerrado al entregar) |
| CR-0003 | respuesta del core | [cr_0003_respuesta_core.md](../handoff/cr_0003_respuesta_core.md) |
| CR-0004 | respuesta del core | [cr_0004_respuesta_core.md](../handoff/cr_0004_respuesta_core.md) |
| CR-0005 | respuesta del core | [cr_0005_respuesta_core.md](../handoff/cr_0005_respuesta_core.md) |
| edge CR-0001 | issue en el core | [ia_nest_core#44](https://github.com/ikseth/ia_nest_core/issues/44) |
| edge CR-0002 | issue en extended | [ia_nest_extended#81](https://github.com/ikseth/ia_nest_extended/issues/81) |
| edge CR-0003 | issue en extended | [ia_nest_extended#82](https://github.com/ikseth/ia_nest_extended/issues/82) |
| CR-0006 | issue en el core | [ia_nest_core#57](https://github.com/ikseth/ia_nest_core/issues/57) |
| CR-0007 | issue en la capa de Home Assistant | [ia_nest_external_home_assistant#4](https://github.com/ikseth/ia_nest_external_home_assistant/issues/4) |
| edge CR-0004 | issue en extended | [ia_nest_extended#103](https://github.com/ikseth/ia_nest_extended/issues/103) |

## Avisos entre capas que NO son CR

Hallazgos medidos que una capa entrega a otra sin pedirle nada: no cambian
contrato y por tanto no abren CR, pero la capa destino tiene que poder
encontrarlos.

Se indexan AQUI, y no en un indice propio de `docs/handoff/`, por hogar unico
(convencion 6): este documento ya indexa briefs de handoff en su tabla de
notificacion, y el brief del 2026-08-18 esta enlazado desde ella. Un segundo
indice dejaria ese brief en dos sitios, que es justo el defecto que la regla
prohibe.

Esta tabla no cae en el deber de generar los indices del taller: ese deber
alcanza a los que REFLEJAN datos cuya fuente de verdad es el manifiesto de otra
capa (registro de capas, indice de contratos). Aqui la fuente de verdad son los
ficheros de al lado, en este mismo repo.

| fecha | emite | destino | asunto | notificado |
|---|---|---|---|---|
| [2026-08-18](../handoff/avisos_al_core_desde_extended_2026-08-18.md) | `ia_nest_extended` | `ia_nest_core` | el gate de la fase B3 no mira como termino la tarea; respuesta vaciada por exceso de contexto que pasa el gate | (enlazado desde CR-0003 y CR-0004) |
| [2026-08-22](../handoff/avisos_al_core_desde_extended_2026-08-22.md) | `ia_nest_extended` | `ia_nest_core` | el gate da verde a respuestas falsas y la cuarta linea sugerida no basta; planificador inestable; el `core.lab.example.yaml` publicado sirve el fallo que su propio comentario describe. Retira dos sospechas anteriores que resultaron artefactos de medir sobre ese ejemplo | [ia_nest_core#36](https://github.com/ikseth/ia_nest_core/issues/36) |
| [2026-10-20](../handoff/avisos_al_core_desde_extended_2026-10-20.md) | `ia_nest_extended` | `ia_nest_core` | el planificador emite planes con dependencias circulares (el core los rechaza con 400 y no replanifica); al descomponer descarta parte de la peticion sin que `requirements_covered` lo vea | pendiente |
