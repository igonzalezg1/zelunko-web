# Documento de seguridad de datos personales

Aplica a MyColumn y Nítido. Es el documento que pide el Reglamento de la Ley Federal de
Protección de Datos Personales en Posesión de los Particulares: qué datos hay, quién los toca,
qué los protege, qué falta y qué se hace si algo sale mal. Revísalo cada 12 meses y cada vez que
cambie el servidor, un proveedor o el tipo de datos que se guardan.

- Responsable del documento: Ivan de Jesus Gonzalez Garcia, quien opera Zelunko.
- Contacto de privacidad: contacto@zelunko.com
- Última revisión: 4 de diciembre de 2026.

## 1. Papel de Zelunko

| Datos | Papel | Quién decide sobre ellos |
| --- | --- | --- |
| Cuentas de clínicas, ópticas, su personal y clientes del portal de Nítido | Responsable | Zelunko |
| Pacientes y clientes que cada clínica u óptica captura | Encargado | La clínica u óptica |

Como encargado, Zelunko solo guarda y procesa esos datos para dar el servicio. El acuerdo de
encargo es la sección 7 de los Términos de MyColumn y la sección 8 de los de Nítido.

## 2. Inventario de datos

| Producto | Datos | Sensibles | Dónde están |
| --- | --- | --- | --- |
| MyColumn | Cuentas: nombre, correo, teléfono, contraseña cifrada, clínica, rol | No | PostgreSQL `mycolumn` |
| MyColumn | Pacientes: identificación, contacto, contacto de emergencia | No | PostgreSQL `mycolumn` |
| MyColumn | Historia clínica, motivo de consulta, mapa de dolor, notas de sesión, mediciones posturales, radiografías, consentimiento con firma | Sí | PostgreSQL `mycolumn` |
| MyColumn | Fotografías del análisis postural (original y anotada) y foto del paciente | Sí | PostgreSQL `mycolumn`; el servicio de análisis las procesa y no conserva copia |
| Nítido | Cuentas de personal y de clientes del portal | No | PostgreSQL `nitido` |
| Nítido | Pacientes: identificación, contacto, datos fiscales | No | PostgreSQL `nitido` |
| Nítido | Antecedentes de salud, examen de la vista, graduación, recetas (incluido el archivo de la receta firmada) y firma del aviso de privacidad | Sí | PostgreSQL `nitido` |
| Nítido | Ventas, apartados, chat del apartado, caja, inventario | No | PostgreSQL `nitido` |
| Nítido | Imagen de la cámara en el probador virtual | Sí | No sale del dispositivo de la persona |
| Ambos | Datos de pago de la suscripción | No | En el proveedor de pagos; aquí solo referencia, tipo de tarjeta y últimos 4 dígitos |

Los archivos (radiografías, recetas, fotos de producto) viven dentro de la base, así que el
respaldo de la base los incluye.

## 3. Quién tiene acceso

| Persona o sistema | A qué | Para qué |
| --- | --- | --- |
| Ivan de Jesus Gonzalez Garcia, operador | Servidor, base de datos, respaldos, consolas de administración | Operar, dar soporte, corregir fallas |
| Personal de cada clínica u óptica | Solo los datos de su clínica u óptica, según su rol y su sucursal | Atender a sus pacientes |
| Proveedores de la sección 4 | Lo que pasa por su servicio | Prestar ese servicio |

Reglas para el operador:

- No abrir expedientes de pacientes salvo para atender un soporte que pidió la clínica, corregir
  una falla o cumplir una orden de autoridad. Anotar cada vez en la bitácora de la sección 8.
- No copiar la base ni los respaldos a equipos personales sin cifrar, ni a servicios que no estén
  en la sección 4.
- El equipo desde el que se entra al servidor tiene disco cifrado, bloqueo de pantalla y las
  llaves SSH con contraseña.
- Si en el futuro entra otra persona, firma un acuerdo de confidencialidad antes de recibir acceso
  y se le da solo lo que necesita.

## 4. Proveedores (subencargados)

