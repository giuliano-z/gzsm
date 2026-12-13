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

## Seguridad (basado en OWASP)
Revisar lo que el cambio toca. Un ítem que no aplica se marca "no aplica", no se borra. En la primera salida de un sistema nuevo se revisa entero.

**Acceso**
- [ ] Autenticación del lado del servidor en toda ruta o endpoint nuevo que no sea público
- [ ] Los permisos nuevos se verificaron con un usuario sin permisos
- [ ] Contraseñas guardadas con hash lento (bcrypt, scrypt o Argon2), nunca en texto ni con un hash rápido
- [ ] Cookies de sesión con `HttpOnly`, `Secure` y `SameSite`

**Entradas y navegador**
- [ ] Toda entrada nueva está validada del lado del servidor; lo del navegador es solo comodidad
- [ ] Salida escapada para evitar XSS; nada de HTML armado con datos del usuario sin sanitizar
- [ ] Protección CSRF en formularios y acciones que cambian datos (si hay sesión por cookie)
- [ ] CORS limitado a los orígenes propios; nunca `*` con credenciales
- [ ] Cabeceras de seguridad: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`
- [ ] Archivos subidos: tipo y tamaño validados en servidor, nombre regenerado y guardados fuera de la carpeta pública

**Infraestructura**
- [ ] Solo HTTPS; HTTP redirige
- [ ] Límite de peticiones en login, registro, recuperación de contraseña y endpoints caros
- [ ] Ninguna clave privada en el navegador: solo las públicas por diseño
- [ ] Pagos confirmados del lado del servidor (webhook firmado del proveedor), nunca por lo que diga el navegador

**Repo y dependencias** (mejor como chequeo automático en CI que como renglón)
- [ ] Ningún secreto en el repo, en el historial ni en los logs
- [ ] Dependencias nuevas sin vulnerabilidades conocidas

## Después
- [ ] Monitoreo activo de logs y errores durante 30 minutos
- [ ] Validación con el usuario agendada
