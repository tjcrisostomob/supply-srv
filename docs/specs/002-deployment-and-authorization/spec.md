# Spec 002 — Despliegue autónomo y autorización por rol

## Contexto y objetivo

La spec 001 dejó fuera de alcance el control de acceso: cualquiera que alcance
la API puede crear, registrar, liberar y borrar. Eso es aceptable en un MVP que
solo corre en local, pero impide poner el servicio a disposición de nadie: una
solicitud LIBERADA solo sirve como prueba de lo pedido si consta que quien la
cerró estaba autorizado a cerrarla, y el catálogo de transportistas solo es
fiable si no lo toca cualquiera. Esta funcionalidad cierra el perímetro —nada se
atiende sin identidad— y reparte las operaciones ya existentes entre tres roles,
sin cambiar ninguna regla de negocio de la 001. En paralelo, el servicio deja de
depender de que alguien prepare el entorno a mano: la aplicación se despliega
entera de una vez, tanto sobre un espacio vacío como sobre uno que ya contiene
solicitudes, y en este segundo caso lo guardado sobrevive intacto.

El empaquetado concreto del despliegue (descriptor MTA, módulos, servicios
enlazados) es una decisión del plan, no de esta spec. Aquí solo se fija el
resultado observable: un despliegue en un paso, sin pérdida de datos, y un
acceso gobernado por roles.

## Usuarios / actores

- **Lector.** Consulta solicitudes y catálogo. No altera nada.
- **Solicitante.** Mantiene solicitudes y posiciones, las registra, les asigna
  transportista y las libera.
- **Responsable de datos maestros.** Mantiene el catálogo de transportistas. No
  accede a las solicitudes.
- **Administrador de accesos.** Asigna y retira roles a los usuarios. Trabaja
  fuera del servicio: este no le ofrece ninguna operación.
- **Operador de despliegue.** Instala y actualiza la aplicación, y responde de
  que ninguna actualización pierda datos.

## Historias de usuario

- **H1:** Como responsable del servicio quiero que ninguna petición sin identidad
  válida sea atendida para que el servicio no quede expuesto al llegar a un
  entorno accesible.
- **H2:** Como lector quiero consultar solicitudes y transportistas sin poder
  alterarlos para poder informarme sin riesgo de romper nada.
- **H3:** Como solicitante quiero conservar todas las operaciones sobre
  solicitudes que ya tenía para que el cierre del perímetro no me quite trabajo
  que antes hacía.
- **H4:** Como responsable de datos maestros quiero ser el único que modifica el
  catálogo de transportistas para que nadie introduzca transportistas que no he
  validado.
- **H5:** Como responsable de seguridad quiero que quien solo mantiene datos
  maestros no vea las solicitudes para que el acceso al catálogo no arrastre
  consigo el acceso al negocio.
- **H6:** Como usuario quiero que un rechazo por falta de permiso me lo diga en
  español y sin rodeos para saber que el problema es de autorización y no un
  fallo del servicio.
- **H7:** Como responsable de seguridad quiero que el mensaje de rechazo no
  revele qué rol haría falta ni si el dato existe para no regalar información
  sobre el modelo de autorización.
- **H8:** Como persona quiero iniciar sesión una vez desde el navegador y seguir
  trabajando para no autenticarme en cada operación.
- **H9:** Como operador de despliegue quiero instalar la aplicación entera en un
  solo paso sobre un espacio vacío para no depender de pasos manuales que nadie
  ha escrito.
- **H10:** Como operador de despliegue quiero actualizar la aplicación sin perder
  lo guardado para poder publicar versiones nuevas sin destruir solicitudes ya
  liberadas.
- **H11:** Como sistema consumidor quiero que el número de una solicitud siga
  identificándola después de una actualización para poder referirme a ella con
  el mismo número que anoté antes.
- **H12:** Como administrador de accesos quiero asignar y retirar roles sin tocar
  la aplicación para gestionar altas y bajas sin un redespliegue.
- **H13:** Como desarrollador quiero ejecutar las pruebas con usuarios simulados
  de cada rol para verificar la autorización sin depender del proveedor de
  identidad real.

## Requisitos funcionales (criterios de aceptación en EARS)

### Perímetro e identidad

