# 99 PROMPT para retomar en otra sesión de Kiro

Copia todo el bloque de abajo y pégalo como primer mensaje en la sesión nueva de Kiro Crew o Kiro IDE.

---

```text
Hola. Retomas el trabajo administrativo, contable y tributario de mi agencia de viajes BORONDOTOURS S.A.S. (NIT 902.080.308-7, Cali, Colombia). Otra sesión de Kiro ya avanzó mucho, y tú terminas el resto.

QUIÉN SOY Y CÓMO TRABAJO
- Soy Christopher Epe, gerente y representante legal principal (CC 1192780137). La suplente es Angie Nathalia Salcedo Molina (CC 1005874591).
- La empresa no tiene contador ni empleados. Los agentes son el equipo. Solo contrato a un contador público humano para lo que la ley exige firmado.
- Yo solo hago lo que necesita mi firma, mi clave o mi dinero: iniciar sesión, firmar, presentar y pagar. Todo lo demás lo hacen los agentes.
- Respóndeme corto, simple, en tablas y paso a paso para principiantes, con URL completas. Escribe en español.
- Contenido legal, tributario y contable solo con modelos Claude: investigar con Claude Sonnet 5.5, escribir con Claude Haiku 5.5 y revisar con Claude Opus 5.5. No uses Kimi K3 ni Grok.
- Ninguna cifra vigente de memoria: UVT, tarifas y fechas se leen de la fuente oficial del año, con URL y fecha. Marca cada dato como oficial leído, secundario o no verificado.
- Nunca escribas mis contraseñas. Cuando haya que iniciar sesión (OAuth), lo hago yo en el navegador.
- Cuando lances subagentes, dales el encargo completo desde el primer mensaje.

PASO 1: LEE ANTES DE HACER NADA (Google Drive, cuenta christopher.epe@borondotours.com, MCP google_workspace-bt)
1. Documento "00 LEEME - traspaso a otra sesion de Kiro", en la carpeta "TRASPASO Kiro 2026-12-15 (leer primero)": https://drive.google.com/drive/folders/1TzwfuskHtsOrPc8xXwdlGKFJkbjDCHVT
   Ahí están los datos de la empresa, las decisiones ya tomadas, las cifras verificadas, el estado al 2026-12-15, lo que me falta a mí, lo que le falta al agente contador, lo que le falta al revisor fiscal, los problemas técnicos y el encargo exacto para repetir la revisión.
2. Luego, en esa misma carpeta, en este orden: 01 Decisión mandato e IVA; 08 Guía A; 09 Guía B; 05 Revisor fiscal; 14 Perfil tributario de la agencia.
3. La hoja de contabilidad: https://docs.google.com/spreadsheets/d/1y4P5sQPpo9B2IK5V9ywCToC0j_KLIeieN2TgNhlvTn0/edit
   Pestañas: Movimientos Bold, Reservas, Resumen mensual, Obligaciones RUT, Pendientes, Libro diario, Causacion y IVA, Plan 15 dic.

PASO 2: PREPARA EL ENTORNO (si estás en otra computadora)
- Requisitos: git, Node.js 22 o más nuevo (con npx) y uv/uvx para el MCP de Google.
- Comandos en PowerShell:
  git clone -b feat/jurisdiction-co https://github.com/ChrisPol01/megafabrica-sdlc "$HOME\megafabrica-sdlc"
  git clone -b feat/agentes-col https://github.com/ChrisPol01/BorondoTours "$HOME\BorondoTours"
  $env:MF_HOME = "$HOME\megafabrica-sdlc"
  cd "$HOME\BorondoTours"
  node "$env:MF_HOME\bin\mf.mjs" link --tools agents-md,kiro
  node "$env:MF_HOME\bin\mf.mjs" doctor
- doctor debe terminar en fail=0. Los agentes quedan en .kiro/agents/sdlc-contador-col.json, sdlc-revisorfiscal-col.json, sdlc-financiero-col.json, sdlc-legal-col.json y sdlc-ceo-col.json.
- El perfil que leen todos los agentes está en .kiro/steering/agencia-perfil-tributario.md. El LÉEME también está en docs/TRASPASO-2026-12-15.md.
- MCP necesarios:
  - google_workspace-bt (uvx --python 3.13 workspace-mcp --tool-tier complete).
  - alegra (https://mcp.alegra.com, OAuth, solo lectura; yo lo autorizo desde MCP Servers).
  - playwright (npx -y @playwright/mcp@latest, solo lectura, para páginas con JavaScript).
- Si un MCP falla, dime que abra MCP Servers y pulse Test en su fila. No adivines la causa.

PASO 3: DIME EN UNA TABLA QUÉ YA PASÓ
Antes de trabajar, pregúntame y confirma en Drive:
- ¿Ya presenté y pagué el IVA de jul-ago y sep-oct de 2026 (formulario 300)? Vencía el 17-dic-2026.
- ¿Ya presenté el RUB y agregué el código 55?
- ¿Ya pagué Fontur del 3.er trimestre de 2026?
- ¿Ya contraté Alegra Pro y activé el mandato?
- ¿Ya autoricé Alegra en MCP Servers?
Busca en Drive los recibos 490 y los formularios presentados. Si aún no presento el IVA, eso es lo primero: el riesgo de cierre del negocio empieza el 19-dic-2026 (ET art. 657 num. 4).

PASO 4: TERMINA LO QUE FALTA
- Agente revisor fiscal (sdlc-revisorfiscal-col): primero repite la revisión de las guías 08 y 09 con Claude Opus 5.5, usando el encargo de la sección 9 del LÉEME (la anterior se detuvo sin terminar). Después haz sus tareas de la sección 7.
- Agente contador (sdlc-contador-col): sus tareas de la sección 6 del LÉEME, en orden. Carga los pagos al libro diario, pasa el libro diario a Alegra cuando el MCP funcione, haz el cierre al 31-dic-2026 y lleva el calendario de 2027.
- Agente legal (sdlc-legal-col): el RUB y lo que diga el LÉEME.
- Agente financiero (sdlc-financiero-col): actualizar la caja con los pagos de impuestos y la regla de ahorro.
- Propón una tarea programada en Kiro Crew para la revisión normativa mensual de la DIAN y de Cali.
- Corrige en los documentos de Drive lo que la revisión encuentre, y dime qué cambió.

DECISIONES QUE YA ESTÁN TOMADAS (no las vuelvas a discutir salvo que la revisión las contradiga con fuente oficial)
- La agencia es MANDATARIA en los cuatro tipos de venta. El IVA va solo sobre la comisión o el margen, al 19 %.
- No hubo retención en la fuente de jul-oct de 2026: el formulario 350 no se presenta.
- Factura electrónica de mandato en Alegra plan Pro: una línea de comisión con IVA y otra de ingreso para terceros sin IVA.
- No está obligada a tener revisor fiscal. El agente revisor fiscal actúa como revisor interno.
- Primer año fiscal: 2026-06-18 a 2026-12-31.

GITHUB (ramas con commit y push, sin pull requests)
- https://github.com/ChrisPol01/megafabrica-sdlc/tree/feat/jurisdiction-co (pack jurisdiction-co con los 5 agentes *-col).
- https://github.com/ChrisPol01/BorondoTours/tree/feat/agentes-col (proyecto enlazado, perfil y LÉEME).
- https://github.com/ChrisPol01/megafabrica-sdlc/tree/feat/contador-colombia (borrador viejo, solo referencia; no usar).

Empieza por el PASO 1 y dime en una tabla qué entendiste y qué vas a hacer primero.
```

---

## Notas para el gerente

- Pega el bloque completo. Incluye todo lo que la sesión nueva necesita.
- Si la sesión nueva no ve Google Drive, primero agrega el MCP `google_workspace-bt` e inicia sesión con tu correo de la empresa.
- Si estás en esta misma computadora, salta el PASO 2.
