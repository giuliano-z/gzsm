# Checklist de deploy

## Antes
- [ ] Tests del cambio en verde; ningún test anterior roto
- [ ] CI en verde en la rama
- [ ] Pruebas contra el mismo motor de base que producción
- [ ] Migraciones revisadas línea por línea
- [ ] Backup de producción hecho **y verificado** (se puede restaurar)
- [ ] Variables de entorno nuevas cargadas en producción
- [ ] CHANGELOG y versión actualizados
- [ ] Plan de vuelta atrás escrito en el CHANGE

## Seguridad
Se usa la lista de `gzsm:seguridad`. En la primera salida de un sistema se revisa entera; en un cambio, solo los bloques que toca.

| Si el cambio toca | Bloques |
|---|---|
| Login, sesiones o contraseñas | IDE, y WEB si es web |
| Una ruta, un permiso o un rol | PER, API |
| Formularios, archivos subidos o webhooks | ENT, y AUT si es una automatización |
| Datos personales | DAT |
| Dependencias, CI o la imagen | DEP |
| Hosting, dominio, base o variables | INF, SEC |
| Cobros | PAG |
| Prompts, herramientas o modelo | IA |

- [ ] Bloques revisados: ninguno con “Falta” sin arreglo o excepción escrita
- [ ] Ningún secreto en el repo, en el historial ni en los logs (SEC-1)
- [ ] Dependencias sin vulnerabilidades conocidas críticas o altas (DEP-3)

## Después
- [ ] Monitoreo activo de logs y errores durante 30 minutos
- [ ] Validación con el usuario agendada
