# 📱 Lavadero Sepúlveda - Aplicación Android

Aplicación móvil nativa para Android del Sistema Integral de Reservas del Lavadero Sepúlveda, que permite a los clientes gestionar sus citas de lavado de vehículos desde sus dispositivos móviles de forma rápida y sencilla.

## 📋 Descripción de la Aplicación

Esta aplicación Android forma parte del ecosistema digital del Lavadero Sepúlveda, proporcionando una interfaz móvil optimizada para que los clientes puedan realizar reservas, consultar servicios y gestionar sus citas desde cualquier lugar y en cualquier momento.

### 🎯 Objetivos
- Facilitar el acceso móvil al sistema de reservas
- Optimizar la experiencia del usuario en dispositivos Android
- Integrar completamente con la API REST del sistema central
- Proporcionar una interfaz intuitiva y moderna

## 🏗️ Arquitectura de la Aplicación

```
┌─────────────────────────────────┐
│        INTERFAZ USUARIO         │
│   Activities + Fragments        │
└─────────────┬───────────────────┘
              │
┌─────────────▼───────────────────┐
│       CAPA DE LÓGICA            │
│   Services + Utils + Models     │
└─────────────┬───────────────────┘
              │
┌─────────────▼───────────────────┐
│       CAPA DE DATOS             │
│    Retrofit + SharedPrefs       │
└─────────────┬───────────────────┘
              │
┌─────────────▼───────────────────┐
│         API REST                │
│    Spring Boot Backend          │
└─────────────────────────────────┘
```

## 🛠️ Tecnologías Utilizadas

### Desarrollo Android
- **Android Studio** - IDE oficial de desarrollo
- **Java 8+** - Lenguaje de programación principal
- **Android SDK 24+** - Soporte para Android 7.0 y superiores
- **Material Design 3** - Componentes UI modernos

### Comunicación con Backend
- **Retrofit 2** - Cliente HTTP para API REST
- **Gson** - Serialización/deserialización JSON
- **OkHttp** - Cliente HTTP robusto con logging

### Almacenamiento Local
- **SharedPreferences** - Configuración y datos de usuario
- **SQLite** (opcional) - Cache local de datos

### UI/UX
- **RecyclerView** - Listas eficientes y optimizadas
- **ViewBinding** - Binding seguro de vistas
- **ConstraintLayout** - Layouts flexibles y responsivos
- **CardView** - Componentes de tarjeta Material

### Utilidades
- **Glide** - Carga y gestión de imágenes
- **DatePicker/TimePicker** - Selección de fechas y horas
- **ProgressBar** - Indicadores de carga
- **Snackbar/Toast** - Notificaciones al usuario

## 🚀 Funcionalidades Principales

### 📅 Gestión de Citas
- ✅ **Formulario de nueva reserva** con validación completa
- ✅ **Selección de fecha y hora** mediante pickers nativos
- ✅ **Clasificación automática de vehículos** integrada
- ✅ **Consulta de disponibilidad** en tiempo real
- ✅ **Confirmación de reserva** con feedback visual
- ✅ **Historial de citas** del usuario

### 🚗 Clasificación Inteligente de Vehículos
- ✅ **Detección automática** por modelo de vehículo
- ✅ **Categorías soportadas:**
  - Turismo (Sedán/Ranchera)
  - Monovolumen
  - Todoterreno (Grande/Pequeño)
  - Furgonetas (por tamaño)
- ✅ **Toggle inteligente** para diferenciación de tipos
- ✅ **Feedback visual** durante la clasificación

### 🛍️ Catálogo de Servicios
- ✅ **Visualización completa** de productos y servicios
- ✅ **Detalles de servicios** con descripciones
- ✅ **Sistema de precios** actualizado
- ✅ **Filtros por tipo** de vehículo
- ✅ **Galería de imágenes** del trabajo realizado

### 📱 Funciones Móviles Nativas
- ✅ **Interfaz optimizada** para pantallas táctiles
- ✅ **Navegación intuitiva** con Bottom Navigation
- ✅ **Notificaciones push** (preparado para implementar)
- ✅ **Modo offline** para consultar datos guardados
- ✅ **Validación de formularios** en tiempo real
- ✅ **Manejo de errores** con mensajes claros

## 📱 Pantallas de la Aplicación

### 🏠 MainActivity 
- **Bottom Navigation** con navegación entre fragmentos
- **ViewPager2** para transición suave entre pantallas
- **ViewModel** para gestión de estado compartido
- Integración de `FragmentoListaCitas` y `FragmentoNuevaCita`

