# 🌎 EcoNorte - Aplicación Móvil Multiplataforma

## 📱 Descripción General

La **aplicación móvil de EcoNorte** forma parte del ecosistema digital del proyecto **EcoNorte**, cuyo propósito es promover la gestión sostenible de recursos ambientales y energéticos mediante herramientas tecnológicas accesibles.

Esta versión móvil está desarrollada con **Blazor Multiplataforma**, permitiendo una experiencia fluida y unificada en **Android, iOS y escritorio**, con una arquitectura basada en **.NET MAUI** y comunicación directa con el **servicio backend en .NET Core** compartido con la aplicación web progresiva.

La app permite a los usuarios consultar información ambiental, visualizar métricas capturadas por el sistema IoT, y acceder a reportes generados desde la plataforma EcoNorte.

---

## 🚀 Características Principales

- 📊 **Visualización de datos ambientales:** Lectura de métricas recolectadas por los módulos IoT (sensores conectados al sistema).
- 🔄 **Sincronización en tiempo real:** Conexión directa con el backend mediante API REST desarrollada en **.NET Core**.
- 👤 **Autenticación de usuarios:** Inicio de sesión y gestión de credenciales seguras con soporte para múltiples roles.
- 💾 **Persistencia local:** Almacenamiento temporal de datos para acceso sin conexión.
- 🧭 **Interfaz responsiva:** UI adaptada a dispositivos móviles y de escritorio mediante componentes de Blazor.
- 🌐 **Integración con otros módulos:** Compatible con la app web progresiva y el sistema IoT de EcoNorte.


---

## 🛠️ Tecnologías Utilizadas

| Categoría | Tecnología / Herramienta |
|------------|--------------------------|
| Lenguaje de programación | C# (.NET 8 / .NET Core) |
| Framework UI | Blazor Multiplataforma (MAUI / Hybrid) |
| Backend compartido | ASP.NET Core REST API |
| Base de datos | SQL Server Express |
| Control de versiones | Git + GitHub |
| Comunicación cliente-servidor | JSON / HTTP REST |
| Entorno de desarrollo | Visual Studio 2022 / VS Code |

---

## 🔗 Conexión con el Backend

La aplicación móvil consume el mismo servicio **backend .NET Core** que la app web progresiva.  
Para conectar la app, actualiza el archivo de configuración con la URL del servidor:

```json
{
  "ApiBaseUrl": "https://api.econorte.net/api/"
}



