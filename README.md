# Proyecto.GS — Gestión logística de almacén

Proyecto final del CFGS de Desarrollo de Aplicaciones Multiplataforma (2022), hecho durante la FCT.

Sistema para gestionar un almacén logístico que trabaja para varias empresas cliente. Tiene dos aplicaciones de escritorio que comparten una misma capa de negocio y base de datos:

- **Portal de cliente** (`FCT.Cliente.UI`): cada empresa entra con su usuario, consulta sus referencias, crea pedidos y avisos de recepción y sigue su estado.
- **Gestión de almacén** (`FCT.GestionICP.UI`): recepción y ubicación de mercancía, gestión de palets, picking, revisión de pedidos e incidencias.

## Tecnologías

- C# · .NET Framework 4.7.2 · Windows Forms con DevExpress
- Entity Framework 6
- SQL Server: vistas y procedimientos almacenados (`SQL/`), incluido el envío de correos de recepción y la generación de etiquetas

## Estructura

| Carpeta | Contenido |
|---|---|
| `FCT/` | Solución de Visual Studio: `FCT.Negocio` (modelo y acceso a datos) y las dos interfaces |
| `SQL/` | Script de la base de datos, vistas y procedimientos almacenados |
| `Recursos/` | Iconos, imágenes y datos de prueba |

## Cómo probarlo

1. Ejecuta `SQL/SCRIPT_BASE.sql` y después el resto de scripts en una instancia local de SQL Server Express (`.\SQLEXPRESS`, base de datos `HERMES`).
2. Abre la solución de `FCT/` en Visual Studio. Hace falta DevExpress 21.2.
3. Arranca `FCT.Cliente.UI` o `FCT.GestionICP.UI`.

Los datos de ejemplo (empresas, referencias y pedidos) son ficticios.
