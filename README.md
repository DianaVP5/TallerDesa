# BiblioTech Android

Proyecto Android Java para gestion de biblioteca con conexion JDBC a MariaDB/Wampserver.

## Requisitos en esta laptop

- Android Studio con SDK configurado en `C:\Users\CALE 26\AppData\Local\Android\Sdk`.
- JDK 17 o el JDK incluido con Android Studio.
- Wampserver instalado en `C:\wamp64`.
- MariaDB escuchando en el puerto `3307`.
- Base de datos `bibliotech`.
- Usuario MariaDB `appmovil` sin contrasena, con permisos sobre `bibliotech`.

## Conexion usada por la app

La conexion esta en `app/src/main/java/DAO/ConexionBD.java`:

```text
jdbc:mysql://192.168.1.5:3307/bibliotech
usuario: appmovil
contrasena: vacia
```

Si cambia la IP del Wi-Fi de la laptop, actualiza esa IP en `ConexionBD.java`.
Para ver la IP actual en Windows:

```powershell
ipconfig
```

## Compilar

Desde esta carpeta:

```powershell
.\gradlew.bat :app:assembleDebug --stacktrace
```

APK generado:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Ejecutar

1. Abrir Wampserver y asegurarse de que MariaDB este activo.
2. Abrir el proyecto en Android Studio.
3. Conectar un celular o iniciar un emulador.
4. Ejecutar la configuracion `app`, o instalar por terminal:

```powershell
.\gradlew.bat :app:installDebug
```

Si se usa celular fisico, debe estar en la misma red Wi-Fi que la laptop y el firewall debe permitir conexiones entrantes al puerto `3307`.
