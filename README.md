# cumplimiento-gpm
Cumplimiento de Planes desde Dashboard

## Vista anual por agrupación

Pestaña **Vista anual**. Tiene botones por agrupación de temas y, dentro de cada agrupación, botones por tema. Muestra el despliegue del año en una fila por plan y equipo.

- **Agrupaciones:** se definen en la constante `AGRUPACIONES` al principio del script. Los temas se comparan con la columna Tema de la hoja de planes, sin distinguir mayúsculas, acentos ni plurales. Si un tema no está en ninguna agrupación, aparece en "Otros temas".
- **Marcas en cada mes:**
  - ✓ Cumplido, en el mes de la Fecha Fin de la OM cerrada.
  - › Mes en que estaba programado, cuando se cumplió en un mes posterior.
  - R Mes programado original de una OM reprogramada.
  - ↻ Mes al que se reprogramó, según la Fecha Fin de la OM abierta. "!" indica que esa nueva fecha ya pasó o que no hay nueva fecha.
  - ✕ Vencido sin cerrar.
  - • Por vencer.
  - – Excedente sobre la frecuencia (no cuenta).
- Las reprogramaciones que pasan al año siguiente se muestran en la última columna.
- **OM involucradas:** debajo del N° de plan y del equipo se listan las OM de esa fila, para buscarlas en SAP. El color indica el estado: verde = cerrada, naranja = reprogramada, azul = pendiente, gris = otro estado. Al pasar el mouse se ve el estatus SAP y las fechas de inicio y fin. El buscador también encuentra por N° de OM y el CSV trae la columna OM.
- El Resumen incluye un panel de cumplimiento por agrupación que lleva a esta vista.
- En el Resumen, al tocar el % de **Cumplimiento a la fecha** se abre un gráfico con las agrupaciones de 0 a 100 %. Cada barra lleva al despliegue de esa agrupación.
- **Llamados vencidos pendientes** (Resumen y cada tema): la columna "Grupo planif." trae el grupo de planificación de la OM (columna Grupo de la bajada). Si la OM no lo trae, se usa el GrP de la hoja de planes. También sale en el CSV.

## Margen de cierre (mes en curso)

Con el corte **Hoy**, un llamado del mes en curso que todavía no se cerró se considera **pendiente**, no vencido, aunque su fecha ya haya pasado. El equipo de mantenimiento suele cerrar las OM cerca de fin de mes.

- Vencen los llamados programados hasta el último día del mes anterior.
- Con el corte **Cierre de mes**, vence todo lo programado hasta el último día de ese mes.
- El mismo criterio se aplica al backlog y a la pestaña Seguimiento OM.

## Planes sin OM en el año

En la Vista anual hay un selector **"Planes sin OM en el año"**. Abarca los casos "Sin OM en el dashboard" y "Sin OM en el año" (tienen OM, pero de otros años).

- **Incluir:** comportamiento original.
- **Ocultar del cálculo y la vista:** esos planes no se cuentan en ninguna vista (planes, equipos, llamados esperados, pestañas). Siguen apareciendo en Control de datos.
- **Ver solo estos:** la grilla muestra solo esos planes, por agrupación, sector y tema, para revisarlos en SAP. El CSV trae la columna Situación.

La elección queda guardada en el navegador. Esos planes no tienen llamados vencidos, así que no modifican el % de cumplimiento a la fecha.

## Relevamiento de planes (nov-2026)

La constante `RELEVAMIENTO` (al principio del script) carga el relevamiento "Observaciones de Planes", plan por plan. Prevalece sobre la bajada de SAP y solo se aplica al año `RELEV_ANIO` (2026).

- **Eliminar del tablero:** planes no activos o con un error a corregir. No se muestran ni cuentan, y sus OM salen también del backlog.
- **Acomodar la frecuencia para 2027:** quedan fuera de 2026. Se reincorporan en 2027, después de ajustar la frecuencia en SAP.
- **Realizado:** cuenta como cumplido aunque la OM falte en la bajada, esté NEJE o figure en la lista de anuladas. Se marca en el mes de la fecha de realización.
- **Pendiente / Traer a diciembre:** se programa como llamado pendiente en diciembre. Con el corte Hoy no figura como vencido; con el corte Cierre de diciembre, sí.
- **Dar de alta equipo en SAP y lanzar plan:** se lista en Control de datos y no cambia el cálculo.
- Si el relevamiento trae N° de OM, el ajuste es por equipo: esa OM representa al equipo y las otras OM del mismo plan y ubicación técnica en el año quedan reemplazadas. Sin N° de OM, el ajuste es por plan, y si no hay OM en la bajada se agrega un llamado "s/OM".
- Lo confirmado por el relevamiento no se toma como excedente sobre la frecuencia.
- En la Vista anual las marcas ajustadas llevan un asterisco (*), y el detalle se ve al pasar el mouse. En Control de datos hay un panel con cada fila del relevamiento y la OM con que quedó en el tablero.

## Revisión de OM (28/12/2026)

Decisión OM por OM sobre las órdenes abiertas. Prevalece sobre la bajada de SAP y sobre el relevamiento, y se aplica en todas las pestañas.