Es la lista que los Términos prometen entregar a la clínica u óptica que la pida.

| Proveedor | Servicio | Qué datos ve | País |
| --- | --- | --- | --- |
| Contabo GmbH | Alojamiento del servidor, la base y los respaldos | Todos | Francia |
| Brevo | Envío de correo | Nombre, correo y contenido de los correos | Francia (Unión Europea) |
| Conekta | Cobro de suscripciones | Datos de pago de quien contrata | México |

Antes de agregar un proveedor que toque datos de pacientes: revisar sus términos de tratamiento
de datos, agregarlo aquí y, si cambia de forma importante, avisar a las clínicas y ópticas.

## 5. Medidas de seguridad vigentes

Técnicas:

- HTTPS en todos los dominios, con certificados que renueva el proxy `zelunko-edge`.
- Cifrado adicional de cada petición y respuesta entre la web o la app y el API (X25519 +
  AES-GCM).
- Contraseñas guardadas con bcrypt; nunca en texto legible.
- Correo verificado con código para activar una cuenta.
- Sesiones con vencimiento; límite de peticiones por IP en el API.
- Cada consulta del API filtra por clínica u óptica y, donde aplica, por sucursal; lo ajeno
  responde 404.
- Roles: administrador de la clínica u óptica, personal, y administrador de la plataforma con
  sesión aparte.
- La base no tiene puerto abierto a internet: solo la alcanzan los contenedores del producto.
- Respaldo diario de cada base con `pg_dump`; se conservan 7 días.
- Dos instancias del API por producto.
- Identificadores sellados en las direcciones de la web.
- La copia de datos se descarga con un enlace que vence en 2 minutos y solo lo obtiene quien
  administra la cuenta.
- El consentimiento del paciente se guarda con su firma, el texto que aceptó, la fecha y quién
  del personal la recabó.

Administrativas:

- Acuerdo de encargo dentro de los Términos; aviso de privacidad publicado; plantilla de aviso
  para pacientes en `/patient-notice` de cada producto.
- Registro de la fecha y la versión de los Términos que aceptó cada cuenta.
- Este documento, el plan de la sección 7 y la bitácora de la sección 8.

Físicas:

- Las del centro de datos de Contabo GmbH.
- Las del equipo del operador (sección 3).

## 6. Riesgos y brechas pendientes

Ordenados por lo que más reduce el riesgo.

| Brecha | Riesgo | Qué hacer | Fecha objetivo |
| --- | --- | --- | --- |
| Los respaldos se guardan en el mismo servidor que la base | Si se pierde o se compromete el servidor, se pierden base y respaldos juntos | Copiar el respaldo diario, cifrado, a un almacenamiento en otro proveedor o región | 01/01/2027 |
| Los respaldos no están cifrados | Quien obtenga el archivo lee todos los expedientes | Cifrarlos al crearlos (por ejemplo con `age` o `gpg`) y guardar la llave fuera del servidor | Por definir |
| Solo hay 7 días de respaldos | Un daño que se descubre tarde ya no tiene respaldo sano | Conservar además copias semanales y mensuales | Por definir |
| Nunca se ha probado restaurar un respaldo | Un respaldo que no restaura no sirve | Restaurar uno en una base temporal cada 3 meses y anotarlo en la bitácora | Por definir |
| No hay registro de quién consultó cada expediente | No se puede reconstruir un acceso indebido | Agregar una bitácora de accesos a expedientes en el API | Por definir |
| No se sabe si el disco del servidor está cifrado | Datos legibles si alguien obtiene el disco | Confirmarlo con el proveedor; si no, valorar cifrado de volumen | Por definir |
| Las cuentas no tienen verificación en dos pasos | Una contraseña robada abre los expedientes de una clínica | Ofrecerla al menos a quien administra la clínica y al administrador de la plataforma | 01/01/2027 |
| El acceso al servidor depende de una sola persona | Si no está disponible, nadie atiende un incidente | Dejar en sobre cerrado o gestor de contraseñas un acceso de emergencia para una persona de confianza | 01/01/2027 |

