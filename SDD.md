
# Documento de Diseño del Sistema (SDD)

## Proyecto 1: Middleware Orientado a Mensajes (MOM)  
Curso: ST0263 - Tópicos Especiales en Telemática  
Universidad EAFIT - 2025-1  
Fecha de entrega: 13 de abril de 2025

---

## 1. Arquitectura General

El sistema MOM fue desarrollado como un **cluster distribuido** compuesto por tres nodos independientes, cada uno ejecutando su propio servidor gRPC en C++. La interacción con los clientes se realiza a través de un **API Gateway REST** implementado en Go, que balancea las solicitudes usando una función de **hashing determinista**.

Cada nodo MOM:

- Expone un servidor gRPC (`MomService`) para operar colas y tópicos.
- Administra su propia base de datos SQLite local con persistencia completa.
- Participa en la replicación activa en cascada para redundancia.
- No mantiene comunicación directa entre nodos, la lógica de replicación es manejada desde el Gateway.

---

## 2. Diagramas de Arquitectura

### 2.1 Diagrama de Componentes

- **Gateway REST (Go):**  Orquesta todas las peticiones.
- **gRPC MOM Server (C++):** Uno por cada nodo.
- **Base de datos SQLite:** Independiente por nodo.
- **Cluster Manager:** Determina el nodo responsable por recurso y maneja la replicación.

![ComponentDiagram](https://github.com/user-attachments/assets/7d65f6c9-5e76-4832-938f-d913934fd3da)

### 2.2 Despliegue

El sistema puede ejecutarse en entornos locales o distribuidos en máquinas diferentes. Se prueba localmente en WSL/Linux. Cada servidor MOM escucha en un puerto gRPC diferente y el gateway se comunica con ellos.

---

## 3. Diseño de APIs

### 3.1 API REST (Cliente ↔ Gateway)

- Autenticación: `POST /login`, `POST /register`
- Colas:
  - Crear: `POST /colas`
  - Eliminar: `DELETE /colas/:nombre`
  - Autorizar: `POST /colas/:nombre/autorizar`
  - Enviar: `POST /colas/:nombre/enviar`
  - Leer: `GET /colas/:nombre/consumir`
  - Listar: `GET /colas`
- Tópicos:
  - Crear: `POST /topicos`
  - Eliminar: `DELETE /topicos/:nombre`
  - Suscribirse: `POST /topicos/:nombre/suscribir`
  - Publicar: `POST /topicos/:nombre/publicar`
  - Leer: `GET /topicos/:nombre/consumir`
  - Listar: `GET /topicos`

### 3.2 API gRPC (Gateway ↔ MOM)

Protocolo `mom.proto`, sin comunicación entre nodos directamente. Las operaciones definidas incluyen:

- `RegistrarUsuario`, `AutenticarUsuario`
- `CrearCola`, `EliminarCola`, `AutorizarUsuarioCola`, `EnviarMensajeCola`, `ConsumirMensajeCola`, `ListarColas`
- `CrearTopico`, `EliminarTopico`, `SuscribirseTopico`, `PublicarEnTopico`, `ConsumirDesdeTopico`, `ListarTopicos`

---

## 4. Estrategia de Particionamiento y Replicación

### Particionamiento:
- Cada recurso (`cola`, `tópico`) se asigna a un nodo responsable basado en:  
  `nodo_id = hash(nombre) % total_nodos`

### Replicación:
- Toda operación de escritura (crear, publicar, autorizar...) se **replica automáticamente** a los dos nodos siguientes en orden circular.
- Las réplicas son gestionadas por el Gateway mediante llamadas gRPC asíncronas (`go` concurrente).

---

## 5. Mecanismos de Tolerancia a Fallos

- Si un nodo responsable falla, las operaciones de lectura intentan usar el siguiente nodo disponible.
- El gateway no almacena estado, pero replica cada operación crítica.
- Los mensajes están replicados al menos en dos nodos distintos.

---

## 6. Autenticación y Autorización

- Se utiliza JWT para identificar usuarios.
- Tokens se replican en los tres nodos en la autenticación para permitir validación desde cualquier nodo.
- Las operaciones de eliminación verifican que el usuario sea el creador del recurso.
- Los tokens se almacenan en la base de datos junto con la fecha de expiración.

---

## 7. Modelo de Datos Persistente

Se utiliza una base de datos SQLite en cada nodo con las siguientes tablas:

- `usuarios`: username, password_hash, token, expiración.
- `colas`, `topicos`: nombre, creador_id, timestamp.
- `mensajes`: contenido, canal, tipo, remitente, timestamp.
- `autorizaciones`: usuario, cola, nivel.
- `suscripciones`: usuario, topico.
- `logs`: auditoría básica de acciones sensibles.
- `offsets`: mensajes leídos por usuario en tópicos.

---

## 8. Consideraciones Técnicas Adicionales

- Lenguajes: C++17 (MOM Core), Go 1.20+ (Gateway)
- Base de datos: SQLite
- Librerías:
  - `grpc`, `protobuf`, `jwt-cpp`, `sqlite3` en C++
  - `gin`, `grpc-go`, `jwt-go` en Go
- La interacción es **sincrónica** en REST y gRPC.
- No hay manejo de estado en el gateway; toda la lógica de sesión está en los nodos.

---

## 9. Limitaciones

- No se implementó comunicación entre nodos directamente (p.ej. heartbeats).
- No se usó mTLS en gRPC, aunque puede integrarse fácilmente.
- No se implementó mecanismo de reintento automático o buffers.

---

## 10. Logs y Auditoría

Cada acción crítica es registrada:

```json
{
  "tipo_evento": "crear_cola",
  "usuario": "sebastian",
  "recurso": "notificaciones",
  "timestamp": "2025-04-12T20:45:00Z"
}
```
