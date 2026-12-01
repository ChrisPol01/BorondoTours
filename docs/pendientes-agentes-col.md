# Pendientes: agentes administrativos Colombia (`*-col`)

Estado al 2026-11-30. Lo técnico está listo; lo de abajo depende de la agencia o de una decisión humana.

## Dónde está todo
- Central: `C:\Users\solmi\GitHub\BorondoTours\megafabrica-sdlc-wt\jurisdiction-co`, rama `feat/jurisdiction-co`.
- Proyecto: `C:\Users\solmi\GitHub\BorondoTours\BorondoTours-wt\agentes-col`, rama `feat/agentes-col` (sale de `develop`).
- Agentes: `.kiro/agents/sdlc-{contador,revisorfiscal,ceo,financiero,legal}-col.json`.
- Commits solo locales; sin push.

## Verificado
- 5 de 5 `mf smoke --role <rol>-col`: 7/7 comprobaciones.
- Lints de la central en 0 errores.
- Suite completa (`node --test` sobre `tests/**`): mismos fallos que `main` (118), ninguno nuevo.
- `mf doctor` en el proyecto: 0 fallos.

## Depende de la agencia
1. Datos del perfil: régimen tributario, periodicidad del IVA, si está obligada a revisor fiscal, software contable, municipio del ICA, grupo NIIF, si es operadora o mayorista (RNT).
2. Probar cada agente con una tarea real (Kiro Crew `/agent sdlc-contador-col`, Kiro IDE o `kiro-cli chat --agent sdlc-contador-col`).
3. Leer las fuentes marcadas "no verificada" en las skills antes de usar el agente en algo con efecto legal.

## Decisiones humanas
1. Subir `feat/jurisdiction-co` y `feat/agentes-col` y abrir los pull requests. Tras unir la central, re-enlazar con `mf link --update`.
2. Versión del pack `jurisdiction-co` (hoy 1.0.4, igual que la central).
3. Borrador viejo en `C:\Users\solmi\GitHub\BorondoTours\megafabrica-sdlc` rama `feat/contador-colombia`: descartar o guardar.
4. Avisos menores de `smoke`: `executive-report` declara productor `cto` (ceo-col) y legal-col consume `integrations` de otro pack.

## Límite
Los agentes preparan y recomiendan. Firmar, presentar y pagar lo hace una persona: contador público titulado, revisor fiscal titular, abogado o gerente.
