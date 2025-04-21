

###  A. REGISTRO Y LOGIN

####  `POST /register`
```http
POST http://localhost:8080/register
Body (JSON):
{
  "username": "sebastian",
  "password": "1234"
}
```

####  `POST /login`
```http
POST http://localhost:8080/login
Body (JSON):
{
  "username": "sebastian",
  "password": "1234"
}
```

 Copia el `token` que recibes, lo usarás en todos los endpoints siguientes:
```http
Authorization: Bearer <token>
```

---

###  B. COLAS

####  `POST /colas`
```http
POST http://localhost:8080/colas
Body:
{
  "nombre": "cola_ventas"
}
```

####  `POST /colas/cola_ventas/autorizar`
```http
POST http://localhost:8080/colas/cola_ventas/autorizar
Body:
{
  "usuario": "otro_usuario"
}
```

####  `POST /colas/cola_ventas/enviar`
```http
POST http://localhost:8080/colas/cola_ventas/enviar
Body:
{
  "contenido": "Pedido #1001"
}
```

####  `GET /colas/cola_ventas/consumir`
```http
GET http://localhost:8080/colas/cola_ventas/consumir
```

####  `DELETE /colas/cola_ventas`
```http
DELETE http://localhost:8080/colas/cola_ventas
```

---

###  C. TÓPICOS

####  `POST /topicos`
```http
POST http://localhost:8080/topicos
Body:
{
  "nombre": "topico_noticias"
}
```

####  `POST /topicos/topico_noticias/suscribir`
```http
POST http://localhost:8080/topicos/topico_noticias/suscribir
```

####  `POST /topicos/topico_noticias/publicar`
```http
POST http://localhost:8080/topicos/topico_noticias/publicar
Body:
{
  "contenido": "¡Bienvenidos al canal de noticias!"
}
```

####  `GET /topicos/topico_noticias/consumir`
```http
GET http://localhost:8080/topicos/topico_noticias/consumir
```

####  `DELETE /topicos/topico_noticias`
```http
DELETE http://localhost:8080/topicos/topico_noticias
```

---

##  Recordatorio importante

 Para todos los endpoints protegidos, siempre incluye este encabezado:

```
Authorization: Bearer <token_que_recibiste_en_login>
```