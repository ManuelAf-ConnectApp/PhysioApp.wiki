> Documento de referencia técnica y funcional del repositorio. El proyecto está en **pre-alfa**: no debe utilizarse con datos reales de pacientes hasta completar las pruebas, la revisión de seguridad y la adaptación legal de cada clínica.

## Índice

- [Propósito y alcance](#propósito-y-alcance)
- [Plataformas y principios](#plataformas-y-principios)
- [Flujos funcionales](#flujos-funcionales)
- [Arquitectura](#arquitectura)
- [Modelo de datos](#modelo-de-datos)
- [Seguridad y privacidad](#seguridad-y-privacidad)
- [Puesta en marcha](#puesta-en-marcha)
- [Calidad, pruebas y CI](#calidad-pruebas-y-ci)
- [Distribución](#distribución)
- [Limitaciones y tareas previas al uso clínico](#limitaciones-y-tareas-previas-al-uso-clínico)
- [Guía de contribución](#guía-de-contribución)

## Propósito y alcance

PhysioApp es una aplicación **offline-first** para fisioterapeutas y clínicas. Gestiona, exclusivamente en una tableta, cuentas locales, profesionales, pacientes, informes clínicos y justificantes de pago, con exportación de informes y justificantes a PDF.

No hay backend, sincronización, servicios cloud, analítica, telemetría ni permiso Android `INTERNET`. Un mismo dispositivo puede contener varias cuentas; todos los profesionales ven los pacientes del dispositivo, mientras que cada informe y justificante conserva su autor y solo este puede modificarlo o anularlo.

Los justificantes son documentos internos de pago, **no facturas fiscales**. La adaptación fiscal, el texto de consentimiento y las obligaciones de protección de datos son responsabilidad de quien implante la aplicación en una clínica.

## Plataformas y principios

| Área | Situación actual |
|---|---|
| Android | Solo tabletas, `minSdk 26`, `targetSdk 36`; no se publica para teléfonos. |
| iPadOS | Solo iPad; objetivo de despliegue 18.2. |
| Diseño | Compose Multiplatform adaptable a vertical, horizontal, Split View y multiventana. |
| Idiomas | Español e inglés en recursos compartidos. |
| Persistencia | SQLite con SQLDelight, cifrada mediante SQLCipher. |

La interfaz dispone de Inicio, Perfil y Ajustes, y de ocho accesos para crear y buscar pacientes, profesionales, informes y justificantes. En horizontal utiliza lista y detalle simultáneos cuando procede; en vertical, el detalle se muestra como pantalla independiente.

## Flujos funcionales

### Acceso y cuenta

1. El registro solicita nombre, apellidos, correo y contraseña. La política exige 12 caracteres o más, mayúscula, minúscula, dígito y símbolo.
2. Tras el registro se muestra una vez un código de recuperación. No se copia al portapapeles ni se puede consultar después.
3. El primer inicio de sesión obliga a completar la ficha profesional: NIF/NIE, colegio y número de colegiado.
4. La recuperación usa correo, código de un solo uso y contraseña nueva; genera un código de recuperación distinto.
5. Cinco intentos fallidos bloquean el acceso durante cinco minutos. La sesión caduca tras cinco minutos sin actividad, incluso tras reiniciar la aplicación.
6. Ajustes permite cambiar la contraseña y regenerar el código de recuperación; cinco contraseñas actuales erróneas también activan el bloqueo.

### Profesionales y pacientes

- Los profesionales se crean, buscan por un único criterio, editan, archivan o restauran. Solo se eliminan definitivamente cuando no tienen cuenta, informes ni justificantes asociados.
- Los pacientes admiten NIF/NIE, pasaporte u otro documento. Se buscan por documento, nombre completo o correo, ignorando mayúsculas y tildes.
- El alta de paciente requiere consentimiento firmado por el paciente o por su representante legal. Las firmas se guardan como historial y se puede obtener una nueva sin perder las anteriores.
- Archivar es la operación ordinaria de retirada; la eliminación física solo se permite si no hay informes ni justificantes relacionados.

### Informes y justificantes

| Elemento | Reglas principales |
|---|---|
| Informe clínico | Código aleatorio `INF-XXXXXXXX`, paciente activo seleccionado con sugerencias y autor igual al profesional de la sesión. Solo el autor puede editar o anular; se guardan las versiones previas y nunca se elimina. |
| Justificante | Numeración anual correlativa sin huecos, por ejemplo `2026-000001`. Guarda emisor, paciente, concepto, importe en céntimos, estado de cobro y forma de pago opcional. Solo el autor modifica el estado o anula; no se edita ni elimina. |
| PDF | Cualquier profesional puede exportar la versión vigente de un informe o justificante. Se advierte antes de compartir o guardar porque el fichero sale de la protección de la app. |
| Copia de seguridad | Crea un fichero `.physiobackup` cifrado con una contraseña no almacenada. La restauración reemplaza toda la información de la tableta después de validar las credenciales y pedir confirmación. |

## Arquitectura

El código compartido usa **Kotlin Multiplatform**, Clean Architecture modular y MVI. La tarea `verifyModuleBoundaries` impide en tiempo de compilación que un módulo declare dependencias entre capas no autorizadas.

```mermaid
graph TD
  APP[":composeApp\nEntradas Android/iOS y composición DI"] --> FEATURE[":feature:*\nPantallas MVI"]
  APP --> DATA[":data:*\nRepositorios"]
  APP --> CORE[":core:*\nInfraestructura"]
  APP --> PRESENTATION[":presentation\nShell y navegación"]
  FEATURE --> DOMAIN[":domain:*\nModelos, contratos y casos de uso"]
  FEATURE --> RES[":commonResources\nRecursos y tema"]
  PRESENTATION --> DOMAIN
  PRESENTATION --> RES
  DATA --> DOMAIN
  DATA --> CORE
```

| Capa o módulo | Responsabilidad |
|---|---|
| `:composeApp` | `MainActivity`, `MainViewController`, composición de Koin y proveedor de la clave de base de datos. Es la única raíz que puede depender de todas las demás capas. |
| `:presentation` | Shell principal, barras, rutas, pila de navegación y bloqueo por inactividad. |
| `:feature:*` | Flujos MVI autocontenidos: splash, login, registro, onboarding, recuperación, inicio, perfil, ajustes, profesionales, pacientes, informes, justificantes y copias. |
| `:domain:*` | Modelos, contratos de repositorio, validación y casos de uso. No depende de infraestructura. |
| `:data:*` | Implementaciones de repositorios para autenticación, profesionales, pacientes, informes, justificantes y copias. |
| `:core:database` | Driver SQLDelight, SQLCipher, esquema, copias y abstracciones de reloj. |
| `:core:crypto` / `:core:storage` | Primitivas criptográficas y KVault sobre Keystore/Keychain. |
| `:core:mvi`, `:core:pdf`, `:core:uitest` | Base MVI, generador PDF común y utilidades de pruebas de interfaz. |
| `:commonResources` | Tema, componentes reutilizables, adaptabilidad, exportación, firma y textos inglés/español. |
| `build-logic` | Plugins de convención y validación de límites modulares. |

Las reglas de dependencias son deliberadamente estrictas: `domain` solo depende de `domain`; `data` puede usar `domain` y `core`; una `feature` puede usar `domain`, recursos, MVI y PDF; `presentation` usa dominio y recursos. Consultar la fuente de verdad en [`ModuleBoundaries.kt`](build-logic/src/main/kotlin/physioapp/convention/ModuleBoundaries.kt).

### Stack

| Área | Tecnología y versión actual |
|---|---|
| Lenguaje y build | Kotlin 2.3.21, Gradle 9.6, Android Gradle Plugin 9.5.0, JDK 21 |
| UI y navegación | Compose Multiplatform 1.11.0, Material 3 1.10.0-alpha05, Navigation3 1.1.1 |
| Estado e inyección | MVI propio y Koin 4.2.1 |
| Datos | SQLDelight 2.3.2 y SQLCipher 4.17.0 |
| Seguridad local | APIs JCA / CommonCrypto-Security y KVault 1.12.0 |
| Calidad | detekt 1.23.8 y Kover 0.9.9 |

Las versiones se definen en [`gradle/libs.versions.toml`](gradle/libs.versions.toml); el wrapper de Gradle se fija en [`gradle/wrapper/gradle-wrapper.properties`](gradle/wrapper/gradle-wrapper.properties).

## Modelo de datos

El esquema v1 está en [`core/database/src/commonMain/sqldelight/`](core/database/src/commonMain/sqldelight/). Emplea UUID de texto, claves foráneas activas y cantidades monetarias en céntimos.

| Tabla | Finalidad |
|---|---|
| `account` | Credenciales locales, bloqueo y vínculo con la ficha profesional. |
| `professional` | Datos profesionales, colegio, número de colegiado y archivado. |
| `patient` | Ficha del paciente y archivado. |
| `patient_signature` | Consentimiento, firmante, imagen PNG y versión del texto. |
| `clinical_report` | Cabecera y estado del informe. |
| `clinical_report_version` | Historial inmutable del contenido de cada informe. |
| `invoice_series` | Último número emitido por año. |
| `invoice` | Justificantes, copias de datos de emisor y paciente, cobro y anulación. |

El snapshot [`1.db`](core/database/src/commonMain/sqldelight/databases/1.db) permite validar futuras migraciones con `./gradlew verifySqlDelightMigration`. Una vez haya una versión distribuida, cualquier modificación del esquema necesitará una migración compatible.

## Seguridad y privacidad

- La base está protegida con SQLCipher y una frase de paso aleatoria de 256 bits. La clave reside en Android Keystore o iOS Keychain; en iOS es `WhenUnlockedThisDeviceOnly`.
- Las contraseñas se normalizan a Unicode NFC y se derivan con PBKDF2-HMAC-SHA256, 600 000 iteraciones y una sal aleatoria de 16 bytes. Las comparaciones son de tiempo constante.
- El código de recuperación tiene 100 bits, se conserva únicamente como hash y es de un solo uso.
- Android desactiva copias del sistema y transferencias de dispositivo; iOS excluye la base de las copias del sistema y protege sus ficheros mientras el dispositivo está bloqueado.
- Las copias de la app usan otra contraseña, PBKDF2-HMAC-SHA512 con 256 000 iteraciones y páginas SQLCipher autenticadas. La contraseña de copia no se conserva.
- Android activa `FLAG_SECURE`; iPad muestra una portada neutra al pasar a segundo plano, grabar o duplicar pantalla. iOS no permite bloquear capturas de pantalla.
- Las firmas PNG permanecen en la base cifrada. Los PDFs se generan temporalmente en el área privada, se eliminan tras su ciclo de exportación y no incorporan contraseña.
- No se escriben logs con información personal o clínica. Los modelos y estados sensibles ocultan esos valores en `toString()`.

La política detallada y el canal de divulgación responsable están en [SECURITY.md](SECURITY.md). No se deben comunicar vulnerabilidades por issues públicos.

## Puesta en marcha

### Requisitos

- Android Studio con el plugin Kotlin Multiplatform para Android.
- Xcode para iPadOS. La primera compilación descarga el paquete Swift `SQLCipher.swift` fijado en `Package.resolved`.
- Un JDK 21: Gradle lo resuelve mediante la toolchain configurada.

No existen claves de API, URLs de backend ni DSN que configurar. La versión de la aplicación procede de `-PreleaseVersionName`, con valor inicial `1.0`.

```sh
git clone https://github.com/ManuelAf-ConnectApp/PhysioApp.git
cd PhysioApp

# Android
./gradlew :composeApp:assembleDebug

# Framework Kotlin/Native para el simulador de iPad en Apple Silicon
./gradlew linkDebugFrameworkIosSimulatorArm64
```

Para ejecutar iPadOS, abrir `iosApp/iosApp.xcodeproj` en Xcode y lanzar el esquema `iosApp` en un simulador de iPad. Una compilación sin firma desde terminal es:

```sh
xcodebuild -project iosApp/iosApp.xcodeproj -scheme iosApp -sdk iphonesimulator \
  -destination "generic/platform=iOS Simulator" ARCHS=arm64 CODE_SIGNING_ALLOWED=NO build
```

## Calidad, pruebas y CI

| Comando | Uso |
|---|---|
| `./gradlew testAndroidHostTest testDebugUnitTest` | Tests unitarios, repositorios, esquema y UI en JVM/Robolectric. |
| `./gradlew iosSimulatorArm64Test` | Tests compartidos y UI en simulador iOS; requiere macOS. |
| `./gradlew :core:database:connectedAndroidDeviceTest` | Cifrado de la base en Android; requiere emulador o dispositivo. |
| `./gradlew verifySqlDelightMigration` | Comprueba el esquema frente a migraciones. |
| `./gradlew build` | Compilación, lint Android, pruebas y límites modulares. |
| `./gradlew detekt` y `./gradlew -p build-logic detekt` | Análisis estático de app y lógica de build. |
| `./gradlew koverHtmlReport` | Informe agregado en `build/reports/kover/html`. |

Las pruebas de UI viven en `commonTest`, terminan en `UiTest` y se ejecutan en ambas plataformas mediante `:core:uitest`. Usan los módulos Koin reales con repositorios falsos y evitan dependencias de idioma a través de recursos de prueba.

GitHub Actions ejecuta en cada push y pull request el build, lint, tests Android, detekt, Kover y la compilación de los targets iOS. La definición está en [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Distribución

Una etiqueta con formato `vX.Y.Z` inicia el pipeline de release. La versión y el código de versión se derivan de la etiqueta.

| Plataforma | Salida | Secretos necesarios |
|---|---|---|
| Android | AAB firmado publicado en GitHub Release | `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` |
| iOS | Archivo `.ipa` preparado para TestFlight y publicado en GitHub Release | `IOS_CERTIFICATE_BASE64`, `IOS_CERTIFICATE_PASSWORD`, `IOS_PROVISIONING_PROFILE_BASE64`, `IOS_TEAM_ID` |

Los secretos se validan antes de compilar. Nunca se deben incluir en archivos Gradle, código fuente o documentación versionada.

## Limitaciones y tareas previas al uso clínico

Antes de implantar la app, la clínica debe:

1. Sustituir el consentimiento de ejemplo por el texto aprobado para esa clínica y actualizar su versión.
2. Revisar si el justificante interno encaja en la operativa fiscal; si no, adaptar la solución o emitir facturas por otro medio.
3. Configurar identificadores, equipo y certificados de distribución propios.
4. Acordar dónde se guardan las copias cifradas y cómo se custodian sus contraseñas.
5. Completar pruebas manuales en tabletas Android e iPad: autenticación, caducidad, firma, PDF, accesibilidad, copias y restauración en otro dispositivo.

También hay límites conocidos: el teclado en pantalla no cuenta como actividad para el bloqueo; el bloqueo puede descartar formularios sin guardar; el PDF utiliza Helvetica estándar y puede degradar caracteres ajenos al alfabeto latino occidental; las copias son manuales y una restauración reemplaza toda la información; iOS no puede impedir una captura de pantalla manual.

El plan con las decisiones D1–D21, fases y pendientes está en [`docs/00-auditoria-y-plan.md`](docs/00-auditoria-y-plan.md).

## Guía de contribución

Antes de proponer cambios, leer [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) y [SECURITY.md](SECURITY.md). Las reglas esenciales son:

- Mantener el modo offline: no añadir red, cloud, telemetría, analítica ni logs de datos personales o clínicos.
- Conservar secretos en Keystore/Keychain y datos persistentes en `PhysioDatabase` cifrada.
- No debilitar la criptografía, autenticación, política de contraseñas o respuestas uniformes sin una decisión revisada.
- Incluir pruebas para cada cambio de comportamiento, preferiblemente en `commonTest`.
- Respetar los límites de módulos y no silenciar nuevos hallazgos mediante baselines de detekt.
- Mantener sincronizados `README.md`, `README.es.md`, este Wiki, el plan y `CHANGELOG.md` cuando un cambio los afecte.

El proyecto se publica bajo [Apache License 2.0](LICENSE). Las atribuciones y las licencias de terceros están en [NOTICE](NOTICE) y [`docs/licencias-terceros.md`](docs/licencias-terceros.md).
