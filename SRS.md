#  Documento de Requerimientos de Software (SRS)

## Proyecto 1: Middleware Orientado a Mensajes (MOM)  
**Curso:** ST0263 - Tópicos Especiales en Telemática  
**Universidad EAFIT - 2025-1**  
**Fecha de entrega:** 13 de abril de 2025

---

## 1. Introducción

Este documento presenta los requerimientos funcionales y no funcionales del sistema desarrollado: un **Middleware Orientado a Mensajes (MOM)** distribuido, que permite la comunicación asincrónica entre productores y consumidores mediante colas y tópicos.  
El sistema opera sobre múltiples nodos MOM desarrollados en C++, expuestos a través de una API Gateway REST en Go. El clúster soporta **replicación activa**, **particionamiento determinista**, **autenticación con JWT**, y **persistencia en SQLite**.

---

## 2. Descripción general

El sistema MOM es un middleware distribuido que permite:

- Autenticación y autorización de usuarios.
- Gestión de colas y tópicos (crear, listar, eliminar).
- Envío y consumo de mensajes desde colas (modo *pull*) y tópicos (modo *push* tipo batch).
- Replicación entre nodos para alta disponibilidad.
- Particionamiento determinista de recursos con hashing.
- Almacenamiento persistente de mensajes y usuarios en SQLite.
- Tolerancia a fallos mediante réplicas y múltiples nodos operativos.

---

## 3. Requerimientos del sistema

### 3.1 Requerimientos funcionales

| Código | Descripción |
|--------|-------------|
| RF1 | Autenticación de usuarios con nombre de usuario y contraseña. |
| RF2 | Crear, listar y eliminar tópicos por usuarios autenticados. |
| RF3 | Crear, listar y eliminar colas por usuarios autenticados. |
| RF4 | Enviar mensajes a colas y tópicos. |
| RF5 | Consumir mensajes desde colas y tópicos. |
| RF6 | Autorizar a otros usuarios para consumir desde colas. |
| RF7 | Suscribir a usuarios a tópicos. |
| RF8 | Replicar todos los cambios relevantes a otros nodos MOM. |
| RF9 | Usar API REST para la interfaz cliente–MOM. |
| RF10 | Usar gRPC para comunicación entre nodos MOM. |
| RF11 | Almacenar información persistente (mensajes, usuarios, tokens, autorizaciones). |

---

### 3.2 Requerimientos no funcionales

| Código | Descripción |
|--------|-------------|
| RNF1 | El sistema debe permitir replicación y particionamiento transparente. |
| RNF2 | La comunicación entre cliente y MOM debe ser segura (autenticación con JWT). |
| RNF3 | El sistema debe escalar horizontalmente mediante nuevos nodos. |
| RNF4 | El fallo de un nodo no debe afectar la disponibilidad general. |
| RNF5 | Los usuarios no deben notar la distribución interna del sistema. |
| RNF6 | La latencia debe ser baja en operaciones comunes (< 300 ms). |
| RNF7 | El sistema debe ser portable a entornos en la nube o locales. |
| RNF8 | El diseño debe permitir extensibilidad para futuras mejoras. |

---

## 4. Casos de uso

### Actor: Usuario
- Registrarse y autenticarse.
- Crear, eliminar y listar colas y tópicos.
- Enviar mensajes.
- Leer mensajes de colas.
- Leer mensajes de tópicos (batch).
- Autorizar consumidores (en colas).
- Suscribirse a tópicos.

### Actor: Nodo MOM
- Crear, replicar y eliminar colas y tópicos.
- Almacenar mensajes con persistencia.
- Enviar y replicar mensajes a otros nodos.
- Validar tokens JWT de usuarios.

### Actor: Gateway API (Go)
- Determinar el nodo responsable de un recurso.
- Enrutar llamadas REST hacia gRPC.
- Replicar operaciones a nodos vecinos.
- Balancear carga entre nodos.


![casouso](https://github.com/user-attachments/assets/ae2a2f7d-01f8-4fe3-b1ca-4bbe7339c4f4)

---

## 5. Reglas de negocio

1. Solo los usuarios autenticados pueden interactuar con el sistema.
2. Los recursos (colas/tópicos) solo pueden ser eliminados por su creador.
3. Cada acción se registra y se asocia a un token válido.
4. Los nombres de colas y tópicos deben ser únicos a nivel de sistema.
5. Las colas permiten solo un consumidor por mensaje (modo pull).
6. Los tópicos permiten múltiples consumidores (modo broadcast).
7. Cada mensaje se almacena con su creador, canal, y timestamp.
8. La replicación es obligatoria antes de confirmar una operación crítica.
9. El gateway REST en Go debe ser el único punto de entrada para clientes.

---

## 6. Restricciones

- Todo el sistema debe operar en Linux (WSL, contenedor o VM).
- La comunicación REST se implementa en Go (GIN).
- La lógica de negocio del MOM se implementa en C++.
- La base de datos persistente es SQLite embebido.
- gRPC se usa para toda comunicación entre nodos.
- JWT se usa como esquema de autenticación de usuarios.
- El despliegue puede ser local o simulado en la nube.
- No se requiere una interfaz gráfica de usuario.

---

## 7. Identificación de usuarios y roles

### Usuario Cliente (externo)
- Se autentica usando REST.
- Interactúa con colas y tópicos.
- Recibe o envía mensajes.
- Solo puede ver o modificar sus propios recursos.

### Nodo MOM (interno)
- Expone servicios gRPC.
- Ejecuta replicación y almacenamiento local.
- Participa en la tolerancia a fallos del sistema.

### API Gateway (interno)
- Maneja autenticación y redirección.
- Determina el nodo líder de un recurso.
- Ejecuta replicación en cascada.
- Interpreta respuestas para los clientes.

---

## 8. Diagramas complementarios

### Diagrama de Clases (UML)
Describe las clases principales del backend MOM: `Usuario`, `Mensaje`, `Cola`, `Tópico`, `Persistencia`, `Broker`, etc.


![DiagramaDeClases_MOM](https://github.com/user-attachments/assets/8802f3b7-d323-4702-93be-53805db68bef)


### Diagrama de Actividades
Describe el flujo de creación de colas, envío de mensajes y replicación.

![DiagramaDeActividadesMOM](https://github.com/user-attachments/assets/8d8a4cc0-e58b-45c0-b9bc-c0ef6e566663)


### Diagrama de Contexto (C4 - Nivel 1)
Muestra el entorno del sistema: clientes, nodos MOM, servicios externos (GitHub, logs, etc.).


![Contexto](https://github.com/user-attachments/assets/e1a836a3-9cba-4820-aa86-cdf4b4e75219)

---

## 9. Criterios de aceptación

- El sistema debe permitir crear y replicar colas/tópicos exitosamente.
- Los mensajes deben ser entregados y almacenados con integridad.
- Cada acción debe requerir un JWT válido.
- El sistema debe continuar funcionando tras la falla de uno de los nodos.
- El código debe ser portable, documentado y ejecutarse en entorno UNIX.

---

## 10. Consideraciones finales

Este documento refleja fielmente el diseño y comportamiento real del sistema implementado.  
Todo el desarrollo fue iterativo, probado con `Postman`, `Go`, `gRPC` y `C++`.  
Se validó la replicación, autenticación, y consistencia de los datos.  
Este sistema sirve como base para futuras mejoras como soporte para WebSockets, orden garantizado, encriptación TLS y monitoreo centralizado.