- **RF-1:** EL SISTEMA exigirá una identidad autenticada en toda petición,
  incluidos el documento de servicio y el de metadatos.
- **RF-2:** SI una petición llega sin identidad autenticada o con una identidad
  no válida, ENTONCES EL SISTEMA la rechazará como no autenticada (401).
- **RF-3:** SI una petición se rechaza por falta de identidad, ENTONCES EL
  SISTEMA no ejecutará ninguna lectura ni ninguna escritura.
- **RF-4:** EL SISTEMA no expondrá ningún recurso que pueda obtenerse sin haber
  iniciado sesión.
- **RF-5:** EL SISTEMA obtendrá los roles de cada usuario de su identidad
  autenticada.
- **RF-6:** EL SISTEMA no guardará en su propia persistencia ni usuarios ni
  asignaciones de rol.

### Roles

- **RF-7:** EL SISTEMA reconocerá exactamente tres roles: lector, solicitante y
  responsable de datos maestros.
- **RF-8:** EL SISTEMA admitirá que un mismo usuario tenga varios roles a la vez,
  sumando los permisos de cada uno.
- **RF-9:** EL SISTEMA no concederá ningún permiso por el solo hecho de estar
  autenticado.
- **RF-10:** SI un usuario autenticado sin ningún rol ejecuta cualquier
  operación, ENTONCES EL SISTEMA la rechazará como no autorizada (403).
- **RF-11:** EL SISTEMA no ofrecerá ninguna operación para crear, modificar ni
  consultar la asignación de roles a usuarios.

### Permisos de consulta

- **RF-12:** DONDE el usuario tenga el rol lector, EL SISTEMA permitirá listar y
  leer solicitudes con sus posiciones y su transportista.
- **RF-13:** DONDE el usuario tenga el rol lector, EL SISTEMA permitirá consultar
  el catálogo de transportistas.
- **RF-14:** DONDE el usuario tenga el rol solicitante, EL SISTEMA permitirá
  listar y leer solicitudes con sus posiciones y su transportista.
- **RF-15:** DONDE el usuario tenga el rol solicitante, EL SISTEMA permitirá
  consultar el catálogo de transportistas.
- **RF-16:** DONDE el usuario tenga el rol responsable de datos maestros, EL
  SISTEMA permitirá consultar el catálogo de transportistas.
- **RF-17:** EL SISTEMA no concederá al rol responsable de datos maestros ningún
  acceso a las solicitudes ni a sus posiciones.
- **RF-18:** SI un usuario sin el rol lector y sin el rol solicitante intenta
  listar o leer solicitudes o sus posiciones, ENTONCES EL SISTEMA rechazará la
  operación (403).

### Permisos sobre solicitudes

- **RF-19:** DONDE el usuario tenga el rol solicitante, EL SISTEMA permitirá
  crear, modificar y eliminar solicitudes conforme a las reglas de la spec 001.
- **RF-20:** DONDE el usuario tenga el rol solicitante, EL SISTEMA permitirá
  añadir, modificar y eliminar posiciones conforme a las reglas de la spec 001.
- **RF-21:** DONDE el usuario tenga el rol solicitante, EL SISTEMA permitirá
  registrar una solicitud conforme a las reglas de la spec 001.
- **RF-22:** DONDE el usuario tenga el rol solicitante, EL SISTEMA permitirá
  liberar una solicitud conforme a las reglas de la spec 001.
- **RF-23:** DONDE el usuario tenga el rol solicitante, EL SISTEMA permitirá
  asignar, sustituir y quitar el transportista de una solicitud conforme a las
  reglas de la spec 001.
- **RF-24:** SI un usuario sin el rol solicitante intenta crear, modificar o
  eliminar una solicitud o una de sus posiciones, ENTONCES EL SISTEMA rechazará
  la operación (403).
- **RF-25:** SI un usuario sin el rol solicitante intenta registrar o liberar una
  solicitud, ENTONCES EL SISTEMA rechazará la operación (403).
- **RF-26:** SI un usuario sin el rol solicitante intenta asignar, sustituir o
  quitar el transportista de una solicitud, ENTONCES EL SISTEMA rechazará la
  operación (403).

### Permisos sobre el catálogo de transportistas

- **RF-27:** DONDE el usuario tenga el rol responsable de datos maestros, EL
  SISTEMA permitirá dar de alta un transportista conforme a las reglas de la
  spec 001.
