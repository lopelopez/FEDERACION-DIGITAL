# FEDERACIÓN DIGITAL

Plataforma institucional para la Federación de Juntas de Vecinos y Grupos Comunitarios de Río Verde Arriba, Villa Cutupú.

## Estado del proyecto

Base técnica y autenticación inicial: la aplicación usa Next.js App Router, TypeScript, Tailwind CSS, shadcn/ui y Supabase (Auth, PostgreSQL con RLS y Storage). Las credenciales públicas del proyecto Supabase están guardadas localmente en `.env.local`, que Git ignora.

## Requisitos

- Node.js 20.9 o posterior
- npm

## Ejecutar localmente

1. Ejecuta `npm run dev` y visita http://localhost:3000.
2. Para entrar al panel, abre `/login` y usa una cuenta existente en Supabase Auth.
3. La clave secreta del servidor se configura como `SUPABASE_SECRET_KEY` en `.env.local`; nunca debe llevar el prefijo `NEXT_PUBLIC_` ni compartirse.

La clave publishable de Supabase puede estar en el cliente. Nunca pongas una `service_role` key en el frontend ni en una variable `NEXT_PUBLIC_*`. La autorización debe aplicarse con políticas RLS y verificaciones del lado servidor.

## Estructura prevista

- `src/app`: rutas y páginas Next.js.
- `src/components`: componentes compartidos.
- `src/features`: módulos funcionales de la plataforma.
- `src/lib`: clientes Supabase, validaciones y utilidades.
- `src/types`: tipos compartidos.
- `supabase/migrations`: cambios versionados del esquema PostgreSQL y políticas RLS.
- `supabase/config.toml`: configuración del proyecto local de Supabase.

shadcn/ui está inicializado con `components.json`, Tailwind 4 y un componente Button. Para incorporar otros componentes usa `npx shadcn@latest add <componente>`; no hace falta dejar el CLI como dependencia de producción.

## Supabase

Cuando se cree el proyecto Supabase, habilitar Auth y Storage. PostgreSQL con Row Level Security (RLS) es la frontera principal de autorización. Las operaciones privilegiadas, aprobaciones, asignaciones y generación de códigos de seguimiento deben validarse en servidor; las claves privilegiadas nunca llegan al navegador.

La migración inicial crea perfiles, roles, organizaciones, membresías y solicitudes de registro/afiliación. La página pública `/registrar-organizacion` y la bandeja privada `/dashboard/solicitudes-organizaciones` están preparadas para recibir y revisar solicitudes. El directorio público `/organizaciones` muestra solo organizaciones aprobadas y con visibilidad pública.

## Estado remoto

La migración `20261123000100_core_schema.sql` se ejecutó manualmente desde el SQL Editor de Supabase. La base remota tiene esas tablas, pero la CLI todavía no tiene registrada esta migración en su historial remoto. No vuelvas a ejecutarla ni uses `supabase db push` hasta reconciliar ese historial.

La migración `20261123000200_organization_registration_intake.sql` agrega referencias de solicitud, límite de envíos por teléfono/correo, auditoría y una función protegida para aprobar o rechazar solicitudes. Debe ejecutarse manualmente en SQL Editor antes de usar el formulario y la bandeja.

La migración `20261123000300_assign_organization_president.sql` agrega una función protegida para asignar una cuenta existente de Supabase Auth como presidente de una organización. Debe ejecutarse manualmente en SQL Editor antes de usar `/dashboard/organizaciones`.

La migración `20261124000100_organization_dashboard_access.sql` permite que cada usuario autenticado lea únicamente sus propias asignaciones de rol. Debe ejecutarse antes de habilitar el panel individual `/dashboard/mi-organizacion`.

La migración `20261124000200_membership_management.sql` habilita la revisión protegida de solicitudes de afiliación, el registro de miembros aprobados y la lectura de datos básicos de solicitantes por la directiva autorizada. Debe ejecutarse antes de usar las secciones `/dashboard/mi-organizacion/afiliaciones` y `/dashboard/mi-organizacion/miembros`.

La migración `20261124000300_secure_membership_invitations.sql` crea enlaces seguros con token aleatorio, vencimiento, límite de usos y revocación. Permite solicitar afiliación directamente desde el enlace, sin crear una cuenta. Guarda nombre, cédula, cargo/función solicitada, teléfono y dirección como datos privados. Debe ejecutarse después de `20261124000200_membership_management.sql`.

La migración `20261124000400_organization_meetings.sql` habilita convocatorias de reuniones y actividades, actas, control de asistencia y seguimiento de acuerdos dentro de cada organización. Debe ejecutarse después de las migraciones anteriores antes de usar `/dashboard/mi-organizacion/reuniones`.

La migración `20261124000500_citizen_support.sql` crea los expedientes ciudadanos, el historial de seguimiento y la cola privada para la Federación. La atención pública está en `/atencion-ciudadana`, la consulta del expediente en `/consultar-caso`, la gestión privada en `/dashboard/solicitudes-ciudadanas` y los expedientes remitidos a cada Junta en `/dashboard/mi-organizacion/casos`. El formulario permite reportes anónimos y limita los envíos por origen. Los datos de contacto, notas internas y hash del token se guardan en tablas privadas y solo la Federación puede consultar los contactos. Debe aplicarse después de las migraciones anteriores.

La migración `20261125000100_document_library.sql` crea la biblioteca documental y un bucket privado de Supabase Storage. La página pública `/documentos` muestra documentos publicados. La Federación administra la biblioteca desde `/dashboard/documentos`, y cada organización gestiona sus archivos privados desde `/dashboard/mi-organizacion/documentos`. Las descargas pasan por una comprobación RLS y usan enlaces firmados de corta duración. Se permiten PDF, Word, Excel, JPG y PNG hasta 4 MB.

