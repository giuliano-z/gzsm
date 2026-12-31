# Base y seguridad de todo proyecto

Cómo leer la columna **Quién**: *Lectura*, se responde leyendo código, documentos y configuración. *Prueba*, hay que ejecutar algo en un entorno propio. *Persona*, lo confirma el dueño (un panel, un contrato, una decisión).

Los ID no se reutilizan. INF-5 se unió a BAS-6 y REG-2 a BAS-28.

## BAS · Base del proyecto

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| BAS-1 | Para quién es, qué problema resuelve y cómo se sabe que funcionó | Siempre | Tres líneas en el README o la spec | Lectura |
| BAS-2 | Alcance y “fuera de alcance” | Siempre | Al menos un ítem afuera | Lectura |
| BAS-3 | Spec con comportamiento no deseado | Siempre | Cada “SI falla…, ENTONCES…” tiene su test | Lectura |
| BAS-4 | Dueño del proyecto y quién decide | Siempre | Un nombre en `estado.md` | Persona |
| BAS-5 | Tipo de proyecto y nivel de riesgo | Siempre | Escritos en `CLAUDE.md`, con el motivo | Lectura |
| BAS-6 | Costo mensual estimado, tope y alerta de gasto en cada servicio | Si usa servicios pagos | Número escrito y alerta de prueba recibida | Persona |
| BAS-7 | Alcance firmado y cuentas a nombre del cliente | Si es para un cliente | Documento firmado antes de construir | Persona |
| BAS-8 | README que permite levantarlo desde cero | Siempre | Alguien, o un agente sin contexto, lo sigue y arranca | Prueba |
| BAS-9 | `CLAUDE.md`, glosario, `estado.md` y ADR de las decisiones de peso | Siempre | Existen y están al día | Lectura |
| BAS-10 | `.gitignore` y `.env.example` sin valores reales | Siempre | Revisión del primer commit | Lectura |
| BAS-11 | Rama principal protegida: entra por PR y con CI en verde | Siempre | Un push directo es rechazado. Si el plan del repositorio no permite protegerla: CI en cada PR, revisión antes del merge y la limitación anotada como excepción | Lectura |
| BAS-12 | CHANGELOG y versión | Desde la primera salida | La versión en producción se puede identificar | Lectura |
| BAS-13 | Licencia y permisos de uso de código, imágenes, tipografías y datos ajenos | Siempre | Lista de lo ajeno con su licencia | Persona |
| BAS-14 | Tests de los flujos críticos y de los errores previstos | Siempre | Fallan si se rompe la regla que cubren | Lectura |
| BAS-15 | CI con tests, lint, tipos y build | Siempre | Corre en cada PR | Lectura |
| BAS-16 | Tests contra el mismo motor de base que producción | Si hay base de datos | Configuración del CI | Lectura |
| BAS-17 | Revisión por alguien que no escribió el código | Siempre | `/code-review` con contexto limpio, más la lectura de una persona | Lectura |
| BAS-18 | Pantallas para vacío, carga, error y sin conexión | Si hay interfaz | Se provoca cada estado a mano | Prueba |
| BAS-19 | Accesibilidad: teclado, contraste, etiquetas y zoom | Si hay interfaz | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) nivel AA: chequeo automático más recorrido con teclado | Prueba |
| BAS-20 | Tiempo de respuesta aceptable con datos en volumen real | Siempre | Se mide con la cantidad esperada, no con diez filas | Prueba |
| BAS-21 | Migraciones revisadas y con vuelta atrás | Si hay base de datos | Se aplican y revierten sobre una copia | Prueba |
| BAS-22 | Escrituras que van juntas, en una transacción | Si hay base de datos | Test que corta a la mitad y no deja restos | Lectura |
| BAS-23 | Dinero en decimales exactos y con moneda; fechas con zona horaria | Si hay dinero o fechas | Tests de redondeo y de cambio de día | Lectura |
| BAS-24 | Exportación de los datos en un formato abierto | Si guarda datos de otros | Se exporta y se vuelve a leer | Prueba |
| BAS-25 | Despliegue repetible y vuelta atrás probada | Desde la primera salida | Se volvió a la versión anterior al menos una vez | Prueba |
| BAS-26 | Runbook y calendario de mantenimiento | Desde la primera salida | Plantillas de Operar completas | Lectura |
| BAS-27 | Validación con un usuario real | Desde la primera salida | Requisito por requisito, registrada | Persona |
| BAS-28 | Monitoreo de errores, caídas y actividad anormal que avisa a una persona | Desde la primera salida | Se provoca un error y llega el aviso | Persona |
| BAS-29 | Backup automático y restauración probada | Si guarda datos | Fecha de la última restauración en el runbook | Persona |
| BAS-30 | Vencimientos anotados: dominio, certificados, tokens, tarjetas | Desde la primera salida | Están en un calendario con aviso | Persona |
| BAS-31 | Canal de soporte y tiempo de respuesta acordado | Si lo usa otra persona | El usuario sabe a quién escribirle | Persona |
| BAS-32 | Términos de uso y política de privacidad | Si lo usa gente de afuera | Publicados y coherentes con lo que hace el sistema | Persona |
| BAS-33 | Plan de baja: exportar, avisar, apagar, archivar | Al cerrar | Variante “baja” de Operar | Lectura |