- **RF-28:** DONDE el usuario tenga el rol responsable de datos maestros, EL
  SISTEMA permitirá modificar un transportista conforme a las reglas de la
  spec 001.
- **RF-29:** DONDE el usuario tenga el rol responsable de datos maestros, EL
  SISTEMA permitirá eliminar un transportista conforme a las reglas de la
  spec 001.
- **RF-30:** SI un usuario sin el rol responsable de datos maestros intenta dar
  de alta, modificar o eliminar un transportista, ENTONCES EL SISTEMA rechazará
  la operación (403).

### Comportamiento del rechazo

- **RF-31:** CUANDO EL SISTEMA rechace una operación por falta de autorización,
  devolverá un mensaje en español que indique que el usuario carece de
  autorización.
- **RF-32:** CUANDO EL SISTEMA rechace una operación por falta de autorización,
  el mensaje no nombrará el rol ni el permiso que habría hecho falta.
- **RF-33:** CUANDO EL SISTEMA rechace una operación por falta de autorización,
  la respuesta no permitirá deducir si los datos referidos existen.
- **RF-34:** SI una petición carece a la vez de autorización y de validez
  funcional, ENTONCES EL SISTEMA aplicará primero la comprobación de
  autorización.
- **RF-35:** CUANDO EL SISTEMA rechace una operación por falta de autorización,
  no dejará ningún cambio parcial aplicado.
- **RF-36:** EL SISTEMA aplicará toda comprobación de autorización en el
  servidor.

### Inicio y vigencia de la sesión

- **RF-37:** CUANDO una persona acceda al servicio desde un navegador sin sesión
  iniciada, EL SISTEMA le pedirá autenticarse antes de atender la petición.
- **RF-38:** CUANDO una persona complete la autenticación, EL SISTEMA la
  devolverá al recurso que había pedido.
- **RF-39:** MIENTRAS una persona mantenga una sesión válida, EL SISTEMA no le
  volverá a pedir credenciales.
- **RF-40:** CUANDO una sesión deje de ser válida, EL SISTEMA tratará las
  peticiones posteriores como no autenticadas (RF-2).
- **RF-41:** MIENTRAS una sesión siga siendo válida, EL SISTEMA aplicará los
  roles con los que esa sesión se inició, aunque la asignación de roles del
  usuario haya cambiado después.
- **RF-42:** CUANDO un usuario inicie una sesión nueva, EL SISTEMA aplicará la
  asignación de roles vigente en ese momento.

### Despliegue e instalación

- **RF-43:** EL SISTEMA se desplegará como una sola aplicación que comprenda el
  servicio, su persistencia y su vínculo con el proveedor de identidad.
- **RF-44:** CUANDO se despliegue la aplicación sobre un espacio vacío, EL
  SISTEMA quedará operativo sin más intervención manual que la asignación de
  roles a usuarios.
- **RF-45:** EL SISTEMA no requerirá ninguna orden manual sobre la base de datos
  para quedar operativo.
- **RF-46:** EL SISTEMA declarará sus tres roles de forma que el administrador de
  accesos pueda asignarlos y retirarlos sin modificar ni redesplegar la
  aplicación.
- **RF-47:** EL SISTEMA no incluirá credenciales ni secretos en el repositorio.

### Conservación de los datos al redesplegar

- **RF-48:** CUANDO se despliegue la aplicación sobre un entorno que ya contiene
  datos, EL SISTEMA conservará todas las solicitudes, todas sus posiciones y
  todo el catálogo de transportistas.
- **RF-49:** CUANDO un redespliegue conserve los datos, EL SISTEMA mantendrá sin
  alterar el estado, el número de solicitud y el contenido de cada solicitud
  existente.
- **RF-50:** CUANDO un redespliegue conserve los datos, EL SISTEMA no duplicará
  ninguna solicitud, ninguna posición ni ningún transportista.
- **RF-51:** CUANDO se registre la primera solicitud posterior a un
  redespliegue, EL SISTEMA le asignará un número mayor que cualquiera asignado
  antes de ese redespliegue.
- **RF-52:** CUANDO se añada la primera posición posterior a un redespliegue a
  una solicitud existente, EL SISTEMA le asignará un número mayor que cualquiera
  ya usado en esa solicitud.
