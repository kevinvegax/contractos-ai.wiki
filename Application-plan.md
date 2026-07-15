# Aplicación simple para evidencias de proyectos

## 1. Roles

### Administrador

Puede:

* Crear, editar y cerrar proyectos.
* Crear usuarios.
* Asignar usuarios a proyectos.
* Consultar todas las evidencias.
* Aprobar o rechazar evidencias.
* Consultar facturas.
* Descargar archivos.
* Generar reportes.
* Ver el avance de cada proyecto.

### Usuario de la aplicación

Puede:

* Consultar sus proyectos asignados.
* Ver las actividades que debe realizar.
* Subir fotografías.
* Subir facturas y documentos.
* Agregar comentarios.
* Enviar evidencias para revisión.
* Consultar si una evidencia fue aprobada o rechazada.
* Corregir evidencias rechazadas.

---

# 2. Funcionamiento general

El flujo principal sería:

```text
Administrador crea proyecto
→ Asigna usuario
→ Usuario consulta proyecto
→ Usuario sube fotos o documentos
→ Envía evidencia
→ Administrador revisa
→ Aprueba o rechaza
→ Usuario corrige si es necesario
→ Proyecto queda documentado
```

---

# 3. Módulos necesarios

## Inicio de sesión

Campos:

* Correo.
* Contraseña.
* Recuperar contraseña.

Después de iniciar sesión, el sistema identifica si es administrador o usuario.

## Proyectos

Cada proyecto debe contener:

* Nombre.
* Descripción.
* Dirección.
* Fecha de inicio.
* Fecha estimada de término.
* Estado.
* Usuario asignado.
* Porcentaje de avance.

Estados:

* Pendiente.
* En proceso.
* Terminado.
* Cancelado.

## Actividades

Dentro de cada proyecto se pueden crear actividades.

Ejemplos:

* Instalación eléctrica.
* Pintura.
* Colocación de piso.
* Reparación de tubería.
* Entrega de materiales.

Cada actividad incluye:

* Nombre.
* Descripción.
* Fecha límite.
* Estado.
* Evidencias requeridas.

Estados:

* Pendiente.
* En proceso.
* En revisión.
* Aprobada.
* Rechazada.

## Evidencias

El usuario puede subir:

* Fotografías.
* Videos.
* PDF.
* Facturas.
* Comprobantes.
* Documentos.

Cada evidencia debe guardar:

* Proyecto.
* Actividad.
* Archivo.
* Descripción.
* Fecha de carga.
* Usuario que la subió.
* Estado.
* Comentario del administrador.

Estados:

* Borrador.
* Enviada.
* Aprobada.
* Rechazada.

## Facturas

Las facturas pueden manejarse como un tipo especial de evidencia.

Datos:

* Número de factura.
* Fecha.
* Concepto.
* Total.
* Archivo PDF.
* Archivo XML, cuando aplique.
* Proyecto relacionado.
* Estado.

## Reportes

El administrador puede generar:

* Reporte de evidencias por proyecto.
* Reporte fotográfico.
* Lista de facturas.
* Actividades pendientes.
* Evidencias rechazadas.
* Avance general del proyecto.

---

# 4. Pantallas del administrador

## Dashboard

Debe mostrar:

* Proyectos activos.
* Evidencias pendientes de revisión.
* Actividades vencidas.
* Facturas cargadas.
* Últimas evidencias recibidas.

## Lista de proyectos

Información:

* Nombre.
* Usuario asignado.
* Fecha.
* Estado.
* Avance.

Acciones:

* Crear proyecto.
* Editar.
* Abrir.
* Cerrar.
* Eliminar o archivar.

## Crear proyecto

Campos:

* Nombre.
* Descripción.
* Dirección.
* Fecha de inicio.
* Fecha final.
* Usuario asignado.

## Detalle del proyecto

Pestañas:

* Resumen.
* Actividades.
* Evidencias.
* Facturas.
* Reportes.

## Revisión de evidencia

Debe mostrar:

* Fotografía o documento.
* Usuario.
* Fecha.
* Proyecto.
* Actividad.
* Descripción.

Acciones:

* Aprobar.
* Rechazar.
* Escribir comentario.
* Descargar.

## Usuarios

El administrador puede:

* Crear usuario.
* Editar usuario.
* Activar o desactivar.
* Asignar proyectos.

---

# 5. Pantallas del usuario

## Inicio

Debe mostrar:

* Proyectos asignados.
* Actividades pendientes.
* Evidencias rechazadas.
* Próximas fechas límite.

## Mis proyectos

Lista de proyectos asignados con:

* Nombre.
* Dirección.
* Estado.
* Avance.

## Detalle del proyecto

Debe mostrar:

* Información general.
* Actividades.
* Evidencias enviadas.
* Facturas.
* Comentarios del administrador.

## Detalle de actividad

Debe permitir:

* Cambiar actividad a “En proceso”.
* Tomar fotografías.
* Seleccionar archivos.
* Escribir una descripción.
* Guardar como borrador.
* Enviar para revisión.

## Subir evidencia

Campos:

