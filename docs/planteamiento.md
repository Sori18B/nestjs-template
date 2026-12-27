# Planteamiento: sistema de citas

Primera versión, enfocada en una barbería. Los nombres del código son generales (`Business`, `Staff`, `Service`, `Appointment`) para poder adaptarla después a otros negocios.

> El negocio descrito es un ejemplo. Falta validar los supuestos con un barbero real.

## Problema

"Barbería Don Beto" tiene 3 barberos y atiende de martes a domingo. Las citas llegan por WhatsApp y llamadas, y el dueño las anota en una libreta mientras trabaja.

- Contesta tarde y pierde clientes.
- A veces apunta a dos personas a la misma hora con el mismo barbero.
- El cliente no sabe qué horarios hay sin preguntar.
- Si alguien cancela, nadie se entera de que el espacio quedó libre.

**Objetivo:** que el cliente vea horarios reales y reserve solo, y que el negocio tenga una agenda confiable sin atender el teléfono.

## Roles

| Acción | Dueño | Barbero | Cliente |
|---|:---:|:---:|:---:|
| Editar el negocio, servicios y horarios | Sí | No | No |
| Dar de alta y desactivar barberos | Sí | No | No |
| Ver toda la agenda | Sí | No | No |
| Ver sus propias citas | Sí | Sí | Sí |
| Reservar | Sí, para un cliente | No | Sí |
| Cancelar o reagendar | Cualquiera | No | Solo las suyas |

- Los tres roles son fijos en esta versión. No hay pantalla para crear roles ni permisos.
- Dueño y barbero son roles **dentro de un negocio**, no de la cuenta. Una misma persona puede ser dueña de un negocio y cliente de otro.
- El dueño también puede atender citas como barbero.

## Alta de usuarios

1. **Cliente:** se registra con nombre, correo y contraseña.
2. **Dueño:** se registra igual y crea su negocio. Al crearlo, queda como dueño.
3. **Barbero:** el dueño genera un enlace de invitación de un solo uso y con vencimiento. El barbero lo abre, inicia sesión o se registra, y queda ligado al negocio.

Nadie puede elegir su rol al registrarse. Al desactivar a un barbero no se borran sus citas anteriores.

## Alcance de la primera versión

1. Registro e inicio de sesión.
2. Alta de negocio, servicios y personal.
3. Horarios y descansos de cada barbero.
4. Consulta de espacios libres y reserva.
5. Cancelar y reagendar.
6. Agenda del día para dueño y barbero.

**Fuera por ahora:** pagos, recordatorios, varias sucursales, app móvil, opción "cualquier barbero", roles personalizados, verificación de correo y recuperación de contraseña.

## Caso de ejemplo

Ana quiere corte y barba, que dura 45 minutos, el sábado con Luis. Luis trabaja de 10:00 a 18:00, descansa de 14:00 a 15:00 y tiene una cita de 11:00 a 11:30. El sistema ofrece solo los inicios donde caben 45 minutos seguidos. Ana elige 11:30 y ese horario deja de estar disponible.

## Reglas de negocio

| Código | Regla |
|---|---|
| RN-01 | Un barbero no puede tener dos citas activas que se encimen. |
| RN-02 | La cita debe caber completa en el horario del barbero, sin tocar descansos. |
| RN-03 | La duración depende del servicio. |
| RN-04 | No se puede reservar en el pasado. |
| RN-05 | El cliente cancela o reagenda hasta 2 horas antes; el dueño, en cualquier momento. |
| RN-06 | La cita conserva el precio y la duración que tenía el servicio al reservar. |
| RN-07 | Cada negocio accede solo a su información. |
| RN-08 | Las citas pueden empezar cada 15 minutos. |
| RN-09 | Para reservar por su cuenta, el cliente necesita una cuenta. |
| RN-10 | No se puede reservar un servicio o barbero inactivo. |

## Criterios de éxito

- Un cliente reserva en menos de un minuto.
- Si dos personas intentan el mismo horario a la vez, solo una lo consigue.
- El dueño consulta su día sin usar la libreta.

## Pendiente por decidir

- Cuando el dueño reserva para alguien sin cuenta, ¿basta con guardar nombre y teléfono?
- ¿Qué pasa con las citas futuras de un barbero que se desactiva?
