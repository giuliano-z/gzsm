# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Versionado [SemVer](https://semver.org/lang/es/).

## [1.4.0] - 2026-12-31
### Agregado
- `cambiar`: la tanda (`references/tanda.md`), para hacer de corrido un cambio pequeño con el arreglo ya definido. Un acuerdo de seis líneas, un solo OK, revisor aparte y un PR. Se probó en dos cambios pequeños de un mismo repo.

### Cambiado
- Regla de git: el agente commitea en una rama propia y abre PR también en repos personales. El merge y la rama principal siguen siendo de una persona, y un repo puede ser más estricto en su `CLAUDE.md`. Antes, en repos personales el agente no escribía en git. Cambia en la metodología, `cambiar`, `sesion-proyecto` y el bloque de `CLAUDE.md` de `construir`.

## [1.3.0] - 2026-12-31
### Agregado
- Skill `seguridad`: lista de base y seguridad de 204 ítems con ID, en bloques generales y por tipo de proyecto (web, API, móvil, escritorio, automatización, IA, cobros, repo público). Define tres niveles de riesgo, dice quién comprueba cada ítem, revisa en solo lectura y entrega los hallazgos por urgencia. Acepta excepciones con motivo y fecha.
- Notas de solución (metodología, §9): un problema resuelto que puede volver a aparecer en otro proyecto lleva una nota propia, con el nombre del problema, enlazada desde la nota central de cada proyecto que lo tuvo.

### Cambiado
- `cambiar`: los 16 ítems de seguridad del checklist de deploy pasan a la skill `seguridad`; el checklist indica qué bloques revisar según lo que toca el cambio. Para contraseñas en sistemas nuevos se pide Argon2id o scrypt; bcrypt queda para los heredados.
- `construir` pide la lista completa antes de la primera salida y `con-ia` suma el bloque de IA.
- `sesion-proyecto`: al abrir busca en las notas de solución si el problema de hoy ya se resolvió en otro proyecto; al cerrar pregunta si se resolvió algo reutilizable y propone la nota.
- README, `operar`, `explorar`, `cambiar` y `colaborar`: ejemplos y textos reemplazados por versiones genéricas.
- La regla para cambiar la metodología incluye la validación explícita de quien la mantiene.

### Corregido
- Versión en los README, variante de adaptación en la plantilla de CHANGE y enlaces de comparación de este archivo.

## [1.2.0] - 2026-12-13
### Cambiado
- `cambiar`: la sección de seguridad del checklist de deploy pasa de 4 a 16 ítems, agrupados en acceso, entradas y navegador, infraestructura, y repo y dependencias. Suma autenticación, hash de contraseñas, cookies, XSS, CSRF, CORS, cabeceras, archivos subidos, HTTPS, límite de peticiones, claves fuera del navegador y pagos confirmados en servidor. Cada ítem se marca "no aplica" en vez de borrarse; secretos y dependencias se recomiendan como chequeo en CI.

## [1.1.0] - 2026-11-15
### Agregado
- Convención de enlaces entre documentos (metodología, §9): Markdown relativo dentro de los repos, el formato de la base de notas fuera de ellos y backticks para rutas y comandos.
- Base de notas personal opcional: nota central por proyecto, un solo `estado.md` e índice de sesiones.
- Plantilla de ADR en `construir` y `cambiar`, con señal de cambio.

### Cambiado
- `sesion-proyecto`: al abrir lee primero la nota central; al cerrar suma las notas nuevas al índice de sesiones y verifica que enlacen a la nota central.
- Plantillas de `estado.md`, spec, CHANGE y postmortem con enlaces Markdown relativos.
- `construir`: el alta crea la nota central y su fila en el índice general.
- `implementar`: lo del cliente vive en `docs/clientes/` del repo y se enlaza desde la nota central del producto, sin nota central propia.
- `colaborar`: nada que el otro necesite queda solo en notas personales.
- Bloque de `CLAUDE.md` con la regla de enlaces.

## [1.0.0] - 2026-11-04
### Agregado
- Variante de adaptación (mantenimiento adaptativo) en `cambiar`.
- Una skill por módulo: `validar`, `explorar`, `construir`, `implementar`, `cambiar` y `operar`, cada una con su recorrido por estaciones, plantillas y criterio de cierre.
- Skills de capa: `colaborar` y `con-ia`.
- `orbit`: nueve ejes para evaluar una idea, usada en Validar.
- Plantillas: spec con EARS, CHANGE, deuda técnica, runbook, calendario de mantenimiento, postmortem, constitución, bloque de `CLAUDE.md`, hipótesis, idea, prototipo, alta de cliente, evals y registro de agentes.
- Reglas de ritmo para trabajar con un agente sobre un sistema en producción y protocolo de escritura en producción.
- Scripts de pre-commit: `check-estado.sh` (exige `estado.md` al cambiar código) y `check-sensibles.sh` (lista de bloqueo externa).
- Validación de skills en CI (`scripts/validar-skills.py`).
- `docs/fundamentos.md` con las fuentes y los créditos.
- README en inglés y en español, ícono, guía de contribución y plantilla de issue para fricciones.

### Cambiado
- `gzsm` deriva a la skill del módulo elegido.
- Redacción en español neutro.

## [0.2.0] - 2026-11-04
### Agregado
- Primera versión pública: skills `gzsm` y `sesion-proyecto`, marketplace y metodología de referencia.

[1.4.0]: https://github.com/giuliano-z/gzsm/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/giuliano-z/gzsm/compare/77aad61...v1.3.0
[1.2.0]: https://github.com/giuliano-z/gzsm/compare/5bd3fe6...77aad61
[1.1.0]: https://github.com/giuliano-z/gzsm/compare/v1.0.0...5bd3fe6
[1.0.0]: https://github.com/giuliano-z/gzsm/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/giuliano-z/gzsm/releases/tag/v0.2.0
