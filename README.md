# Nodo de telemetría seguro: CoAP, API REST y AWS IoT Core con ESP32

Solución de los tres laboratorios del **Tema 4 (4.3 y 4.4)** de Internet de las Cosas, ITSOEH, Ingeniería en TIC, grupo 7B.

**Equipo:** José María Ortiz Escamilla, Valeria Soto Hernández, Edwin Salvador Soto Hernández, Eduardo Gómez Mejía, Yael Antonio Chávez Atanacio.
**Docente:** M.C. Saúl Isaí Soto Ortiz.

> **Nota sobre el entorno de pruebas.** Las tarjetas ESP32 son físicas y ejecutan el código real. Los sensores (DHT22, LDR) y el actuador (LED) se **simulan por código**: las funciones de lectura devuelven valores generados en el programa en lugar de leer pines. Así no se requiere hardware adicional. Cada sección indica qué parte es real y qué parte es simulada.

---

## 1. Introducción

Este repositorio concentra la solución del equipo a tres laboratorios que muestran cómo un mismo nodo ESP32 evoluciona en tres formas de comunicación:

| Fase | Laboratorio | Mecanismo | Transporte | Formato |
|---|---|---|---|---|
| 1 | Servidor CoAP en red local | Recursos CoAP con observación | UDP | Texto/JSON |
| 2 | API REST generada por el ESP32 | Endpoints GET/POST | HTTP sobre TCP, puerto 80 | JSON |
| 3 | Telemetría segura a AWS IoT Core | MQTT sobre TLS con mTLS | TCP, puerto 8883 | JSON |

## 2. Arquitectura general

```
            Fase 1 (CoAP/UDP)           Fase 2 (HTTP/JSON)          Fase 3 (MQTT + mTLS)
Cliente  --------------------->  ESP32  <-------------------  Cliente  ---->  AWS IoT Core
                                  |                                 ESP32 --------^
                              DHT22 + LDR (simulados por código)
                              LED (simulado por código)
```

El ESP32 es el mismo nodo en las tres fases. Cambia la forma de exponer y enviar los datos, no la capa de percepción.

## 3. Archivos

```
.
├── README.md
├── fase1_coap/          Servidor CoAP en Arduino IDE
├── fase2_api_rest/      API REST en ESP32 (código comentado) y cliente_api.py
├── fase3_aws_iot/       Telemetría MQTT con mTLS hacia AWS IoT Core
├── docs/                Capturas y diagramas
└── pruebas/             Resultados de pruebas (ver sección 8)
```

## 4. Materiales

- **Hardware real:** tarjetas ESP32 (NodeMCU / DevKit V1), cable USB, red Wi-Fi de 2.4 GHz.
- **Simulado por código:** DHT22, LDR, LED.
- **Software:** Arduino IDE 2.x con soporte ESP32, librerías DHT sensor library (Adafruit), ArduinoJson 7.x, WebServer (incluida en el soporte ESP32), Python 3 con `requests`, cliente CoAP (por ejemplo, libcoap o CoAP Explorer), AWS IoT Core (consola).

## 5. Fase 1: CoAP en el ESP32

Se implementa un servidor CoAP sobre UDP. Cada recurso expone datos de sensores y el cliente CoAP observa cambios. CoAP es adecuado para dispositivos con recursos limitados porque sus cabeceras son pequeñas y el transporte es UDP, sin el costo de conexión de TCP.

*Explicación por secciones del código y capturas: completar con el código real del equipo.*

## 6. Fase 2: API REST en el ESP32

Endpoints definidos (diseño de la sección 4 de la práctica):

| Método y ruta | Función | Respuesta |
|---|---|---|
| GET `/api` | Índice de endpoints | JSON con rutas |
| GET `/api/estado` | IP, RSSI, memoria libre, tiempo encendido | JSON |
| GET `/api/sensores` | Lectura de temperatura, humedad y luz | JSON, 200 |
| GET `/api/sensores/temperatura` | Solo temperatura | JSON, 200 |
| GET `/api/historial` | Últimas 10 lecturas en memoria | Arreglo JSON |
| POST `/api/led` | Enciende o apaga el LED con `{"led":true}` | 200 o 400 |
| (otra ruta) | No existe | 404 con JSON de error |

**Códigos de estado:** 200 para lectura correcta, 400 si el JSON es inválido o falta `led`, 404 si la ruta no existe, 503 si el sensor no responde.

**Qué cambia respecto a CoAP:** el transporte pasa de UDP a HTTP sobre TCP, el formato es JSON y cualquier navegador o cliente HTTP puede consumir la API.

*Pruebas P1 a P6 y capturas: ver sección 8.*

## 7. Fase 3: telemetría segura con AWS IoT Core

Procedimiento:

1. Crear el objeto (Thing) en AWS IoT Core.
2. Generar certificados X.509 (cliente, clave privada y CA raíz).
3. Asociar una política de mínimos privilegios al certificado, con permisos solo para publicar y suscribirse a los tópicos del nodo.
4. Conectar el ESP32 por MQTT sobre TLS con autenticación mutua.
5. Publicar telemetría JSON periódicamente y recibir comandos desde la nube.

Cómo la criptografía corrige las carencias de las fases 1 y 2: la API REST original no pedía autenticación y HTTP viaja en texto plano. En la fase 3, TLS cifra el canal y el certificado de cliente identifica al dispositivo.

*Configuración de la consola de AWS, política y capturas: completar con los datos reales del equipo.*

## 8. Pruebas y resultados

Pruebas obligatorias de la práctica de API REST:

| # | Petición | Resultado esperado | Resultado obtenido |
|---|---|---|---|
| P1 | GET /api/sensores | 200 y JSON con temperatura, humedad y luz | *[completar]* |
| P2 | GET /api/estado | 200 y JSON con IP y RSSI | *[completar]* |
| P3 | POST /api/led `{"led":true}` y luego `{"led":false}` | LED cambia; respuesta 200 | *[completar]* |
| P4 | POST /api/led con JSON inválido | 400 y LED sin cambio | *[completar]* |
| P5 | GET /api/historial desde Python | Arreglo con hasta 10 lecturas | *[completar]* |
| P6 | GET /api/noexiste | 404 con JSON de error | *[completar]* |

## 9. Problemas frecuentes y solución

*[Completar con los problemas que el equipo encontró durante las pruebas y cómo los resolvió.]*

## 10. Preguntas de análisis

*[Responder con argumentos del equipo. Las preguntas están en la sección 10 de la práctica.]*

## 11. Trabajos de mejora

*[Proponer mejoras propias: autenticación en la API, persistencia del historial en la nube, etc.]*

## 12. Conclusiones

*[Conclusión del equipo. Cada integrante escribe su reflexión individual sobre la viabilidad de integrar protocolos ligeros, APIs y telemetría segura en un solo nodo IoT.]*

## 13. Referencias (IEEE)

*[Pendiente: se citarán al menos cuatro fuentes, incluyendo una en inglés.]*

Fielding, R. (2000). *Architectural Styles and the Design of Network-based Software Architectures* (tesis doctoral). UC Irvine.

RFC 9110, *HTTP Semantics*, IETF, 2022.

ArduinoJson, documentación oficial. arduinojson.org.

Librería DHT sensor de Adafruit y librería WebServer de Espressif, documentación del soporte ESP32 para Arduino IDE.
