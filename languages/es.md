# Telegram Bot de registro · Guía de uso

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · **Español** · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Gestionar los límites de informes, personal y pedidos por grupo. Obtenga una vista previa y publique informes, obtenga la confirmación del cliente y realice un seguimiento de la finalización o cancelación por ambas partes. Los límites son solo registros contables. No se retienen ni se transfieren fondos.

[Página del producto](https://krgbot.com/intl/es/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=filing_es) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Todos los bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/es.md)

## Funciones

- Establezca el número de grupo, la moneda, el método de liquidación, el límite y el estado de activación. Compruebe las cantidades utilizadas y disponibles.
- Gestiona los miembros del grupo, los administradores de Telegram y los permisos de informes por grupo.
- Ingrese el cliente UID, el monto, la caducidad, el representante del grupo, el proyecto y las reglas adicionales. Vista previa antes de publicar.
- Realice un seguimiento de la confirmación del cliente, la finalización o cancelación por ambas partes, la negativa a cancelar y las revisiones mutuas de acuerdo con el estado del pedido.
- Ver detalles, filtrar por estado, revisar estadísticas y exportar registros. El archivo preserva la historia. Compruebe la vista previa antes de eliminar.
- Nunca baje el límite por debajo de la cantidad en uso. Revise los informes abiertos y concilie el uso antes de restablecer.

## Guía de uso

### 1. Operaciones diarias

Crea una instancia de informes en el bot principal y entra con su clave. Gestiona funcionamiento, Token y claves en el centro personal del bot principal; los accesos son separados. Añade el bot como administrador, envía “公群报备”, selecciona el grupo, comprueba permisos y guarda; si no aparece, introduce su ID. Revisa número, moneda, liquidación, activación y capacidad. Autoriza personal y administradores Telegram por grupo. Solo lectura no puede publicar ni configurar; cada persona respeta su ámbito.

### 2. Mensajes y ajustes

UID del cliente obligatorio; usuario opcional. Indica importe, vencimiento o duración, parte del grupo, proyecto y reglas extra, como entrega y aceptación de diseño. Revisa grupo, cliente, moneda, importe y plazo antes de publicar. Publicar no confirma al cliente. Sigue su confirmación y la finalización o cancelación de ambas partes en los detalles. Finalización, cancelación, rechazo y valoraciones dependen del estado e identidad; una acción unilateral no termina el proceso.

### 3. Revisión y permisos

La capacidad registra uso, sin custodia, garantías ni transferencias. No puede bajar del uso; el historial se conserva. Filtra grupo y estado, consulta detalles, estadísticas y exporta. Archivar conserva pedidos e importes estadísticos. Para restablecer, enumera y resuelve cada informe pendiente, comprueba uso cero y cálculos coherentes, luego previsualiza y confirma. No cancela en masa ni borra uso en curso. Eliminar retira de consultas ordinarias, estadísticas y exportaciones; cancela pendientes y libera capacidad. Auditoría y copias quedan; acciones de mensajes antiguos caducan. Revisa la vista previa; borrar configuración de grupo vacío difiere de archivar pedidos.

## Preguntas frecuentes

### ¿Puedo iniciar sesión con la clave del bot todo en uno?

Utilice la clave de administración propia del bot de informes en la página de inicio de sesión de informes dedicada.

### ¿Cómo conecto un grupo?

Añade este bot como administrador de grupo y abre los informes de grupo público en el grupo. Elige el grupo en la configuración, comprueba los permisos y guarda. Ingrese el grupo ID si el grupo falta.

### ¿Puede un nombre de usuario de cliente reemplazar al UID?

No. El UID del cliente es obligatorio y el nombre de usuario es opcional. Compruebe la identidad, el importe, la moneda y la fecha de caducidad antes de publicar.

### ¿Cómo puedo completar o cancelar un informe?

Solicitar la finalización o cancelación en los detalles del pedido. Compruebe las confirmaciones de ambas partes de acuerdo con el estado del pedido y los permisos. Iniciar el proceso no confirma el acuerdo.