La migración `20261125000200_document_server_permissions.sql` concede al rol privilegiado usado exclusivamente por el servidor permiso para guardar metadatos y archivar documentos. No amplía permisos de `anon` ni `authenticated`.

La migración `20261125000300_document_delete_permission.sql` concede al rol exclusivo del servidor permiso para eliminar metadatos de documentos. Debe ejecutarse manualmente en SQL Editor antes de habilitar la eliminación permanente desde la biblioteca. La interfaz borra el registro y el objeto privado de Storage tras una confirmación explícita.

La migración `20261125000400_citizen_request_attachments.sql` crea un bucket privado y los metadatos de evidencia para reportes ciudadanos. Debe ejecutarse manualmente después de `20261124000500_citizen_support.sql`. El formulario acepta una imagen JPG/PNG o PDF de hasta 4 MB; solo el personal autorizado de la Federación y la Junta asignada puede descargarla.

La migración `20261126000100_citizen_notification_recipient.sql` agrega una función interna para que el servidor obtenga el correo del ciudadano al que una Junta asignada debe informar sobre cambios de su caso. Debe ejecutarse manualmente después de las migraciones de atención ciudadana. La función solo puede invocarla `service_role`.

La migración `20261126000200_manage_organization_members.sql` permite que la presidencia o secretaría actualice el cargo, desactive y reactive miembros. Las bajas conservan el registro para mantener la relación con reuniones, asistencia y auditoría; también quitan los roles de miembro o tesorero de esa organización. Debe ejecutarse manualmente antes de usar esos controles.

La migración `20261130000100_public_community_calendar.sql` agrega la publicación opcional de reuniones y actividades. Debe ejecutarse manualmente en SQL Editor después de `20261124000400_organization_meetings.sql`. Las actividades son privadas por defecto; solo se muestran eventos futuros programados de organizaciones aprobadas y públicas en `/calendario`.

La bandeja de atención ciudadana permite a los roles de la Federación descargar un reporte CSV de los expedientes del filtro actual. El reporte incluye el código, tipo, descripción, comunidad, estado, prioridad, organización asignada, respuesta pública y fecha; omite contactos privados.

Configura `NEXT_PUBLIC_APP_URL` con la dirección base de la aplicación (en desarrollo, `http://localhost:3000`) para generar los enlaces de afiliación.

Para habilitar las operaciones del servidor, configura `SUPABASE_SECRET_KEY` en `.env.local` con una Secret Key de Supabase (`sb_secret_...`). Esta clave es privada, no se comparte ni se agrega al repositorio. Tras cambiarla, reinicia el servidor de desarrollo.

La recuperación de contraseña utiliza Supabase Auth. En Authentication → URL Configuration, configura la URL base de la aplicación en Site URL y permite las direcciones completas `http://localhost:3000/auth/callback` y `https://tu-dominio/auth/callback` (sustituye el dominio de producción). En producción configura SMTP propio para la entrega fiable de los correos de recuperación.

Las notificaciones transaccionales usan la configuración SMTP de la aplicación: `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD` y `SMTP_FROM`. Configúrala en `.env.local` para desarrollo y en los secretos del servidor para producción. Las credenciales SMTP son privadas y no deben llevar el prefijo `NEXT_PUBLIC_`. Se envía un acuse al correo que presenta un caso o solicitud de registro, avisos cuando la Federación o una Junta actualiza un caso, y la decisión de revisión del registro. Si configuras `FEDERATION_NOTIFICATION_EMAIL`, también recibirás avisos internos de nuevos casos y solicitudes. Los correos de casos no contienen el token privado de seguimiento ni notas internas; un fallo de entrega no impide guardar los cambios.

El inicio de sesión dirige las cuentas de organización a su panel `/dashboard/mi-organizacion`. La bandeja de solicitudes y la gestión de presidentes comprueban la sesión y el rol antes de operar. La solicitud pública se valida en servidor; la revisión y la asignación de presidentes se ejecutan mediante funciones SQL que solo puede invocar el servidor privilegiado. La evidencia opcional de los reportes ciudadanos está habilitada mediante la migración `20261125000400_citizen_request_attachments.sql` y los avisos de seguimiento usan SMTP.

El repositorio Git local está inicializado. No se ha creado un proyecto Git remoto.
La migración 20261130000200_news_announcements.sql crea la gestión de noticias y comunicados de la Federación. Debe ejecutarse manualmente en SQL Editor. El equipo autorizado puede redactar borradores, publicar, retirar o archivar; el portal público /noticias solo muestra publicaciones vigentes.
La migración 20261130000300_public_representative_directory.sql permite que la directiva decida qué miembro activo aparece en /representantes. Aplícala después de 20261124000300_secure_membership_invitations.sql y antes de usar el control desde el directorio interno. Solo publica nombre, cargo y organización; al desactivar a un miembro se oculta automáticamente.
La migración 20261130000400_federation_projects.sql crea el módulo de proyectos para el panel de la Federación y su vista pública opcional en /proyectos. Aplícala manualmente en SQL Editor. Los proyectos son internos por defecto; los cambios de avance y visibilidad se registran en la auditoría.
El registro de auditoría se consulta desde /dashboard/auditoria. Está restringido a los roles de administración de la Federación, muestra hasta 200 eventos y permite filtrar por área y rango de fechas.
La vista /dashboard/informes reúne conteos agregados de organizaciones, miembros, casos ciudadanos y proyectos. Solo está disponible para roles administrativos de la Federación y no consulta nombres ni datos de contacto.
La migración 20261130000500_organization_public_profile.sql agrega la descripción institucional editable desde el panel de cada organización. Aplícala manualmente en SQL Editor. La descripción se muestra en el perfil público; solo presidencia y secretaría pueden cambiarla.