- **RF-53:** SI un despliegue no puede conservar los datos existentes, ENTONCES
  EL SISTEMA lo abortará y dejará operativa la versión anterior con sus datos
  intactos.

### Verificabilidad

- **RF-54:** EL SISTEMA permitirá ejecutar la batería de pruebas automatizadas
  con usuarios simulados de cada rol, sin depender del proveedor de identidad
  real.

## Requisitos no funcionales

- **RNF-1:** Todo texto de rechazo dirigido al usuario se emite en español y vive
  fuera del código, conforme al principio 6 de la constitución.
- **RNF-2:** Esta funcionalidad no altera ninguna regla funcional de la spec 001:
  solo determina quién puede invocar cada operación.
- **RNF-3:** Un cliente que llame directamente a la API no puede saltarse ninguna
  comprobación de autorización.
- **RNF-4:** El despliegue no expone en ningún momento el servicio sin
  autenticación, tampoco durante la instalación.
- **RNF-5:** La retirada de un rol tarda como mucho lo que dure la sesión abierta
  del usuario en surtir efecto.
- **RNF-6:** Un despliegue termina dejando el entorno operativo con sus datos
  íntegros, o lo deja como estaba: no hay resultado intermedio.
- **RNF-7:** El esquema evoluciona por despliegue generado a partir del modelo,
  sin órdenes manuales sobre la base de datos, conforme al principio 5 de la
  constitución.

## Casos límite

1. **Usuario autenticado sin ningún rol.** Pasa el perímetro pero no puede hacer
   nada: toda operación se rechaza con 403 (RF-10), incluida la lectura.
2. **Usuario con varios roles.** Un usuario con lector y solicitante puede todo
   lo de ambos; los permisos se suman y ninguno resta (RF-8).
3. **Responsable de datos maestros que intenta leer solicitudes.** Se rechaza con
   403 (RF-17, RF-18): su rol se limita a los datos maestros. Si además necesita
   consultarlas, se le asigna también el rol lector.
4. **Rechazo sobre un dato inexistente.** Un usuario sin permiso que pide una
   solicitud inventada recibe el mismo 403 que si existiera (RF-33): la respuesta
   no distingue el caso.
5. **Falta de permiso y operación inválida a la vez.** Un lector que intenta
   liberar una solicitud que ya está LIBERADA recibe el rechazo por autorización
   (RF-34), no el de estado de la spec 001.
6. **Solicitante que intenta borrar un transportista en uso.** Se rechaza por
   falta de rol (RF-30) antes de llegar a la comprobación de uso de la spec 001.
7. **Sesión que caduca a mitad del trabajo.** La siguiente petición se trata como
   no autenticada (RF-40); lo ya guardado permanece y lo no enviado se pierde.
8. **Retirada de un rol con sesión abierta.** El usuario conserva los permisos
   hasta que su sesión deje de ser válida (RF-41) y los pierde al volver a
   entrar (RF-42). Es la consecuencia aceptada de no revalidar los roles en cada
   petición: una revocación urgente exige además invalidar la sesión desde el
   proveedor de identidad, lo que queda fuera del servicio.
9. **Concesión de un rol con sesión abierta.** Simétrico al anterior: el permiso
   nuevo no se aplica hasta la sesión siguiente, aunque el administrador ya lo
   haya asignado.
10. **Metadatos sin sesión.** No se sirven: el perímetro no tiene excepciones
    (RF-1, RF-4). Un cliente que quiera descubrir el contrato debe autenticarse.
11. **Solicitud LIBERADA y rol lector.** La puede leer siempre y no la puede
    alterar nunca, lo que coincide con la inmutabilidad ya fijada en la spec 001.
12. **Redespliegue con solicitudes LIBERADAS.** Sobreviven con el mismo número y
    el mismo contenido (RF-48, RF-49). Una solicitud liberada que cambiara al
    actualizar dejaría de ser prueba de lo pedido, que es todo el valor de la
    spec 001.
13. **Continuidad de la numeración tras un redespliegue.** El contador no vuelve
    a empezar: la siguiente solicitud registrada recibe un número mayor que
    cualquiera anterior (RF-51), y lo mismo vale para las posiciones dentro de
    una solicitud (RF-52). Sin esto, un redespliegue reasignaría números ya
    usados e incumpliría RF-9 y RF-24 de la spec 001.
