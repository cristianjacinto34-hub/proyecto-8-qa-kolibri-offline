# BUG-01: El asistente de importación del centro queda bloqueado tras un error de red

## Resumen

Al importar un centro educativo en la instancia B, un error de red transitorio (`No socket available`) no se maneja. El asistente salta el paso "Crear super administrador", envía un superusuario vacío y queda atrapado en una pantalla de error sin salida.

| Campo | Detalle |
|---|---|
| ID | BUG-01 |
| Severidad | Alta |
| Prioridad | Alta (propuesta: bloquea la configuración inicial del segundo dispositivo) |
| Frecuencia | Intermitente (1 de 2 intentos) |
| Estado | Abierto |
| Producto y versión | Kolibri 0.19.5 |
| Entorno | Docker, instancia B (127.0.0.1:8090), importación del centro desde la instancia A (localhost:8080) |
| Caso relacionado | TC-02 (falla) y TC-03 (pasa en el segundo intento) |
| Evidencia | P8-24 a P8-31 |

## Precondiciones

- Instancia A configurada, con el centro "EduAula Rural - Escuela Piloto" creado.
- Instancia B recién creada, sin configurar.
- Ambas instancias en la misma red local (Docker).

## Pasos para reproducir

1. Abrir la instancia B y comenzar el asistente de configuración.
2. Elegir la opción de importar un centro existente desde otro dispositivo (instancia A).
3. Seleccionar el centro y comenzar la importación.
4. Durante la importación ocurre un error de red transitorio (`No socket available`).
5. Observar el comportamiento del asistente.

## Resultado actual

- El error de red no se maneja.
- El asistente salta el paso "Crear super administrador".
- Se envía un superusuario vacío y la API `tasks/` responde 400.
- Se muestra un mensaje de error genérico.
- El botón "Reintentar" no hace nada y la pantalla queda atrapada.

## Resultado esperado

- El asistente informa del error de red con un mensaje claro.
- No avanza al siguiente paso ni envía datos vacíos.
- "Reintentar" repite la operación, o el asistente permite volver al paso anterior.

## Impacto

El escenario objetivo (EduAula Rural) tiene conectividad limitada e inestable. Un fallo transitorio durante la configuración deja al usuario sin forma de continuar desde la interfaz, y debe reiniciar el proceso.

## Solución temporal

Repetir el proceso de importación. En el segundo intento la importación se completó (TC-03, P8-31 a P8-34).

## Evidencia

Las capturas se presentan en orden cronológico. Primero el intento fallido (P8-24 a P8-30) y al final el segundo intento que sí se completó (P8-31). Los registros del servidor están en hora UTC (Cancún es UTC-5).

- **P8-24: Error genérico en el asistente de configuración de B.** Pantalla "Vaya, ¡algo ha fallado!" en `127.0.0.1:8090/es-419/setup/#/setting-up`, con los botones "Volver a iniciar" y "Reintentar". No indica la causa del fallo.
- **P8-25: Registro del servidor con el error de red.** `docker logs p8-kolibri-b --tail 80`: `NetworkLocationConnectionFailure: Unable to connect: http://172.21.0.2:8080/api/public/v1/facility/`, junto con `Bad Request: /api/tasks/tasks/`.
- **P8-26: Continuación del registro.** Final del traceback con el mismo error de conexión hacia la instancia A, y nuevos `Bad Request: /api/tasks/tasks/`.
- **P8-27: Nuevos errores 400 en el registro.** Nuevos `Bad Request: /api/tasks/tasks/` a las 22:18, 22:19 y 22:20 (UTC), después de que el asistente ya había fallado.
- **P8-28: La pantalla de error persiste.** Misma pantalla y misma URL. "Reintentar" no produce ningún cambio y el usuario sigue atrapado.
- **P8-29: Peticiones `tasks/` con error 400.** DevTools, pestaña Network: varias peticiones `tasks/` en rojo con estado 400.
- **P8-30: El asistente envió un superusuario vacío.** Network, vista Preview: `superuser: {username: ["This field may not be blank."], password: ["This field may not be blank."]}`. Confirma que se envió un superusuario sin datos porque el asistente se saltó el paso "Crear super administrador".
- **P8-31: Segundo intento completado (solución temporal).** Asistente "Importar centro educativo - 2 de 4": estado "Completada", el centro "EduAula Rural - Escuela Piloto" se cargó correctamente.

### Capturas

![P8-24](../evidence/P8-24-asistente-b-error-algo-ha-fallado.jpg)

![P8-30](../evidence/P8-30-devtools-superusuario-vacio-400.jpg)

![P8-31](../evidence/P8-31-asistente-b-importacion-completada.jpg)

## Detalle técnico observado en el registro

- La importación falla porque la instancia B no logra conectarse a la instancia A en `http://172.21.0.2:8080/api/public/v1/facility/` (error de socket).
- Después del fallo, la interfaz muestra un error genérico y las peticiones `tasks/` devuelven 400 por el superusuario vacío.
- El mismo registro muestra más adelante recepción de datos (5/5) e integración local, por lo que el fallo parece parcial. Esto es una lectura del registro, no está confirmado.