### 📝 FragmentoNuevaCita (Nueva Reserva)
- Formulario completo de reserva con validación
- Campos de datos del cliente optimizados
- Selección de vehículo con clasificación automática
- Picker de fecha y hora integrados
- Selección de tipo de lavado (`TipoLavado`)
- Confirmación con `DialogoConfirmacion`

### 📋 FragmentoListaCitas (Mis Citas)
- RecyclerView con `CitasAdapter` optimizado
- Lista de citas con `item_cita.xml` personalizado
- Integración con Room Database (`CitaDao`)
- Sincronización con API mediante `CitaRepository`
- Gestión de estados de carga y error

## 🔧 Instalación y Configuración

### Prerrequisitos
- **Android Studio** 4.2 o superior
- **JDK 8** o superior
- **Android SDK** con nivel de API 24+
- **Dispositivo Android** 7.0+ o emulador

### Configuración del Proyecto

#### 1. Clonar el Repositorio
```bash
git clone [URL_DEL_REPOSITORIO]
cd lavadero-sepulveda/android-app
```

#### 2. Abrir en Android Studio
1. Abrir Android Studio
2. File → Open → Seleccionar carpeta `android-app`
3. Esperar sincronización de Gradle

#### 3. Configurar API Endpoint
Editar `app/src/main/java/com/lavaderosepulveda/config/ApiConfig.java`:

```java
public class ApiConfig {
    // Para desarrollo local
    public static final String BASE_URL = "http://10.0.2.2:8080/api/";
    
    // Para producción
    // public static final String BASE_URL = "https://tu-dominio.com/api/";
    
    // Timeout configuraciones
    public static final int CONNECT_TIMEOUT = 30;
    public static final int READ_TIMEOUT = 30;
}
```

#### 4. Configurar Permisos
El archivo `AndroidManifest.xml` ya incluye:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### Build y Ejecución

#### Modo Debug
```bash
./gradlew assembleDebug
# O desde Android Studio: Build → Make Project
```

#### Modo Release
```bash
./gradlew assembleRelease
# O desde Android Studio: Build → Generate Signed Bundle/APK
```

## 🔌 Integración con API

### Configuración de Retrofit

```java
public class ApiClient {
    private static Retrofit retrofit = null;
    
    public static Retrofit getClient() {
        if (retrofit == null) {
            OkHttpClient client = new OkHttpClient.Builder()
                .connectTimeout(ApiConfig.CONNECT_TIMEOUT, TimeUnit.SECONDS)
                .readTimeout(ApiConfig.READ_TIMEOUT, TimeUnit.SECONDS)
                .addInterceptor(new HttpLoggingInterceptor().setLevel(
                    HttpLoggingInterceptor.Level.BODY))
                .build();
                
            retrofit = new Retrofit.Builder()
                .baseUrl(ApiConfig.BASE_URL)
                .addConverterFactory(GsonConverterFactory.create())
                .client(client)
                .build();
        }
        return retrofit;
    }
}
```

### Servicios API Implementados

#### CitaService
```java
public interface CitaService {
    @GET("citas/horarios-disponibles")
    Call<List<String>> getHorariosDisponibles(@Query("fecha") String fecha);
    
    @POST("citas")
    Call<CitaResponse> crearCita(@Body CitaRequest cita);
    
    @GET("citas/verificar-disponibilidad")
    Call<Boolean> verificarDisponibilidad(@Query("fecha") String fecha, 
                                         @Query("hora") String hora);
}
```

#### VehicleService
```java
public interface VehicleService {
    @POST("vehicle/classify")
    Call<VehicleClassificationResponse> classifyVehicle(@Query("model") String model);
}
```

#### ProductosService
```java
public interface ProductosService {
    @GET("productos")
    Call<List<Producto>> getProductos();
    
    @GET("tarifas")
    Call<List<Tarifa>> getTarifas();
}
```

## 📁 Estructura del Proyecto Android

