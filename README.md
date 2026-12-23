# Dance Room: base de datos en Oracle

Base de datos para una academia de baile, con foco en seguridad, auditoría y rendimiento. Proyecto de curso hecho en equipo.

## Tecnologías
Oracle Database, SQL y PL/SQL.

## Qué incluye
- **Modelo:** 40 tablas, 7 vistas y 7 vistas materializadas.
- **Seguridad:** 3 roles, 3 perfiles y una función que exige contraseñas de 12 caracteres o más. Los perfiles bloquean la cuenta tras 3 intentos fallidos y vencen la contraseña a los 90 días.
- **Auditoría:** triggers que registran los cambios.
- **Rendimiento:** índices y una tabla de facturas particionada por año.

## Archivos

| Tema | Scripts |
|---|---|
| Usuario dueño del esquema | `CREACION_USUARIO_DANCEROOM.sql` |
| Tablas, índices y partición | `CREACION_TABLAS.sql`, `index.sql`, `PARTICIONTABLA.sql` |
| Seguridad | `SEGURIDAD_PASSWORDS.sql`, `CREACION_PERFILES.sql`, `CREACION_ROLES.sql`, `CREACION_USUARIOS.sql` |
| Auditoría | `ALTERAUDITORIA.sql`, `TRIGGERS_AUDITORIA.sql` |
| Vistas | `VistasNormales_y_Vistas_materializadas.sql` |
| Limpieza (**borra las tablas**) | `DROP_TABLAS.sql` |

## Alcance
Es solo la base de datos: no incluye una aplicación. Las contraseñas de los scripts son de ejemplo y hay que cambiarlas antes de usarlos.
