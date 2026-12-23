# Dance Room: base de datos en Oracle

Base de datos para una academia de baile, con foco en seguridad y auditoría. Proyecto de curso.

## Qué incluye
- Tablas, índices y una tabla particionada.
- Roles, perfiles y usuarios.
- Función de verificación de contraseñas (mínimo 12 caracteres).
- Triggers de auditoría.
- Vistas normales y materializadas.

## Archivos
Usuario (`CREACION_USUARIO_DANCEROOM.sql`), tablas (`CREACION_TABLAS.sql`), índices (`index.sql`), partición (`PARTICIONTABLA.sql`), seguridad (`SEGURIDAD_PASSWORDS.sql`, `CREACION_PERFILES.sql`, `CREACION_ROLES.sql`, `CREACION_USUARIOS.sql`), auditoría (`ALTERAUDITORIA.sql`, `TRIGGERS_AUDITORIA.sql`) y vistas (`VistasNormales_y_Vistas_materializadas.sql`). `DROP_TABLAS.sql` borra las tablas.

Las contraseñas de los scripts son de ejemplo: hay que cambiarlas antes de usarlos.