```
android-app/
├── app/
│   ├── src/main/
│   │   ├── java/com/lavaderosepulveda/
│   │   │   ├── activities/
│   │   │   │   ├── MainActivity.java
│   │   │   │   ├── BookingActivity.java
│   │   │   │   ├── AppointmentsActivity.java
│   │   │   │   ├── ServicesActivity.java
│   │   │   │   ├── GalleryActivity.java
│   │   │   │   └── SettingsActivity.java
│   │   │   ├── adapters/
│   │   │   │   ├── AppointmentsAdapter.java
│   │   │   │   ├── ServicesAdapter.java
│   │   │   │   └── GalleryAdapter.java
│   │   │   ├── models/
│   │   │   │   ├── Cita.java
│   │   │   │   ├── Producto.java
│   │   │   │   ├── Tarifa.java
│   │   │   │   └── VehicleClassification.java
│   │   │   ├── services/
│   │   │   │   ├── CitaService.java
│   │   │   │   ├── VehicleService.java
│   │   │   │   └── ProductosService.java
│   │   │   ├── config/
│   │   │   │   ├── ApiClient.java
│   │   │   │   └── ApiConfig.java
│   │   │   ├── utils/
│   │   │   │   ├── DateUtils.java
│   │   │   │   ├── ValidationUtils.java
│   │   │   │   └── NetworkUtils.java
│   │   │   └── fragments/
│   │   │       ├── HomeFragment.java
│   │   │       ├── BookingFragment.java
│   │   │       └── ProfileFragment.java
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   │   ├── activity_main.xml
│   │   │   │   ├── activity_booking.xml
│   │   │   │   ├── fragment_home.xml
│   │   │   │   ├── item_appointment.xml
│   │   │   │   └── item_service.xml
│   │   │   ├── values/
│   │   │   │   ├── colors.xml
│   │   │   │   ├── strings.xml
│   │   │   │   ├── styles.xml
│   │   │   │   └── dimens.xml
│   │   │   ├── drawable/
│   │   │   ├── mipmap/
│   │   │   └── menu/
│   │   └── AndroidManifest.xml
│   ├── build.gradle (Module)
│   └── proguard-rules.pro
├── build.gradle (Project)
├── gradle.properties
└── settings.gradle
```

## 🎨 Diseño y UI/UX

### Paleta de Colores
```xml
<!-- colors.xml -->
<color name="primary_blue">#0099FF</color>
<color name="primary_blue_dark">#0077CC</color>
<color name="warning_yellow">#FFC107</color>
<color name="warning_light">#FFF3CD</color>
<color name="warning_text">#856404</color>
<color name="background_light">#F8F9FA</color>
<color name="text_primary">#212529</color>
<color name="text_secondary">#6C757D</color>
```

### Componentes UI Principales

#### Cards de Servicios
- **Material CardView** con elevación
- **Imágenes** optimizadas con Glide
- **Typography** consistente con Material Design
- **Botones de acción** con estados visuales

#### Formularios
- **TextInputLayout** con validación en tiempo real
- **Material DatePicker/TimePicker** nativos
- **Spinners** personalizados para selección
- **FloatingActionButton** para acciones principales

#### Listas y Navegación
- **RecyclerView** con animaciones
- **Bottom Navigation** para navegación principal
- **Toolbar** con acciones contextuales
- **SwipeRefreshLayout** para actualización

## 🧪 Testing y Validación

### Datos de Prueba
Para probar la aplicación, utiliza:

#### Información de Cliente
```
Nombre: Juan Pérez
Email: juan.perez@email.com
Teléfono: 666123456
```

#### Modelos de Vehículos para Clasificación
```
- "Volkswagen Golf" → Turismo (Toggle Sedán/Ranchera)
- "Toyota CHR" → Todoterreno Pequeño
- "Ford Transit" → Furgoneta Grande
- "Citroën C4 Picasso" → Monovolumen
```

#### Servicios Disponibles
- **Lavado Completo** - Exterior + Interior + Encerado
- **Lavado Exterior** - Solo exterior del vehículo
- **Lavado Interior** - Solo interior del vehículo
- **Encerado** - Protección y brillo

### Casos de Prueba

#### 📱 Funcionalidad Principal
1. **Abrir aplicación** → Verificar carga correcta del dashboard
2. **Nueva reserva** → Completar formulario y enviar
3. **Clasificación de vehículo** → Probar con diferentes modelos
4. **Consulta de horarios** → Verificar disponibilidad en tiempo real
5. **Visualizar servicios** → Navegar por el catálogo

#### 🔧 Casos Edge
1. **Sin conexión** → Verificar manejo offline
2. **Horario no disponible** → Comprobar validación
3. **Datos inválidos** → Probar validaciones de formulario
4. **Error de servidor** → Verificar manejo de errores

#### 📲 Responsive Design
1. **Diferentes tamaños** → Probar en tablets y phones
2. **Orientación** → Verificar portrait y landscape
3. **Densidades** → Probar en diferentes DPI

## 📊 Rendimiento y Optimización

### Optimizaciones Implementadas

#### Gestión de Memoria
- **ViewBinding** para prevenir memory leaks
- **Glide** con cache inteligente de imágenes
- **Lazy loading** en RecyclerViews
- **Lifecycle-aware components**

