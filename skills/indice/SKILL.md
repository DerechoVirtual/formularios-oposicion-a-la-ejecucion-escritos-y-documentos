---
name: indice
description: "Índice de los 47 formularios de Oposición a la ejecución, tercerías y recursos en la ejecución — Recursos, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Oposición a la ejecución, tercerías y recursos en la ejecución — Recursos, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras: índice de formularios

> Plugin `formularios-oposicion-a-la-ejecucion-escritos-y-documentos` · 47 formularios · normativa revisada el 25-11-2026.

## Qué es

Para defenderse en la ejecución o discutir sus incidentes: oposición del ejecutado por motivos de fondo y procesales y su impugnación, tercerías de dominio y de mejor derecho, suspensión de la ejecución, nulidad de actuaciones y recursos contra las resoluciones de la ejecución.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-oposicion-a-la-ejecucion-escritos-y-documentos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-oposicion-a-la-ejecucion`: Demandas y solicitudes
- `formularios-oposicion-a-la-ejecucion-contestaciones`: Contestaciones y oposiciones

### Recursos (9)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1480 | Apelación del ejecutado contra el auto que desestima la oposición (auto de cuantía máxima) | `apelacion-ejecutado-contra-auto-desestima-oposicion-civ-1480` |
| CIV-1481 | Apelación del ejecutante contra el auto que estima la oposición (auto de cuantía máxima) | `apelacion-ejecutante-contra-auto-estima-oposicion-auto-civ-1481` |
| CIV-1501 | Recurso de reposición contra el auto que deniega despachar ejecución de un laudo arbitral | `recurso-reposicion-contra-auto-deniega-despachar-civ-1501` |
| CIV-1520 | Recurso directo de revisión contra la resolución del LAJ contraria al título ejecutivo | `recurso-directo-revision-contra-resolucion-laj-civ-1520` |
| CIV-1521 | Recurso directo de revisión contra el decreto del LAJ que declara terminada la ejecución | `recurso-directo-revision-contra-decreto-laj-declara-civ-1521` |
| CIV-1526 | Recurso directo de revisión contra el decreto del LAJ que deniega la mejora de embargo | `recurso-directo-revision-contra-decreto-laj-deniega-civ-1526` |
| CIV-1555 | Recurso de reposición genérico contra resolución dictada en la ejecución | `recurso-reposicion-generico-contra-resolucion-dictada-civ-1555` |
| CIV-1564 | Recurso de apelación contra el auto que estima la oposición a la ejecución | `recurso-apelacion-contra-auto-estima-oposicion-civ-1564` |
| CIV-1572 | Recurso de reposición contra resolución de ejecución que contradice el título ejecutivo | `recurso-reposicion-contra-resolucion-ejecucion-civ-1572` |
### Estatutos, actas, certificaciones y escrituras (1)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1598 | Certificado sustitutivo de título ejecutivo europeo emitido tras un recurso (art. 6.3) | `certificado-sustitutivo-titulo-ejecutivo-europeo-civ-1598` |
### Comunicaciones, requerimientos y cartas (5)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1499 | Solicitud de suspensión de la ejecución de un laudo por haberse ejercitado la acción de anulación | `solicitud-suspension-ejecucion-laudo-haberse-civ-1499` |
| CIV-1535 | Solicitud del ejecutante de ampliar el embargo tras admitirse una tercería de dominio | `solicitud-ejecutante-ampliar-embargo-tras-admitirse-civ-1535` |
| CIV-1567 | Solicitud del demandado rebelde de suspensión de la ejecución | `solicitud-demandado-rebelde-suspension-ejecucion-civ-1567` |
| CIV-1592 | Solicitud de suspensión de la ejecución por admisión de demanda de revisión de sentencia firme | `solicitud-suspension-ejecucion-admision-demanda-civ-1592` |
| CIV-1594 | Solicitud de levantar la suspensión de la ejecución por desestimación de la demanda de revisión | `solicitud-levantar-suspension-ejecucion-desestimacion-civ-1594` |
### Escritos de trámite y otros (32)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1405 | Escrito del ejecutante impugnando la oposición a la ejecución de un acuerdo de mediación | `escrito-ejecutante-impugnando-oposicion-ejecucion-civ-1405` |
| CIV-1429 | Escrito del ejecutante en la ejecución ordinaria impugnando la oposición por abusividad | `escrito-ejecutante-ejecucion-ordinaria-impugnando-civ-1429` |
| CIV-1489 | Escrito del ejecutante que impugna la oposición a la ejecución | `escrito-ejecutante-impugna-oposicion-ejecucion-civ-1489` |
| CIV-1505 | Escrito del ejecutante que impugna la oposición de fondo a la ejecución por impago de pensiones | `escrito-ejecutante-impugna-oposicion-fondo-ejecucion-civ-1505` |
| CIV-1536 | Escrito de contestación a una demanda de tercería de mejor derecho | `escrito-contestacion-demanda-terceria-mejor-derecho-civ-1536` |
| CIV-1546 | Impugnación de la tasación de costas por indebidas (procurador) y por excesivas (abogado) | `impugnacion-tasacion-costas-indebidas-procurador-civ-1546` |
| CIV-1561 | Impugnación del ejecutante a la oposición por motivos de fondo en ejecución de título judicial | `impugnacion-ejecutante-oposicion-motivos-fondo-civ-1561` |
| CIV-1581 | Impugnación por el demandado del cálculo de intereses del acreedor demandante | `impugnacion-demandado-calculo-intereses-acreedor-civ-1581` |
| CIV-1583 | Impugnación del ejecutante a la liquidación de intereses del ejecutado opuesto a la ejecución | `impugnacion-ejecutante-liquidacion-intereses-ejecutado-civ-1583` |
| CIV-1617 | Escrito de impugnación de la tasación de costas por honorarios indebidos | `escrito-impugnacion-tasacion-costas-honorarios-civ-1617` |
| CIV-1620 | Escrito del ejecutante mercantil que impugna la oposición al embargo en ejecución provisional | `escrito-ejecutante-mercantil-impugna-oposicion-embargo-civ-1620` |
| CIV-1650 | Escrito impugnando la oposición a la ejecución por motivos de fondo | `escrito-impugnando-oposicion-ejecucion-motivos-fondo-civ-1650` |
| CIV-1653 | Escrito del ejecutante que contesta a la oposición basada en defecto procesal | `escrito-ejecutante-contesta-oposicion-basada-defecto-civ-1653` |
| CIV-1657 | Escrito del ejecutante contestando a la oposición a la ejecución provisional por infracción procesal | `escrito-ejecutante-contestando-oposicion-ejecucion-civ-1657` |
| CIV-1673 | Escrito del ejecutante que contesta a las alegaciones del ejecutado y pide aprobar las cuentas | `escrito-ejecutante-contesta-alegaciones-ejecutado-pide-civ-1673` |
| CIV-1700 | Escrito del ejecutado que se opone al allanamiento del ejecutante a la tercería | `escrito-ejecutado-opone-allanamiento-ejecutante-civ-1700` |
| CIV-1702 | Escrito del ejecutante contestando a la oposición a ejecución provisional por difícil restauración | `escrito-ejecutante-contestando-oposicion-ejecucion-civ-1702` |
| CIV-1704 | Escrito del ejecutante contestando a la oposición a una actuación concreta en ejecución provisional | `escrito-ejecutante-contestando-oposicion-actuacion-civ-1704` |
| CIV-2835 | Impugnación del ejecutante a la oposición del copropietario que niega su responsabilidad subsidiaria | `impugnacion-ejecutante-oposicion-copropietario-niega-civ-2835` |
| CIV-2848 | Allanamiento del ejecutante a la tercería de mejor derecho basada en título ejecutivo | `allanamiento-ejecutante-terceria-mejor-derecho-basada-civ-2848` |
| CIV-2849 | Desistimiento del ejecutante ante la tercería de mejor derecho basada en título ejecutivo | `desistimiento-ejecutante-ante-terceria-mejor-derecho-civ-2849` |
| CIV-2850 | Escrito del ejecutado conforme con el allanamiento del ejecutante a la tercería de mejor derecho | `escrito-ejecutado-conforme-allanamiento-ejecutante-civ-2850` |
| CIV-2851 | Allanamiento del ejecutante a la tercería de mejor derecho no basada en título ejecutivo | `allanamiento-ejecutante-terceria-mejor-derecho-no-civ-2851` |
| CIV-2853 | Desistimiento del ejecutante ante la tercería de mejor derecho no basada en título ejecutivo | `desistimiento-ejecutante-ante-terceria-mejor-derecho-civ-2853` |
| CIV-2861 | Conformidad del abogado de quien pidió la tasación con la impugnación por honorarios excesivos | `conformidad-abogado-quien-pidio-tasacion-impugnacion-civ-2861` |
| CIV-2862 | Impugnación de la tasación de costas por incluir partidas, derechos o gastos indebidos | `impugnacion-tasacion-costas-incluir-partidas-derechos-civ-2862` |
| CIV-2864 | Impugnación de la tasación de costas por omitir gastos y derechos debidos | `impugnacion-tasacion-costas-omitir-gastos-derechos-civ-2864` |
| CIV-2865 | Impugnación de la tasación de costas por honorarios del abogado indebidos y excesivos | `impugnacion-tasacion-costas-honorarios-abogado-civ-2865` |
| CIV-2866 | Impugnación de la tasación de costas por honorarios excesivos en tutela de derecho real inscrito | `impugnacion-tasacion-costas-honorarios-excesivos-civ-2866` |
| CIV-2880 | Escrito del ejecutante que contesta a la oposición de la ejecutada en el juicio ejecutivo | `escrito-ejecutante-contesta-oposicion-ejecutada-juicio-civ-2880` |
| CIV-2883 | Escrito del ejecutante que impugna por motivos de fondo la oposición a la ejecución | `escrito-ejecutante-impugna-motivos-fondo-oposicion-civ-2883` |
| CIV-2884 | Escrito del ejecutante que impugna por defectos procesales la oposición a la ejecución | `escrito-ejecutante-impugna-defectos-procesales-civ-2884` |
