# Lo que se suma según el tipo

Se usan todos los bloques que correspondan. En estas tablas, “Siempre” quiere decir siempre que el proyecto sea de ese tipo.

Cómo leer la columna **Quién**: *Lectura*, se responde leyendo código, documentos y configuración. *Prueba*, hay que ejecutar algo en un entorno propio. *Persona*, lo confirma el dueño (un panel, un contrato, una decisión).

## WEB · Sitios y aplicaciones web

Un sitio estático sin login ni formularios usa WEB-1 a WEB-3 y WEB-8 a WEB-10.

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| WEB-1 | Solo HTTPS, con redirección y HSTS | Siempre | HTTP redirige y aparece la cabecera | Prueba |
| WEB-2 | Política de contenido (CSP) que limita de dónde se cargan scripts | Siempre | [Guía de cabeceras de OWASP](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) y consola sin violaciones | Prueba |
| WEB-3 | `nosniff`, `Referrer-Policy` y bloqueo de iframes ajenos | Siempre | Escáner de cabeceras | Prueba |
| WEB-4 | Cookies de sesión con `HttpOnly`, `Secure` y `SameSite` | Si hay login | Herramientas del navegador | Prueba |
| WEB-5 | Protección CSRF en toda acción que cambia datos | Si la sesión va por cookie | Pedido desde otro origen, rechazado | Prueba |
| WEB-6 | CORS con lista de orígenes propios | Si otro origen la llama | Origen inventado, rechazado | Prueba |
| WEB-7 | Tokens de sesión fuera de `localStorage`; al salir se limpian los datos locales | Si hay login | Revisar el almacenamiento después de salir | Prueba |
| WEB-8 | Solo claves públicas por diseño en el navegador | Siempre | Buscar claves en el código compilado | Lectura |
| WEB-9 | Pocos scripts de terceros, con integridad verificada si son fijos | Siempre | Lista con el motivo de cada uno | Lectura |
| WEB-10 | Entorno de prueba con contraseña y fuera de los buscadores | Siempre | Abrirlo sin sesión | Prueba |
| WEB-11 | Redirecciones solo a destinos permitidos | Si redirige por parámetro | Test con un dominio ajeno | Prueba |
| WEB-12 | Respuestas privadas sin caché compartida | Si hay login | `Cache-Control: no-store` | Prueba |
| WEB-13 | Freno a robots en registro, contacto y recuperación | Si hay formularios públicos | Envíos repetidos frenados | Prueba |

## API · APIs y servicios

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| API-1 | Contrato escrito y validado en cada pedido | Siempre | Campo desconocido o mal formado, rechazado | Prueba |
| API-2 | Páginas y filtros con máximo | Siempre | Pedir un millón de filas devuelve el tope | Prueba |
| API-3 | Límite por cliente en acciones caras o abusables: compras, reservas, mensajes | Siempre | Test de repetición | Prueba |
| API-4 | Claves por consumidor, revocables y nunca en la dirección | Si la usan otros sistemas | Revocar una no afecta a las demás | Prueba |
| API-5 | Versiones viejas y rutas de prueba apagadas | Siempre | Inventario contra lo que responde | Lectura |
| API-6 | Respuestas de terceros validadas, con tiempo máximo y sin confiar en ellas | Si consume otras | Test con respuesta rara o lenta | Prueba |
| API-7 | Repetir el mismo pedido no duplica el efecto | Si cobra, reserva o envía | Mismo pedido dos veces, un solo resultado | Prueba |
| API-8 | GraphQL con límite de profundidad y costo | Si usa GraphQL | Consulta anidada, rechazada | Prueba |
| API-9 | WebSocket con TLS, origen verificado y permiso por mensaje | Si usa WebSocket | Conexión sin sesión, rechazada | Prueba |

