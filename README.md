# TuRefri

Aplicación móvil nativa para Android desarrollada en **Kotlin** que permite explorar recetas desde la API de **Spoonacular**, guardarlas en favoritos de forma local con **SQLite**, recibir notificaciones al guardar favoritos e iniciar sesión mediante base de datos local o **Firebase Authentication**.

## Funcionalidades

- **Autenticación:**
  - Registro e inicio de sesión local almacenado en **SQLite**.
  - Inicio de sesión con **Google** y **Microsoft** mediante **Firebase Authentication**.
  - Persistencia de sesión activa con Firebase y cierre de sesión desde el menú superior.
- **Sensor de luz ambiental:**
  - La pantalla de inicio de sesión (`MainActivity`) lee el sensor de luz (`Sensor.TYPE_LIGHT`) para alternar automáticamente entre modo claro y modo oscuro según la iluminación ambiental.
- **Consumo de API externa (Spoonacular):**
  - Carga recetas por categoría (*pasta*, *tacos*) y recetas aleatorias utilizando **Retrofit 2**, **Gson** y **Glide** para imágenes.
- **Favoritos locales y notificaciones:**
  - Guardado, consulta y eliminación de recetas favoritas en **SQLite** (`FavoritesActivity`).
  - Envío de notificación local al agregar una receta a favoritos (con `NotificationChannel` para Android 8+ y solicitud de permiso `POST_NOTIFICATIONS` en Android 13+).

## Tecnologías utilizadas

- **Lenguaje:** Kotlin
- **Plataforma:** Android SDK (`minSdk 24`)
- **Red e imágenes:** Retrofit 2, Gson, Glide
- **Persistencia local:** SQLite (`SQLiteOpenHelper`)
- **Autenticación en la nube:** Firebase Auth, Google Sign-In, Microsoft OAuth Provider
- **Sensores y sistema:** `SensorManager` (`TYPE_LIGHT`), `NotificationCompat`

## Estructura principal

```text
app/src/main/java/com/example/ep2/
├── MainActivity.kt         # Login (SQLite + Google/Microsoft) y sensor de luz
├── RegisterActivity.kt     # Registro de usuarios en SQLite
├── HomeActivity.kt         # Pantalla principal con consultas a Spoonacular API
├── DetailsActivity.kt      # Detalle de receta, botón de favorito y notificaciones
├── FavoritesActivity.kt    # Listado de recetas guardadas en SQLite
├── DataBaseHelper.kt       # Esquema y operaciones SQLite (usuarios y favoritos)
├── model/                  # Modelos Recipe, RecipeResponse y FavoriteRecipe
└── network/                # RetrofitClient y endpoints de SpoonacularApi
```

## Configuración para ejecutar localmente

Por seguridad, este repositorio **no incluye** claves reales de API ni credenciales de Firebase. Antes de compilar:

### 1. API Key de Spoonacular
1. Crea una cuenta gratuita en [Spoonacular API](https://spoonacular.com/food-api) y obtén tu API key.
2. Agrega la siguiente línea a tu archivo `local.properties` en la raíz del proyecto (puedes guiarte con `local.properties.example`):

```properties
SPOONACULAR_API_KEY=tu_api_key_aqui
```

### 2. Configuración de Firebase
1. Crea un proyecto en [Firebase Console](https://console.firebase.google.com/) y registra una app Android con el paquete `com.example.ep2`.
2. Habilita los proveedores de autenticación **Google** y/o **Microsoft** (y agrega tu huella SHA-1 para Google Sign-In).
3. Descarga tu archivo `google-services.json` y colócalo en `app/google-services.json` (puedes consultar la estructura de ejemplo en `app/google-services.json.example`).

### 3. Compilar y ejecutar
Abre el proyecto en **Android Studio**, sincroniza Gradle y ejecútalo en un emulador o dispositivo físico Android (API 24+).

## Mejoras pendientes conocidas

- Consultar el endpoint de detalle (`recipes/{id}/information`) en `DetailsActivity` para mostrar ingredientes y pasos reales en lugar del resumen genérico.
- Agregar cifrado/hash a las contraseñas del registro local en SQLite.
- Incorporar una barra de búsqueda para consultar recetas por ingrediente desde `HomeActivity`.

## Mi participación

Proyecto desarrollado en equipo para Android en el que participé principalmente en la integración y consumo de la API de Spoonacular (Retrofit/Gson) y en la implementación del código de la aplicación en Kotlin.