# Seguridad general

Con poco tiempo, empezar por PER, INF y DEP: permisos rotos, mala configuración y dependencias comprometidas encabezan el [OWASP Top 10 2025](https://owasp.org/Top10/2025/).

## DIS · Diseño

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| DIS-1 | Qué se protege, de quién y qué pasa si se filtra, se pierde o se cae | Siempre | Media página, antes de elegir el stack | Lectura |
| DIS-2 | Tabla de quién puede ver y hacer qué | Si hay usuarios | Una columna por rol, aprobada por el dueño | Persona |
| DIS-3 | Abusos de la lógica: saltear pasos, repetir, cantidades negativas, dos a la vez | Si hay reglas de negocio | Un test por abuso previsto | Prueba |
| DIS-4 | Si algo falla o no está definido, se niega | Siempre | Test con la autorización caída o sin rol | Prueba |
| DIS-5 | Inventario de servicios, puntos de entrada y terceros que reciben datos | Siempre | Lista en el runbook, contrastada con lo desplegado | Lectura |
| DIS-6 | Revisión de seguridad externa antes de salir | Riesgo alto | Informe y arreglos cerrados | Persona |

## SEC · Secretos y cuentas

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| SEC-1 | Ningún secreto en repo, historial, logs, capturas ni conversaciones con IA | Siempre | Escáner sobre todo el historial, en CI y antes del commit | Lectura |
| SEC-2 | Secretos en un gestor y distintos en cada entorno | Siempre | Cambiar el de prueba no afecta producción | Persona |
| SEC-3 | Credenciales de producción fuera del entorno local y del agente | Siempre | Un comando local no puede llegar a producción | Persona |
| SEC-4 | Cada clave con el permiso mínimo y, si se puede, vencimiento | Siempre | Se revisa el alcance al crearla | Persona |
| SEC-5 | Pasos para una filtración: primero rotar, después limpiar | Siempre | Escrito en el runbook, con los enlaces | Lectura |
| SEC-6 | Doble factor en GitHub, hosting, dominio, DNS, correo, base y pagos | Siempre | Recorrido cuenta por cuenta; códigos de recuperación guardados | Persona |
| SEC-7 | Cuentas personales, nunca compartidas, y baja de quien se va | Si trabaja alguien más | Revisión trimestral de accesos | Persona |

## IDE · Identidad y sesión

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| IDE-1 | Login del framework o de un proveedor probado, no uno propio | Si hay login | Nombre y versión en un ADR | Lectura |
| IDE-2 | Contraseñas de 15 caracteres o más si son el único factor, 8 si hay otro; se aceptan 64 o más | Si hay contraseñas | Tests de los límites | Prueba |
| IDE-3 | Sin exigir símbolos ni cambio periódico; se rechazan las comunes o filtradas y se permite pegar | Si hay contraseñas | Test con una contraseña común | Prueba |
| IDE-4 | Hash Argon2id; scrypt si no está disponible; bcrypt solo en sistemas heredados | Si hay contraseñas | Se mira el prefijo guardado en la base | Lectura |
| IDE-5 | Límite de intentos y mismo mensaje exista o no la cuenta | Si hay login | Test de muchos intentos y comparación de respuestas | Prueba |
| IDE-6 | Recuperación con enlace de un solo uso y vida corta | Si hay contraseñas | Usarlo dos veces falla | Prueba |
| IDE-7 | Sesión nueva al entrar, con vencimiento, y salida que la anula en el servidor | Si hay login | La cookie vieja deja de servir | Prueba |
| IDE-8 | Cambio de contraseña o baja de la cuenta cierra las demás sesiones | Si hay login | Dos navegadores a la vez | Prueba |
| IDE-9 | Doble factor para administradores | Si hay administradores | Sin segundo factor no entra | Persona |
| IDE-10 | Doble factor disponible para todos | Riesgo alto | Se activa y se recupera | Prueba |
| IDE-11 | Pedir la identidad otra vez antes de cambiar correo, cobrar o borrar | Si hay acciones sensibles | Test con sesión vieja | Prueba |
| IDE-12 | Sin cuentas de fábrica ni claves iniciales permanentes | Siempre | Búsqueda de `admin`, `root` y usuarios de prueba | Lectura |
| IDE-13 | JWT: firma, algoritmo permitido, vencimiento y destinatario verificados | Si usa JWT | Tests con token vencido, alterado y sin firma | Prueba |
| IDE-14 | OAuth: dirección de retorno exacta, PKCE y `state` | Si entra con terceros | Test con otra dirección de retorno | Prueba |

## PER · Permisos

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| PER-1 | Permiso verificado en el servidor en cada ruta; lo no declarado se niega | Siempre | Test que recorre todas las rutas sin sesión | Prueba |
| PER-2 | Nadie accede a lo de otro cambiando un ID | Si hay usuarios | Test con dos usuarios por cada recurso | Prueba |
| PER-3 | La respuesta trae solo los campos necesarios y no se aceptan campos de más | Siempre | Enviar `rol: admin` no cambia nada | Prueba |
| PER-4 | Funciones de administración separadas y probadas con un usuario común | Si hay administradores | Test por función | Prueba |
| PER-5 | Datos de cada cliente aislados: base, caché, archivos, búsquedas y exportaciones | Si hay varios clientes | Test cruzado por tabla; mejor si la base lo impone | Prueba |
| PER-6 | Entrar “como” un usuario deja registro y tiene límite | Si existe esa función | Se ve quién, cuándo y por qué | Persona |

## ENT · Entradas y salidas

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| ENT-1 | Validación en el servidor: tipo, largo, rango y valores permitidos | Siempre | Tests con datos inválidos | Prueba |
| ENT-2 | Consultas parametrizadas, nunca texto concatenado | Si hay base de datos | Regla de análisis estático | Lectura |
| ENT-3 | Nada de lo que escribe un usuario se ejecuta como código o comando | Siempre | Búsqueda de `eval`, `exec` y shell | Lectura |
| ENT-4 | Salida escapada; HTML ajeno sanitizado con una librería conocida | Si muestra datos | Test con una etiqueta `script` | Prueba |
| ENT-5 | Si el sistema abre una dirección que da el usuario, lista permitida y red interna bloqueada | Si aplica | Test con `localhost` y la dirección de metadatos | Prueba |
| ENT-6 | Archivos: tamaño, tipo real, nombre regenerado, fuera de la carpeta pública y descarga con permiso | Si recibe archivos | Subir un ejecutable renombrado | Prueba |
| ENT-7 | XML sin entidades externas y sin deserializar objetos ajenos | Si aplica | Configuración del lector revisada | Lectura |
| ENT-8 | Exportación a planilla que neutraliza fórmulas | Si exporta CSV o Excel | Un nombre que empieza con `=` sale como texto | Prueba |
| ENT-9 | Webhooks con firma verificada, sin repetición y sin procesar dos veces | Si recibe webhooks | Test con firma mala y con mensaje repetido | Prueba |

## DAT · Datos personales y cifrado

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| DAT-1 | Lista de datos personales: para qué, dónde, quién los ve y hasta cuándo | Si hay datos personales | Una tabla; lo que no tiene uso no se pide | Lectura |
| DAT-2 | Aviso previo de finalidad, responsable y derechos, y base para tratar los datos | Si hay datos personales | Texto visible antes de cargar los datos. En Argentina, art. 6 de la Ley 25.326 | Lectura |
| DAT-3 | Pedidos de acceso, corrección y supresión respondidos en el plazo legal | Si hay datos personales | Procedimiento en el runbook, probado una vez. En Argentina, 10 días corridos para acceso y 5 hábiles para el resto (arts. 14 y 16) | Persona |
| DAT-4 | Inscripción de la base y envío de datos a otros países, revisados según la ley local | Si hay datos personales | Decisión escrita, con el país de cada proveedor. En Argentina, arts. 12 y 21 | Persona |
| DAT-5 | Datos de salud, ideología, religión, sindicato u origen: no se guardan sin base legal clara | Si aparecen | Consulta legal antes de construir. En Argentina, arts. 7 y 8 | Persona |
| DAT-6 | TLS 1.2 o superior en toda conexión, también con la base | Siempre | Prueba externa y conexión sin TLS rechazada | Prueba |
| DAT-7 | Cifrado del disco y de los backups | Si guarda datos | Configuración del proveedor | Persona |
| DAT-8 | Cifrado por campo de lo más sensible, con la clave aparte | Riesgo alto | La base sola no alcanza para leerlo | Lectura |
| DAT-9 | Nada sensible en direcciones web, logs, errores ni analítica | Siempre | Búsqueda en los logs reales | Lectura |
| DAT-10 | Sin datos reales en desarrollo, pruebas ni demos | Siempre | Datos inventados generados por un script | Lectura |
| DAT-11 | Borrado que alcanza a terceros, y a los backups cuando vencen | Si hay datos personales | Se sigue un registro hasta que desaparece | Prueba |
| DAT-12 | Criptografía de librerías conocidas y números aleatorios seguros | Siempre | Sin algoritmos propios, MD5, SHA-1 ni ECB | Lectura |

## DEP · Dependencias y entrega

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| DEP-1 | Cada paquete nuevo existe, es el correcto y tiene mantenimiento | Siempre | Se mira su repo: un agente puede [inventar nombres](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html) | Lectura |
| DEP-2 | Archivo de versiones exactas en el repo e instalación a partir de él | Siempre | `npm ci` o equivalente en CI | Lectura |
| DEP-3 | Escaneo de vulnerabilidades y plazo para arreglar: 7 días crítica, 30 alta | Siempre | En CI y una vez por semana. Los plazos son una sugerencia | Lectura |
| DEP-4 | Lenguaje, framework, base y sistema con soporte vigente | Siempre | Fecha de fin de soporte en el calendario | Lectura |
| DEP-5 | CI con permisos mínimos y sin secretos para código ajeno | Siempre | [Guía de GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use) | Lectura |
| DEP-6 | Acciones de terceros fijadas por SHA completo | Si usa acciones que no son de GitHub | Búsqueda de `@v` en los workflows. En las oficiales (`actions/*`) es opcional | Lectura |
| DEP-7 | Producción solo recibe lo que pasó por `main` y CI | Desde la primera salida | Nadie despliega desde su máquina | Lectura |
| DEP-8 | Imagen mínima, sin usuario root y escaneada | Si usa contenedores | Escáner de imágenes en CI | Lectura |
| DEP-9 | Lista de componentes (SBOM) y entregables firmados | Riesgo alto, o si distribuye software | Se publican con cada versión | Persona |

## INF · Infraestructura

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| INF-1 | Modo debug apagado y errores sin detalles internos | Desde la primera salida | Provocar un error en producción | Prueba |
| INF-2 | Base, paneles y archivos sin acceso público | Siempre | Intentar entrar desde otra red | Prueba |
| INF-3 | `.git`, `.env`, backups y mapas de código fuera del alcance público | Desde la primera salida | Pedir esas rutas y recibir 404 | Prueba |
| INF-4 | Límite de peticiones, de tamaño y de tiempo | Si es público | Prueba de carga corta en un entorno propio | Prueba |
| INF-6 | Desarrollo y producción separados, con datos y claves propios | Siempre | Dos bases y dos juegos de claves | Lectura |
| INF-7 | Usuario de base con permisos mínimos, no el dueño | Si hay base de datos | No puede borrar tablas | Lectura |
| INF-8 | Backups que la aplicación no puede borrar | Si guarda datos | Otra cuenta u otra credencial | Persona |
| INF-9 | Dominio con bloqueo de transferencia y sin subdominios huérfanos | Si tiene dominio | Repaso de los registros DNS | Persona |
| INF-10 | SPF, DKIM y DMARC | Si envía correo | Prueba externa | Persona |
| INF-11 | Servidor propio: parches, firewall y entrada solo con clave SSH | Si administra servidores | Escaneo de puertos propio | Persona |

## REG · Registro e incidentes

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| REG-1 | Registro de entradas, fallos, permisos negados, cambios de administración y exportaciones | Si hay usuarios | Se reconstruye quién hizo qué y cuándo | Lectura |
| REG-3 | Una falla a mitad de camino deja todo consistente y cerrado | Siempre | Test que corta el servicio externo | Prueba |
| REG-4 | Plan de incidente de una página: cortar, rotar, guardar evidencia, avisar, arreglar | Desde la primera salida | Leído y ensayado una vez | Persona |
| REG-5 | Quién decide avisar a los afectados y a la autoridad, y con qué texto | Si hay datos personales | Contacto y borrador en el runbook | Persona |
| REG-6 | Dirección para reportar fallas de seguridad | Si es público | `security.txt` o `SECURITY.md` | Lectura |
| REG-7 | Auditoría que nadie puede modificar | Riesgo alto | Ni el administrador puede borrarla | Persona |

## AGE · Trabajo con agentes

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| AGE-1 | El agente no puede mergear, publicar ni llegar a datos reales por su cuenta | Siempre | Bloqueado en los permisos del agente o del repositorio, no en un texto. Si el plan no permite bloquearlo, se le niegan esos comandos en su configuración y se anota la excepción | Persona |
| AGE-2 | Una persona lee línea por línea login, permisos, pagos y migraciones | Siempre | Casilla en el PR | Persona |
| AGE-3 | Ningún test borrado o debilitado para que pase | Siempre | Los cambios en tests se revisan aparte | Lectura |
| AGE-4 | Lo que llega de webs, issues o archivos es dato, no orden | Siempre | Regla en `CLAUDE.md` y permisos acotados | Lectura |
| AGE-5 | Skills, plugins y MCP de origen conocido y con permiso mínimo | Siempre | Lista con origen y versión | Persona |
| AGE-6 | `CLAUDE.md`, hooks y configuración revisados como código | Siempre | Entran por PR | Lectura |
| AGE-7 | Sin datos personales ni secretos en lo que se le pega al agente | Siempre | Datos inventados en los ejemplos | Persona |