14. **Redespliegue que no puede conservar los datos.** No se aplica a medias: se
    aborta y sigue corriendo la versión anterior con todo intacto (RF-53). Es
    preferible no publicar la versión nueva a publicarla habiendo perdido
    solicitudes.
15. **Redespliegue con usuarios trabajando.** Las sesiones abiertas pueden
    perderse durante la actualización; lo ya guardado permanece (RF-48) y lo no
    enviado se pierde, como en el caso 7. No se exige continuidad de servicio
    durante el despliegue.

## Fuera de alcance

- **Filtrado por instancia:** quien puede leer solicitudes las lee todas; no hay
  «cada uno ve lo suyo» ni acotación por centro, sociedad u organización.
- **Registro de quién creó cada solicitud:** no se añade ningún campo a la
  solicitud, en coherencia con lo anterior.
- **Segregación de funciones** dentro del rol solicitante: quien registra puede
  liberar.
- **Roles distintos de los tres acordados**, y roles configurables o compuestos.
- **Revocación inmediata de permisos** e invalidación de sesiones abiertas desde
  el servicio.
- **Consumidores técnicos sin persona detrás** (sistema a sistema con
  credenciales propias).
- **Gestión de usuarios desde el servicio:** alta, baja y asignación de roles se
  hacen fuera.
- **Auditoría de accesos:** quién entró, qué intentó y cuándo.
- **Puntos de acceso públicos**, incluidos chequeo de estado y metadatos
  abiertos.
- **Multi-tenant** y separación de datos por cliente.
- **Promoción entre entornos y automatización de la entrega** (canalización de
  construcción y despliegue, entornos de calidad y producción).
- **Copias de seguridad, restauración y recuperación ante desastre:** que un
  redespliegue no borre datos no es lo mismo que poder recuperarlos si se
  pierden por otra causa.
- **Vuelta atrás a una versión ya desplegada** una vez el despliegue ha
  terminado con éxito.
- **Continuidad de servicio durante el despliegue:** se admite que el servicio
  no responda mientras se actualiza.
- **Rotación y custodia de secretos** más allá de no guardarlos en el
  repositorio.
- **Tiempos de sesión a medida**, cierre de sesión explícito y sesión única.
- **Interfaz de usuario:** sigue siendo solo el servicio; la pantalla de inicio
  de sesión es la que ofrezca el proveedor de identidad.

## Criterios de finalización

1. Se despliega la aplicación completa sobre un espacio vacío en un solo paso y,
   tras asignar roles, el flujo principal de la spec 001 funciona de extremo a
   extremo con sesión iniciada: crear borrador → añadir posición → registrar →
   asignar transportista → liberar.
2. Se redespliega sobre ese mismo entorno y, después, la solicitud LIBERADA
   sigue existiendo con el mismo número, el mismo estado, las mismas posiciones
   y el mismo transportista.
3. Tras ese redespliegue, la siguiente solicitud registrada recibe un número
   mayor que el de la anterior, y la siguiente posición de una solicitud
   existente un número mayor que los ya usados en ella.
4. Cada RF de esta spec tiene al menos una prueba automática asociada y
   `npm test` pasa en verde.
5. Para cada operación expuesta existe una prueba con rol permitido y otra con
   rol insuficiente que devuelve 403, conforme al principio 4 de la constitución.
6. Existe una prueba de que el rol responsable de datos maestros recibe 403 al
   leer solicitudes.
7. Una petición sin sesión devuelve 401, también contra el documento de
   metadatos.
8. Un usuario autenticado sin ningún rol recibe 403 en todas las operaciones.
9. El mensaje de rechazo por autorización está en español y no nombra ningún rol
   ni permiso.
10. Ningún literal de mensaje al usuario vive en el código (constitución 6) y
    ningún secreto vive en el repositorio.
11. El README describe el perímetro, los tres roles y la garantía de que un
    redespliegue conserva los datos.
12. Esta spec no contiene ningún `[NECESITA ACLARACIÓN]` sin resolver.

## Dudas abiertas

Ninguna. Las tres dudas de la primera redacción se cerraron en la entrevista del
2026-09-18 y sus respuestas están incorporadas a los requisitos.