- `OM_REV_ELIMINAR` (12 OM): no se muestran ni cuentan.
- `OM_REV_CUMPLIDA` (43 OM: 23 relevamientos UPCCI del plan 29919, 4 mantenimientos menores de EC-4003, EC-4004, SA-4013 y SA-4014, 3 de PC Salliqueló: válvulas reguladoras, iluminación de emergencia y elementos de protección, la protección anticorrosiva de PC Tratayén, la verificación de XNV313 y XNV52001 el engrase de XNV302 y las 9 repuestas el 29/12/2026: 8 engrases del plan 29931 y la verificación de XNV12001): cuentan como cerradas aunque sigan abiertas en SAP. En la Vista anual el ✓ sale en el mes de la Fecha Fin de la bajada, salvo que la OM tenga otra fecha en `OM_REV_FECHA`.

- `OM_AGREGADAS` (2 OM: 101146724, PSV-2231, y 101086302, FS-1111): cerradas en SAP que no vienen en la bajada. Se agregan a mano hasta que una bajada las traiga. La 101086302 se ve en Seguimiento OM pero no suma al cumplimiento, porque su plan (31084) es bienal con próxima actividad 2027.

## Motivo de lo pendiente (dic-2026)

La constante `MOTIVOS` marca las OM abiertas con un color propio y un cartel emergente, en todas las tablas y en la Vista anual. No cambia el cálculo: siguen contando como pendientes. Al cerrarse la OM, la marca desaparece sola.

- **Falta de acceso por superficiario** (violeta): toda OM abierta de la XNV302, por ubicación técnica o descripción.
- **Falta de medios de acceso en altura** (verde azulado): PSV cuyo Comentario en la bajada menciona "andamio".

## Cumplimiento por equipo (dic-2026)

Los planes que generan una OM por equipo traen una fila por equipo en la hoja de planes, y la frecuencia se aplica a cada equipo por separado. Si las OM cerradas de un equipo ya cubren lo que exige la frecuencia (por ejemplo, un plan anual con una OM cerrada en el año), las demás OM abiertas de ese equipo quedan como excedentes: no cuentan como vencidas ni como pendientes, y el equipo queda al 100 %. En la Vista anual esas OM se ven en gris y tachadas, con la marca – en su mes. Lo que el relevamiento de planes confirma como pendiente se respeta.

## Planes excluidos en forma permanente

La constante `PLANES_EXCLUIDOS` (al principio del script) lista los planes que nunca se consideran, en cualquier año y con cualquier bajada de SAP: no se muestran, no cuentan en el cumplimiento y sus OM salen del backlog. A diferencia del relevamiento, no depende de `RELEV_ANIO`.

- **31797** · Visita obligatoria a punto de recepción: es una auditoría del ente regulador. No tiene programa de visitas, se avisa con una semana de anticipación y se registra fuera de plan. Plan a eliminar en SAP.

## Frecuencias ajustadas en forma permanente

La constante `FRECUENCIA_AJUSTADA` fija la frecuencia de un plan por encima de la columna Frecuencia de la hoja Planes, para que el ajuste no se pierda si se vuelve a pegar la bajada de SAP.

- **31407, 31408, 31409 y 31410** (electrocompresores de aire EC-4001, EC-4002, EC-4011 y EC-4012): anual en lugar de cuatrimestral (dic-2026). También se corrigió en la hoja Planes.

## Seguimiento OM (dic-2026)

La pestaña **Seguimiento OM** reemplaza al tablero `jostt`. Desde el 29/12/2026 ese repo aloja una réplica con la planilla del otro coordinador, para comparar los dos modelos.

- Cuenta **órdenes**, incluidas las correctivas (sin N° de plan). El % del Resumen cuenta **llamados**: por eso los dos porcentajes no son iguales.
- Muestra la situación a hoy y no depende del selector Corte.
- Lista solo órdenes que están en la bajada. Los planes del relevamiento sin OM en la bajada no aparecen acá, pero siguen contando en Resumen y Vista anual.
- Contenido: totales por estatus, tipo de mantenimiento, equipos principales, y detalle con filtros, buscador y CSV.
- **Equipos principales:** las OM de plan se asignan con `PLANES_SEGUIMIENTO` (N° de plan) y las correctivas con `SEG_UT` (ubicación técnica). Una ubicación general, como la usina, no se asigna a una máquina.
- Usa las mismas listas que el resto del tablero: `OM_ANULADAS`, `RELEVAMIENTO` y `PLANES_EXCLUIDOS`.

## Órdenes que pasan de un año al otro (29/12/2026)

Una orden **de plan** que empezó el año anterior y termina en el año del tablero (Fecha Fin) cuenta en el año del tablero, porque las reprogramaciones la trajeron a esa línea de tiempo. En el cálculo y en la Vista anual se ubica en el mes de su Fecha Fin. La función es `vieneDelAnterior`.

- Las correctivas se toman siempre por su fecha de inicio: las de 2025 no se muestran.
- Por esta regla los 34 mantenimientos de TEG (plan 30180) volvieron a contar en 2026. En `RELEVAMIENTO` pasaron de "2027" a "revisar": la frecuencia en SAP se sigue acomodando para 2027.

## Año fijo (dic-2026)

La constante `ANIO_FIJO` deja el tablero en un año aunque cambie el calendario. Hoy vale `2026`. Terminado ese año, el corte "Hoy" pasa a llamarse "Cierre del año" y todo se calcula al 31/12. Seguimiento OM cuenta solo las órdenes de ese año (desde el 29/12/2026; antes contaba todas las de la hoja). Con `null` el tablero vuelve a seguir el año en curso.