* Proyecto.
* Actividad.
* Tipo de evidencia.
* Fotografía o archivo.
* Descripción.
* Fecha.
* Ubicación opcional.

Botones:

* Guardar borrador.
* Enviar evidencia.

## Notificaciones

Ejemplos:

* Evidencia aprobada.
* Evidencia rechazada.
* Nueva actividad asignada.
* Proyecto actualizado.
* Actividad próxima a vencer.

---

# 6. Navegación

## Administrador

```text
Inicio
Proyectos
Evidencias
Facturas
Usuarios
Reportes
Configuración
```

## Usuario

```text
Inicio
Mis proyectos
Mis actividades
Subir evidencia
Notificaciones
Perfil
```

En móvil, el botón **Subir evidencia** debe estar visible en la parte inferior.

---

# 7. Arquitectura técnica simple

```text
Aplicación web o móvil
        |
        v
Backend / API
        |
        +-- Usuarios
        +-- Proyectos
        +-- Actividades
        +-- Evidencias
        +-- Facturas
        +-- Reportes
        |
        +-- Base de datos PostgreSQL
        +-- Almacenamiento de archivos
```

## Tecnologías recomendadas

### Aplicación

Para tener web y móvil con menor complejidad:

* React Native con Expo para móvil.
* Next.js para el panel administrador.

Una opción todavía más simple para el MVP:

* Una sola aplicación web responsive con Next.js.
* Puede abrirse desde computadora o celular.
* Después se desarrolla una aplicación móvil si realmente hace falta.

### Backend

* NestJS.
* TypeScript.
* Prisma.
* PostgreSQL.

### Archivos

* Amazon S3.
* Cloudflare R2.
* Azure Blob Storage.

Las fotografías y facturas no deben guardarse directamente dentro de PostgreSQL.

---

# 8. Modelo de base de datos simplificado

## users

```text
id
name
email
password_hash
role
status
created_at
updated_at
```

Valores de `role`:

```text
admin
user
```

## projects

```text
id
name
description
address
start_date
end_date
status
progress_percentage
created_by
created_at
updated_at
```

## project_users

Permite asignar usuarios a proyectos.

```text
id
project_id
user_id
created_at
```

## activities

```text
id
project_id
name
description
due_date
status
created_at
updated_at
```

## evidences

```text
id
project_id
activity_id
user_id
type
title
description
status
admin_comment
submitted_at
reviewed_at
reviewed_by
created_at
updated_at
```

## evidence_files

Una evidencia puede contener varias fotografías o documentos.

```text
id
evidence_id
file_name
file_url
file_type
file_size
created_at
```

## invoices

```text
id
project_id
user_id
invoice_number
invoice_date
description
total
status
pdf_file_url
xml_file_url
admin_comment
created_at
updated_at
```

## notifications

```text
id
user_id
title
message
is_read
created_at
```

## audit_logs

```text
id
user_id
action
entity_type
entity_id
created_at
```

---

# 9. Relaciones

```text
Usuario
 └── Proyectos asignados

Proyecto
 ├── Usuarios
 ├── Actividades
 ├── Evidencias
 └── Facturas

Actividad
 └── Evidencias

Evidencia
 └── Archivos
```

---

# 10. Reglas principales

* El usuario solo ve proyectos que tiene asignados.
* El administrador ve todos los proyectos.
* El usuario puede editar una evidencia mientras sea borrador.
* Una evidencia enviada ya no puede modificarse.
* Cuando una evidencia es rechazada, el usuario puede corregirla.
* Solo el administrador puede aprobar o rechazar.
* Las evidencias no deben eliminarse después de ser revisadas.
* El sistema debe registrar quién subió y quién revisó cada evidencia.
* Un proyecto terminado puede quedar en modo de solo lectura.

---

# 11. MVP recomendado

La primera versión debería incluir solamente:

1. Inicio de sesión.
2. Dos roles: administrador y usuario.
3. Creación de proyectos.
4. Asignación de usuarios.
5. Actividades.
6. Carga de fotos y documentos.
7. Carga de facturas.
8. Aprobación y rechazo.
9. Comentarios.
10. Reporte básico por proyecto.

No incluir inicialmente:

* Pagos.
* Clientes externos.
* Firma digital.
* Inteligencia artificial.
* Chat.
* GPS obligatorio.
* Trabajo sin conexión.
* Integraciones con ERP.
* Diagramas de Gantt.

Esas funciones pueden agregarse después de comprobar que las personas realmente usan el sistema, extraordinario concepto que suele olvidarse durante el diseño de software.

---

# 12. Estructura recomendada del producto

## Versión inicial

Una aplicación web responsive:

```text
Administrador desde computadora
Usuario desde celular
         |
         v
Misma aplicación web
         |
         v
API + PostgreSQL + almacenamiento
```

Esto reduce:

* Tiempo de desarrollo.
* Costo.
* Mantenimiento.
* Errores.
* Necesidad de publicar aplicaciones en tiendas.

Cuando el sistema ya tenga uso constante, se puede crear una aplicación móvil específica para capturar fotografías y evidencias.