## 7. Plan de respuesta a una vulneración

Es una vulneración: pérdida o destrucción de datos, robo o copia no autorizada, acceso o uso no
autorizado, o daño o alteración no autorizados.

1. **Contener (primeras horas).** Cortar el acceso: cambiar contraseñas y llaves (base, JWT, SSH,
   proveedores), cerrar sesiones, bloquear la cuenta o la IP, y si hace falta poner el producto en
   mantenimiento. No borrar registros: guardar copia de los logs del API, del proxy y del servidor.
2. **Entender.** Qué pasó, desde cuándo, qué producto, qué clínicas u ópticas, qué tipo de datos
   (¿sensibles?), cuántas personas, y si los datos salieron o solo estuvieron expuestos.
3. **Avisar a las clínicas u ópticas afectadas**, sin demora injustificada y al correo de su
   cuenta, cuando la vulneración afecte de forma significativa sus datos. El aviso dice: qué pasó,
   qué datos resultaron afectados, qué se hizo para corregirlo, qué les recomendamos hacer y a
   dónde escribir. Avisar a sus pacientes les corresponde a ellas; ofrecerles un texto base.
4. **Avisar a los titulares de cuentas** cuando los datos afectados sean los de las cuentas, de
   los que Zelunko es responsable, con el mismo contenido.
5. **Corregir la causa** y verificar que no siga abierta.
6. **Documentar** en la bitácora: fecha, causa, alcance, a quién se avisó y cuándo, y qué cambió.

Plantilla del aviso:

> Asunto: Aviso de seguridad sobre tu cuenta de [PRODUCTO]
>
> El [FECHA] detectamos [QUÉ PASÓ, en una o dos frases]. Afectó [QUÉ DATOS] de [QUIÉNES].
> En cuanto lo supimos [QUÉ SE HIZO]. Te recomendamos [ACCIONES: cambiar contraseña, avisar a
> tus pacientes, etc.]. Si tienes dudas escribe a contacto@zelunko.com.

## 8. Bitácora

Llevarla en un archivo aparte, fuera del repositorio. Una línea por evento:

| Fecha | Tipo | Qué pasó | Qué se hizo |
| --- | --- | --- | --- |
| | Acceso a expediente por soporte / solicitud ARCO / copia de datos / eliminación / incidente / prueba de restauración / cambio de proveedor | | |

## 9. Solicitudes

**Derechos ARCO de un titular de cuenta** (Zelunko es responsable): responder en 20 días hábiles
y hacerlo efectivo en los 15 siguientes. Pedir identificación antes de entregar o borrar nada.

**Solicitud de un paciente de una clínica u óptica** (Zelunko es encargado): no resolverla.
Reenviarla a la clínica u óptica el mismo día hábil y ayudarle con lo que el sistema permita.

**Copia de datos:** quien administra la clínica u óptica la descarga solo desde su cuenta
(«Copia de tus datos»), también en modo de solo lectura. Es un ZIP con un CSV por tabla, los
archivos y las firmas. Si no puede entrar y la pide por correo (los Términos dan 30 días
naturales): confirmar que administra la cuenta, generarla, entregarla en un archivo comprimido
con contraseña y mandar la contraseña por otro canal. Cada descarga queda en el log del API.

**Cuenta eliminada desde el sistema:** cualquier usuario puede eliminar su cuenta con su
contraseña. Si era la única persona que administraba la clínica u óptica, esta queda cerrada
(`closedAt`), llega un correo al administrador de la plataforma y hay 30 días naturales para borrar
sus datos de la base. Anotar en la bitácora.

**Eliminación** (no antes de 90 días naturales de terminada la suscripción, con aviso 30 días
antes, o antes si la clínica u óptica lo pide por escrito): borrar los datos de esa cuenta en la
base y dejar que los respaldos venzan por su ciclo. Anotar en la bitácora.

**Requerimiento de autoridad:** pedirlo por escrito, entregar solo lo que ordena y avisar antes a
la clínica u óptica si la ley lo permite.