## MOV · Aplicaciones móviles

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| MOV-1 | Datos sensibles en Keychain o Keystore, no en archivos ni preferencias | Siempre | Inspeccionar los archivos de la app | Prueba |
| MOV-2 | Ningún secreto dentro del paquete | Siempre | Desarmarlo y buscar claves | Prueba |
| MOV-3 | Todo por TLS, sin excepciones en la configuración | Siempre | Revisar ATS y Network Security Config | Prueba |
| MOV-4 | Enlaces profundos y pantallas exportadas que validan lo que reciben | Si tiene enlaces | Abrir enlaces manipulados | Prueba |
| MOV-5 | WebView sin acceso a archivos ni a funciones nativas de más | Si usa WebView | Cargar una página ajena | Prueba |
| MOV-6 | Permisos mínimos, pedidos en el momento de usarlos | Siempre | La app funciona si se niegan | Lectura |
| MOV-7 | Pantallas sensibles ocultas en capturas y en el selector de apps; notificaciones sin datos privados | Si muestra datos sensibles | Bloquear el teléfono y mirar | Prueba |
| MOV-8 | Biometría atada a una clave del sistema, no a un sí o no | Si usa biometría | Revisión de código | Lectura |
| MOV-9 | Al salir se borran los datos locales y el token | Si hay login | Inspección después de salir | Prueba |
| MOV-10 | Forma de obligar a actualizar una versión insegura | Siempre | Simular una versión vieja | Prueba |
| MOV-11 | Claves de firma guardadas aparte y con copia | Siempre | Dos lugares, acceso limitado | Persona |
| MOV-12 | Borrado de cuenta desde la app | Si permite crear cuentas | Lo exigen [Apple](https://developer.apple.com/support/offering-account-deletion-in-your-app/) y [Google](https://support.google.com/googleplay/android-developer/answer/13327111); Google pide también un enlace web | Persona |
| MOV-13 | Versión de SDK que acepta cada tienda | Si se publica | Requisito vigente de [Google Play](https://developer.android.com/google/play/requirements/target-sdk) y de [Apple](https://developer.apple.com/news/upcoming-requirements/) | Persona |
| MOV-14 | Declaración de privacidad de la tienda igual a lo que la app hace | Si se publica | Comparar con el tráfico real y los SDK incluidos | Persona |
| MOV-15 | Fijado de certificado, detección de manipulación y ofuscación | Riesgo alto | Prueba con un proxy y un equipo modificado | Prueba |

## ESC · Escritorio, línea de comandos y extensiones

Un script local sin servidor ni usuarios usa ESC-3 y, si guarda datos o abre un puerto, ESC-4 y ESC-5.

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| ESC-1 | Instalador firmado (y notarizado en macOS) | Si se distribuye | Instalar en un equipo limpio, sin avisos | Prueba |
| ESC-2 | Actualización automática con firma verificada | Si se actualiza sola | Paquete alterado, rechazado | Prueba |
| ESC-3 | Funciona sin permisos de administrador | Siempre | Usuario común | Prueba |
| ESC-4 | Credenciales en el llavero del sistema y archivos propios con permisos cerrados | Si guarda datos | Leerlos con otro usuario falla | Prueba |
| ESC-5 | Servidor local solo en `127.0.0.1` y con token | Si abre un puerto | Otro equipo no llega | Prueba |
| ESC-6 | Ventanas web aisladas, sin acceso a Node | Si usa Electron o similar | Configuración revisada | Lectura |
| ESC-7 | Permisos mínimos por sitio | Si es extensión de navegador | Manifiesto justificado línea por línea | Lectura |
| ESC-8 | Lectores, impresoras y archivos tratados como entrada no confiable | Si usa hardware | Código de barras con texto malicioso | Prueba |

## AUT · Automatizaciones y bots

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| AUT-1 | Webhook de entrada con autenticación o firma | Si recibe webhooks | Llamada sin firma, rechazada. [Meta](https://developers.facebook.com/docs/graph-api/webhooks/getting-started) firma con `X-Hub-Signature-256` | Prueba |
| AUT-2 | Credenciales en el gestor de la herramienta, no en los nodos ni en lo exportado | Siempre | Escanear el archivo exportado | Lectura |
| AUT-3 | Una ejecución repetida no duplica envíos ni cobros | Siempre | Correrla dos veces | Prueba |
| AUT-4 | Reintentos limitados y flujo de error conectado al aviso de BAS-28 | Siempre | Cortar el servicio y esperar el aviso | Prueba |
| AUT-5 | Tope de envíos y corte de bucles | Si manda mensajes o gasta | Provocar el bucle en prueba | Prueba |
| AUT-6 | Números, cuentas y destinatarios de prueba separados | Si escribe a personas | En prueba no se llega a un cliente | Prueba |
| AUT-7 | Panel cerrado al público, con doble factor si el plan lo permite | Siempre | Abrirlo desde otra red | Prueba |
| AUT-8 | Nodos que ejecutan comandos o leen el disco, bloqueados si no se usan | Si es n8n propio | Lista de nodos excluidos | Lectura |
| AUT-9 | Copia de la clave de cifrado, fuera del servidor | Si es n8n propio | Restaurar en otra instancia | Persona |
| AUT-10 | Historial de ejecuciones con vencimiento y sin datos de más | Si pasan datos personales | Mirar una ejecución vieja | Persona |
| AUT-11 | Consentimiento y forma de darse de baja | Si escribe a personas | Pedir la baja y no recibir más | Prueba |
| AUT-12 | Webhooks y flujos de prueba apagados o con clave | Si hay entornos o flujos de prueba | Llamarlos sin clave desde afuera y no obtener respuesta útil | Prueba |

## IA · Sistemas con un modelo de lenguaje

Se suma a la capa Con IA.

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| IA-1 | Se asume que el modelo puede ser engañado: el daño posible se limita afuera del prompt | Siempre | Pregunta escrita: “si obedece al atacante, ¿qué logra?” | Lectura |
| IA-2 | Cada herramienta con permiso mínimo y con los permisos del usuario, verificados en el servidor | Si usa herramientas | Pedirle datos de otro usuario | Prueba |
| IA-3 | Confirmación de una persona antes de cobrar, borrar o escribir a terceros | Si actúa | No hay camino que la evite | Prueba |
| IA-4 | Salida validada con esquema y tratada como entrada no confiable | Siempre | Respuesta con HTML o SQL no se ejecuta | Prueba |
| IA-5 | Sin secretos ni reglas de seguridad que dependan del prompt | Siempre | Se publica el prompt y no pasa nada | Lectura |
| IA-6 | Texto de webs, correos y archivos marcado como dato | Si lee contenido ajeno | Evals con instrucciones escondidas | Prueba |
| IA-7 | Búsqueda y memoria separadas por usuario o cliente | Si tiene memoria o documentos | Test cruzado entre dos clientes | Prueba |
| IA-8 | Tope de gasto, de pasos y de largo por usuario | Siempre | Conversación en bucle, cortada | Prueba |
| IA-9 | Evals de ataque además de las de calidad | Siempre | En CI, con un caso nuevo por incidente | Prueba |
| IA-10 | Qué guarda el proveedor, por cuánto tiempo y si entrena con eso | Siempre | Decisión escrita con enlace al contrato | Persona |
| IA-11 | Aviso de que es una IA y paso a una persona | Si habla con personas | Pedir un humano funciona | Prueba |
| IA-12 | Interruptor para apagarlo sin desplegar | Siempre | Probado | Prueba |
| IA-13 | Lo que afirma sobre salud, plata o ley lleva fuente o se deriva | Si toca esos temas | Evals específicas | Prueba |
| IA-14 | Varios agentes: identidad propia, mensajes verificados y límite de contagio de errores | Si hay más de uno | Uno comprometido no arrastra al resto | Prueba |
| IA-15 | Versión del modelo fijada, y aviso si el proveedor responde con otra | Siempre | Comparar el modelo pedido con el que informa la respuesta; correr las evals antes de cambiarlo | Lectura |

## PAG · Cobros

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| PAG-1 | Los datos de la tarjeta nunca pasan por el sistema propio: página del proveedor | Siempre | Ningún campo de tarjeta propio | Lectura |
| PAG-2 | El precio se calcula en el servidor | Siempre | Cambiar el monto en el navegador no sirve | Prueba |
| PAG-3 | Pago confirmado por aviso firmado o consulta al proveedor | Siempre | Volver a la página de éxito sin pagar no acredita | Prueba |
| PAG-4 | Un aviso repetido acredita una sola vez | Siempre | Reenviar el mismo aviso | Prueba |
| PAG-5 | Conciliación entre lo cobrado y lo registrado | Siempre | Informe diario con diferencias | Persona |
| PAG-6 | Devoluciones con permiso propio y registro | Si hay devoluciones | Usuario común, rechazado | Prueba |
| PAG-7 | Qué cuestionario PCI corresponde | Si cobra con tarjeta | [Consejo PCI](https://blog.pcisecuritystandards.org/faq-clarifies-new-saq-a-eligibility-criteria-for-e-commerce-merchants): un formulario embebido pide proteger la página de scripts; una redirección, no | Persona |

## LIB · Repos públicos, librerías, datos y dispositivos

| ID | Qué tiene que estar | Cuándo | Cómo se comprueba | Quién |
|---|---|---|---|---|
| LIB-1 | Repo sin datos internos ni en el historial | Si es público | Lista de términos bloqueados antes de cada commit | Lectura |
| LIB-2 | Publicación con doble factor o desde CI, sin clave permanente | Si publica un paquete | Configuración del registro | Persona |
| LIB-3 | PR ajenos que no corren con secretos | Si acepta aportes | Aprobación manual del CI | Lectura |
| LIB-4 | Notebooks e informes sin datos personales en las salidas | Si analiza datos | Limpieza automática antes del commit | Lectura |
| LIB-5 | Acceso de solo lectura a la fuente | Si analiza datos | Intentar escribir falla | Prueba |
| LIB-6 | Dispositivos con clave única, actualización firmada y red separada | Si hay dispositivos | Sin claves de fábrica | Persona |
