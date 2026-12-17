# ShuttwareApp

Aplicación Android cliente para el sistema **Shuttware**, orientada a clientes de un estudio fotográfico. Permite gestionar sesiones de fotos, visualizar previews, solicitar huecos disponibles y recibir notificaciones.

Desarrollada con **Jetpack Compose** y arquitectura moderna de Android (ViewModel + Navigation).

## Funcionalidades

- **Autenticación**: Inicio de sesión y registro de usuarios.
- **Idiomas**: Soporte para español (ES) y gallego (GL), con cambio dinámico.
- **Mis Sesiones**: Listado de sesiones de fotos con filtros por estado y rango de fechas.
- **Previews**: Visualización de las previews asociadas a cada sesión.
- **Huecos**: Consulta y solicitud de huecos libres para nuevas sesiones.
- **Perfil**: Visualización y edición de datos personales y cambio de contraseña.
- **Notificaciones**: Alertas en segundo plano (cada 15 minutos) sobre nuevos huecos disponibles y nuevas previews subidas.
- **Interfaz**: Diseño moderno con Material 3 y gradientes personalizados.

## Tecnologías utilizadas

- **Kotlin**
- **Jetpack Compose** + Material 3
- **Navigation Compose**
- **ViewModel** + LiveData/State
- **Retrofit** + Gson + OkHttp (comunicación con la API)
- **Coil** (carga de imágenes)
- **WorkManager** (tareas en segundo plano para notificaciones)
- **AndroidX** (Core, Lifecycle, etc.)

## Requisitos

- Android Studio (recomendado Arctic Fox o superior)
- Min SDK: 24 (Android 7.0)
- Target SDK: 35+
- API backend de Shuttware disponible (configurar la `BASE_URL` en `Red.kt`)

## Configuración

1. Clona el repositorio:
   ```bash
   git clone https://github.com/MFAitor/ShuttwareApp.git
   ```
2. Abre el proyecto en Android Studio.
3. Configura la URL de la API en `app/src/main/java/com/example/shuttwareapp/api/Red.kt`:
   ```kotlin
   private const val BASE_URL = "http://TU_IP:8080/"
   ```
4. Sincroniza Gradle y ejecuta en un dispositivo o emulador.

## Estructura del proyecto

```
app/src/main/java/com/example/shuttwareapp/
├── api/          → Servicios Retrofit y configuración de red
├── components/   → Componentes reutilizables de UI
├── model/        → Modelos de datos (Sesion, Hueco, Preview...)
├── navigation/   → Navegación entre pantallas
├── screens/      → Pantallas principales (Login, Sesiones, Perfil...)
├── ui/theme/     → Tema y colores
├── utils/        → Utilidades (gestión de idioma)
├── viewmodel/    → ViewModels
└── worker/       → Workers de notificaciones
```

## Autor

**Aitor Maceiras Franco**  
Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM)

---

*Proyecto desarrollado como parte de la formación en desarrollo Android con Kotlin y Compose.*
