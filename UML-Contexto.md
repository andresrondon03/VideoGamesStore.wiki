# 📌 Diagrama de Contexto

```mermaid
flowchart LR

Cliente[Cliente] -->|Consulta catálogo, búsquedas, filtros| Sistema
Sistema -->|Muestra productos, detalles, promociones| Cliente

Administrador[Administrador] -->|Gestiona productos, stock, promociones| Sistema
Sistema -->|Confirmaciones y reportes| Administrador

Sistema -->|Guardar / Consultar / Actualizar datos| BaseDatos[(Base de Datos)]
BaseDatos -->|Datos de productos y promociones| Sistema

Cliente -->|Acceso vía navegador| Navegador[Navegador Web]
Navegador -->|Solicitudes HTTP| Sistema

Sistema -->|Respuestas HTTP| Navegador