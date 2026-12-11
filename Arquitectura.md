# Arquitectura de la aplicación

## Estructura general

SmartBooking utiliza una arquitectura cliente-servidor.

- **Aplicación móvil:** desarrollada en Java con Android Studio.
- **Backend:** desarrollado con Django REST Framework.
- **Comunicación:** mediante una API REST.
- **Autenticación:** mediante tokens JWT.

## Comunicación con el backend

La aplicación utiliza Retrofit para realizar solicitudes HTTP y Gson para procesar las respuestas JSON.

## Seguridad

Las solicitudes protegidas utilizan autenticación mediante Bearer Token.

## Roles

- **Administrador:** puede acceder a funcionalidades de administración.
- **Usuario:** puede gestionar sus propias reservas y consultar su perfil.