#### Rendimiento de Red
- **Retry policies** configurables
- **Timeout** optimizados (30s connect, 30s read)
- **Compression** automática con OkHttp
- **Cache** local con SharedPreferences

#### Experiencia de Usuario
- **Feedback inmediato** en todas las acciones
- **Loading states** para operaciones asíncronas
- **Error handling** con mensajes descriptivos
- **Offline support** para funciones básicas

## 🔒 Seguridad

### Medidas Implementadas
- **HTTPS** obligatorio para todas las comunicaciones
- **Validación** de datos en cliente y servidor
- **Certificate pinning** (preparado para implementar)
- **ProGuard** para ofuscación en release

### Configuración de Red
```xml
<!-- network_security_config.xml -->
<network-security-config>
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">tu-dominio.com</domain>
    </domain-config>
</network-security-config>
```

## 🚀 Estado del Proyecto

### Desarrollo Actual
La aplicación se encuentra actualmente en **fase de desarrollo** como parte del proyecto integrado académico.

#### Estado de Implementación
- ✅ **Funcionalidades principales** - Completamente implementadas
- ✅ **Integración con API** - Funcional y probada
- ✅ **UI/UX** - Diseño Material Design implementado
- ✅ **Testing local** - Probado en emulador y dispositivos de desarrollo
- 🔄 **Distribución** - Pendiente de configuración para release

### Preparación para Release (Pendiente)

#### Pasos Planificados para Distribución

**1. Configuración de Signing**
```gradle
// Configuración pendiente en app/build.gradle
android {
    signingConfigs {
        release {
            // Keystore pendiente de creación
        }
    }
}
```

**2. Optimización de Build**
```gradle
buildTypes {
    release {
        // Configuración de release pendiente
        minifyEnabled true
        shrinkResources true
        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt')
    }
}
```

**3. Opciones de Distribución Consideradas**
- **Google Play Store** - Para distribución pública (futuro)
- **APK directo** - Para testing y demostración académica
- **Firebase App Distribution** - Para testing con grupo cerrado

## 📈 Roadmap y Mejoras Futuras

### Próximas Características
- [ ] **Notificaciones Push** - Recordatorios de citas
- [ ] **Geolocalización** - Mapa del lavadero
- [ ] **Pagos online** - Integración con pasarelas
- [ ] **Chat en vivo** - Soporte al cliente
- [ ] **Valoraciones** - Sistema de reviews
- [ ] **Programa de fidelidad** - Puntos y descuentos
- [ ] **Modo oscuro** - Tema dark/light
- [ ] **Idiomas múltiples** - Internacionalización
- [ ] **Widgets** - Acceso rápido desde home
- [ ] **Wear OS** - Extensión para smartwatches

### Mejoras Técnicas
- [ ] **Coroutines Flow** - Programación reactiva avanzada
- [ ] **Jetpack Compose** - UI moderna y declarativa
- [ ] **Room Database** - Cache local robusto
- [ ] **WorkManager** - Tareas en background
- [ ] **Architecture Components** - MVVM + LiveData
- [ ] **Dependency Injection** - Dagger/Hilt
- [ ] **Testing automatizado** - Unit + UI tests
- [ ] **CI/CD Pipeline** - Automatización de builds

## 👨‍💻 Desarrollo

### Equipo de Desarrollo
**ANTONIO JESUS MARTINEZ DIAZ**
- Desarrollador Full-Stack
- Proyecto Integrado - DAM IES. GRAN CAPITAN

### Contribución
Este proyecto forma parte de un trabajo académico integrado. Las sugerencias para mejoras son bienvenidas a través de:
- Issues en el repositorio
- Pull requests con mejoras
- Feedback de usuarios y testing

### Bibliotecas de Terceros
- **Retrofit** - Apache 2.0 License
- **Gson** - Apache 2.0 License
- **Glide** - BSD License
- **Material Components** - Apache 2.0 License

## 🙏 Agradecimientos

- **Equipo docente** del IES Gran Capitán
- **Comunidad Android** y Stack Overflow
- **Material Design Team** por las guías de diseño
- **Square Inc.** por las bibliotecas Retrofit y OkHttp
- **Google** por Android SDK y herramientas de desarrollo

---

### 📱 Sobre esta Aplicación

La aplicación Android del Lavadero Sepúlveda representa la convergencia entre **tecnología móvil moderna** y **necesidades comerciales reales**, ofreciendo una solución completa que mejora tanto la experiencia del cliente como la eficiencia operacional del negocio.

**Versión:** 1.0.0  
**Última actualización:** Septiembre 2025  
**Compatibilidad:** Android 7.0+ (API 24+)  
**Tamaño:** ~8 MB (APK optimizado)