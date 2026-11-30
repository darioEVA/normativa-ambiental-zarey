Archivo de esta semana: https://github.com/darioEVA/normativa-ambiental-zarey/blob/claude/awesome-franklin-57sjla/normativa-ambiental-semana-2026-W49.md

> Nota: el archivo se guarda en la rama de trabajo `claude/awesome-franklin-57sjla` (la rutina no tiene permiso para escribir en `main`). El link apunta a esa rama; cuando se integre a `main`, la ruta equivalente será https://github.com/darioEVA/normativa-ambiental-zarey/blob/main/normativa-ambiental-semana-2026-W49.md

# Revisión normativa ambiental — Semana 2026-W49 (30-11-2026 al 06-12-2026)

Procedimiento: ZP-027 "Servicio de Identificación de Normativa Aplicable a Clientes" — Zarey Consultores. Ámbito: medio ambiente.

## Tabla resumen acumulada de la semana

| Mes | Día | Tipo de Norma | N° de Norma | Ministerio-Servicio | Link | Origen (Fuente fija / Ronda transversal) | Clasificación (Aplicable/Interés) |
|---|---|---|---|---|---|---|---|

_Sin filas registradas a la fecha._

---

## Detalle de hallazgos

### Ejecución lunes 30-11-2026

**Hallazgos nuevos: ninguno.**

Ventana revisada: 27-11-2026 al 30-11-2026 (3 días corridos + hoy). Fuentes diarias + fuentes semanales (lunes). No corresponden fuentes mensuales (el primer día hábil de diciembre es el martes 01-12-2026).

#### Incidencia técnica de la ejecución (importante)

- **Acceso directo a sitios .gob.cl no disponible en el entorno de ejecución.** El fetch directo a `www.diariooficial.interior.gob.cl` y a `mma.gob.cl` falló por resolución DNS ("host fuera de los dominios permitidos de la sesión"). No es un 403 anti-bot del sitio: es una restricción de red del entorno donde corre la rutina. Por instrucción del entorno no se siguieron probando más dominios (SMA, SNIFA, RETC, SERNAGEOMIN, DGA, Contraloría, SEA).
- Toda la revisión se hizo por **búsqueda web**. Los buscadores aún no indexan las ediciones del Diario Oficial del 27, 28 y 30-11-2026 (la más reciente indexada con material ambiental es la del 13-11-2026). Por eso, **"sin hallazgos" NO equivale a "sin publicaciones"**: el Diario Oficial de esos días debe revisarse manualmente o en la próxima ejecución.
- Acción sugerida: agregar `diariooficial.interior.gob.cl`, `mma.gob.cl`, `sma.gob.cl`, `snifa.sma.gob.cl`, `retc.mma.gob.cl`, `sea.gob.cl`, `sernageomin.cl`, `dga.mop.gob.cl`, `contraloria.cl`, `consultasciudadanas.mma.gob.cl` y `planesynormas.mma.gob.cl` a los dominios permitidos de la red del entorno de la rutina.

#### Elementos detectados y descartados (no son normativa según ZP-027)

- **SMA — formulación de cargos contra la Municipalidad de San Pedro de Atacama y el Comité de APR** por modificar un proyecto sin evaluación ambiental (comunicado del portal SMA, 26-11-2026). Descartado: es un acto de fiscalización contra un titular particular, no una norma general; además queda fuera de la ventana de 3 días. No se pudo confirmar en SNIFA (segunda búsqueda sin resultado). Confianza del dato: Baja.
- **SMA — taller de asistencia al cumplimiento sobre el Gestor de Obligaciones SISAT** para planes de prevención/descontaminación atmosférica, regiones de O'Higgins a Aysén (portal SMA, 27-11-2026). Descartado como norma: es una actividad de capacitación, no crea ni modifica obligaciones. Referencia útil para clientes con obligaciones PPDA en esas regiones.
- **Episodios críticos / alertas ambientales:** no se encontraron declaraciones de alerta, preemergencia o emergencia ambiental para el 27-30/11/2026. La alerta temprana preventiva por calor de Senapred (vigente del 01-11-2026 al 31-03-2027) es de protección civil, no ambiental, y es anterior a la ventana.
- **Elementos anteriores a la ventana y sin registro previo en el repositorio** (la rutina no tiene archivos de semanas anteriores): cargos SMA a Codelco Ministro Hales por control de emisiones (19-11-2026); proyecto de ley que restringe la exportación de residuos peligrosos, modificando la Ley 20.920 (idea de legislar aprobada en la Comisión de Medio Ambiente de la Cámara el 04-11-2026); plataforma pública de relaves de SERNAGEOMIN con catastro 2026 de 839 depósitos (18-11-2026); mejoras de geoinformación en el e-SEIA (desde el 09-11-2026). No se incorporan a la tabla porque quedan fuera de la ventana de 3 días; se mencionan para que el Jefe de Gestión Ambiental decida si alguno debe registrarse retroactivamente (en particular el proyecto de ley de residuos peligrosos, de interés para clientes industriales y mineros).

#### Fuentes semanales (lunes)

- **SEA — Guías de evaluación:** no hay guías nuevas en la ventana. Lo último son mejoras de geoinformación del e-SEIA (09-11-2026), que quedan fuera de la ventana.
- **MMA — banners y "Áreas de trabajo":** no se pudo revisar (sitio no accesible desde el entorno).
- **Consultas ciudadanas MMA:** no se pudo confirmar qué consultas están abiertas hoy (portal no accesible). La búsqueda web no mostró consultas nuevas abiertas en la ventana. **Requiere revisión manual.**
- **Expedientes electrónicos (Normas de Calidad, Normas de Emisión, Planes):** no se pudo revisar (portal no accesible). **Requiere revisión manual.**

---

## Sin novedades hoy en:

Sin publicaciones nuevas detectadas por búsqueda web (cobertura parcial: sin acceso directo a los sitios):
- Diario Oficial — Normas Generales y Particulares (**cobertura incompleta**: ediciones del 27, 28 y 30-11 aún no indexadas; reintentar)
- Superintendencia del Medio Ambiente (SMA), incluidas sanciones y procedimientos sancionatorios
- SNIFA — instrucciones generales y programas de fiscalización
- RETC — noticias y reportes
- Ministerio del Medio Ambiente (MMA) — noticias
- SERNAGEOMIN — cierre de faenas, relaves, estériles
- DGA — derechos de agua, extracción, decretos de escasez hídrica
- Contraloría — dictámenes en materia ambiental, minera e hídrica
- SEA — guías de evaluación (semanal)
- Ronda transversal (SEREMI de Medio Ambiente, Delegaciones Presidenciales, episodios críticos; foco en Valparaíso/Quintero-Puchuncaví y regiones mineras)

No revisadas (portal inaccesible, sin resultados indexados): MMA banners/Áreas de trabajo, Consultas ciudadanas MMA, Expedientes electrónicos MMA.

> Nota: Hallazgos marcados como 'De interés' con duda de aplicabilidad requieren validación del Jefe de Gestión Ambiental antes de comunicarse como aplicables a clientes.

---

## Resumen de la semana

_Actualizado: lunes 30-11-2026_

- Total hallazgos Aplicable: 0
- Total hallazgos De interés: 0
- Pendientes de validación por el Jefe de Gestión Ambiental: 0
- Incidencias abiertas: 1 (sin acceso directo a sitios .gob.cl desde el entorno; Diario Oficial del 27-30/11, Consultas ciudadanas y Expedientes MMA requieren revisión manual)
