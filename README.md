# Sistema MDM - Soluteck

## 📱 Descripción

Sistema de Gestión de Dispositivos Móviles (MDM - Mobile Device Management) diseñado para la administración, monitoreo y control remoto de dispositivos Android empresariales. Este sistema permite gestionar de forma centralizada múltiples dispositivos móviles, aplicando políticas de seguridad y facilitando la distribución de aplicaciones.

## 🚀 Características Principales

- **Gestión Remota**: Control y administración de dispositivos Android desde una consola centralizada
- **Distribución de Aplicaciones**: Instalación y actualización remota de aplicaciones empresariales
- **Políticas de Seguridad**: Aplicación de políticas de seguridad y restricciones en dispositivos gestionados
- **Monitoreo en Tiempo Real**: Supervisión del estado y ubicación de dispositivos
- **Gestión de Perfiles**: Configuración de perfiles de usuario y permisos
- **Bloqueo Remoto**: Capacidad de bloquear o borrar dispositivos de forma remota
- **Inventario de Dispositivos**: Registro y seguimiento de todos los dispositivos administrados
- **Actualizaciones OTA**: Actualización remota de aplicaciones y configuraciones

## 📋 Requisitos del Sistema

### Requisitos del Dispositivo Android
- **Sistema Operativo**: Android 5.0 (Lollipop) o superior
- **Permisos**: Acceso de administrador del dispositivo
- **Conectividad**: Conexión a Internet (WiFi o datos móviles)
- **Almacenamiento**: Mínimo 50 MB de espacio libre

### Requisitos del Servidor
- Servidor con capacidad para alojar el backend MDM
- Base de datos para almacenar información de dispositivos
- Certificados SSL para comunicaciones seguras

## 🔧 Instalación

### Instalación del APK en Dispositivos Android

1. **Descarga del APK**
   ```bash
   # Descargar el archivo APK desde el repositorio
   wget https://github.com/tu-usuario/tu-repo/releases/latest/app-soluteck.apk.apk
   ```

2. **Habilitar Fuentes Desconocidas**
   - Ve a `Configuración > Seguridad`
   - Activa `Fuentes desconocidas` o `Instalar apps desconocidas`

3. **Instalación del APK**
   - Transfiere el archivo `app-soluteck.apk.apk` al dispositivo
   - Abre el archivo y sigue las instrucciones de instalación
   - Otorga los permisos de administrador del dispositivo solicitados

4. **Configuración Inicial**
   - Abre la aplicación Soluteck MDM
   - Ingresa las credenciales proporcionadas por el administrador
   - Completa el proceso de registro del dispositivo

### Instalación mediante ADB (Opcional)

```bash
# Conectar el dispositivo mediante USB y ejecutar:
adb install app-soluteck.apk.apk

# Verificar la instalación:
adb shell pm list packages | grep soluteck
```

## 🔐 Configuración

### Configuración Inicial del Dispositivo

1. **Registro del Dispositivo**
   - URL del servidor MDM
   - Usuario y contraseña corporativa
   - ID del dispositivo (generado automáticamente)

2. **Permisos Necesarios**
   - Administrador del dispositivo
   - Acceso a ubicación
   - Acceso a almacenamiento
   - Acceso a red

3. **Políticas Aplicables**
   - Restricciones de aplicaciones
   - Políticas de contraseña
   - Configuración de red WiFi
   - Restricciones de hardware (cámara, USB, etc.)

## 📱 Uso del Sistema

### Para Administradores

1. **Panel de Control**: Accede al dashboard web para gestionar todos los dispositivos
2. **Agregar Dispositivos**: Genera códigos de activación para nuevos dispositivos
3. **Aplicar Políticas**: Define y aplica políticas de seguridad
4. **Monitorear Estado**: Visualiza el estado en tiempo real de todos los dispositivos
5. **Gestionar Aplicaciones**: Distribuye o elimina aplicaciones de forma remota

### Para Usuarios Finales

1. **Inicio de Sesión**: Usa tus credenciales corporativas
2. **Mantén Activa**: La aplicación debe ejecutarse en segundo plano
3. **Actualizaciones**: Acepta las actualizaciones cuando se soliciten
4. **Soporte**: Contacta al administrador ante cualquier problema

## 🏗️ Arquitectura del Sistema

```
┌─────────────────┐
│   Consola Web   │  (Panel de Administración)
│   Administrador │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Servidor MDM   │  (Backend + API REST)
│    + Base de    │
│      Datos      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  APK Soluteck   │  (Agente en Dispositivos)
│   (Dispositivos │
│    Android)     │
└─────────────────┘
```

## 🔒 Seguridad

- **Comunicación Cifrada**: Todas las comunicaciones utilizan HTTPS/TLS
- **Autenticación**: Sistema de autenticación basado en tokens JWT
- **Permisos Granulares**: Control detallado de permisos por dispositivo
- **Auditoría**: Registro de todas las acciones administrativas
- **Borrado Remoto**: Capacidad de borrar datos corporativos remotamente

## 📊 Funcionalidades Detalladas

### Gestión de Dispositivos
- Inventario completo de dispositivos
- Información de hardware y software
- Estado de batería y almacenamiento
- Historial de actividad

### Gestión de Aplicaciones
- Catálogo de aplicaciones corporativas
- Instalación/desinstalación remota
- Control de versiones
- Actualizaciones automáticas

### Políticas de Seguridad
- Requisitos de contraseña
- Cifrado de datos
- Restricción de aplicaciones
- Control de funciones del dispositivo

### Monitoreo y Reportes
- Dashboard en tiempo real
- Reportes de cumplimiento
- Alertas y notificaciones
- Métricas de uso

## 🛠️ Solución de Problemas

### El APK no se instala
- Verifica que las fuentes desconocidas estén habilitadas
- Asegúrate de tener espacio suficiente en el dispositivo
- Comprueba la compatibilidad de la versión de Android

### El dispositivo no se conecta al servidor
- Verifica la conexión a Internet
- Comprueba la URL del servidor MDM
- Revisa las credenciales de acceso
- Verifica que el firewall permita la conexión

### Permisos denegados
- Ve a `Configuración > Aplicaciones > Soluteck MDM`
- Otorga todos los permisos requeridos
- Activa como administrador del dispositivo

## 🔄 Actualizaciones

El sistema MDM se actualiza periódicamente con:
- Mejoras de seguridad
- Nuevas funcionalidades
- Corrección de errores
- Optimizaciones de rendimiento

Las actualizaciones se pueden realizar:
1. **Automáticas**: Configuradas desde el servidor
2. **Manuales**: Descargando la nueva versión del APK

## 📞 Soporte

Para soporte técnico o consultas:
- **Email**: soporte@soluteck.com
- **Documentación**: [Wiki del proyecto]
- **Issues**: [GitHub Issues](https://github.com/tu-usuario/tu-repo/issues)

## 📄 Licencia

Este proyecto está bajo la licencia [Especificar Licencia].

## 👥 Contribuciones

Las contribuciones son bienvenidas. Por favor:
1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Changelog

### Versión Actual
- Implementación del agente MDM para Android
- Sistema de comunicación con servidor central
- Aplicación de políticas de seguridad
- Gestión remota de aplicaciones

## 🏆 Créditos

Desarrollado por Soluteck para la gestión empresarial de dispositivos móviles.

---

**Nota**: Este sistema está diseñado para uso empresarial. Asegúrate de cumplir con las políticas de privacidad y regulaciones aplicables en tu región.
