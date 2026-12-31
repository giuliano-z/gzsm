## GZSM
- Metodología: GZSM. Antes de arrancar algo nuevo, elegir el módulo con la skill `gzsm`.
- Toda spec, también la que publica `/to-spec`, lleva requisitos en EARS y la sección "Comportamiento no deseado": SI [situación no deseada], ENTONCES el sistema [respuesta].
- `/implement` commitea en la rama de trabajo, nunca en la principal.
- Los ADRs van en `docs/adr/0001-slug.md` (o donde el repo ya los tenga) y llevan señal de cambio.
- Toda sesión cierra actualizando `docs/estado.md` (skill `sesion-proyecto`).
- Enlaces entre documentos del repo: Markdown relativo (`[estado](docs/estado.md)`), nunca `[[ ]]`, que en GitHub se ve roto. Rutas fuera del repo y comandos, entre backticks.
- El agente commitea en una rama propia y abre PR; nunca mergea ni pushea a la rama principal. Nunca `git add .`. (Si en este repo los commits los hace una persona, reemplazar esta línea y la de `/implement`.)
