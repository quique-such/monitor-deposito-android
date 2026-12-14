# App Android: monitor de depósito

[![Tecnologías](https://skillicons.dev/icons?i=java,androidstudio,gradle)](https://skillicons.dev)

Aplicación Android nativa que monitoriza en tiempo real un depósito de agua, comunicándose por UDP con un servidor de telemetría.

![App Android: monitor de depósito](docs/preview.jpg)

## Qué hace

- Pide el estado al servidor de forma periódica y muestra el nivel del depósito, el estado de la boya y de los grifos.
- Enseña también el JSON recibido, para depurar la comunicación.
- La dirección y el puerto del servidor se configuran en la propia pantalla.

## Cómo funciona

Al pulsar el botón, la app guarda la IP y el puerto y empieza a preguntar al servidor cada 250 ms con un datagrama UDP:

```json
{ "op": "info" }
```

El servidor contesta con un JSON que la app convierte con Gson en estos campos:

| Campo | Tipo | En pantalla |
|---|---|---|
| `nivel` | número | Nivel del depósito |
| `mensajeEstadoBoya` | texto | Estado de la boya |
| `estadoGrifoEntrada` | sí o no | Grifo de entrada abierto o cerrado |
| `estadoGrifoSalida` | sí o no | Grifo de salida abierto o cerrado |

Si no hay respuesta en 3 segundos, avisa con «Sin respuesta» y vuelve a intentarlo 6 segundos después. Las peticiones van en un hilo aparte, así que la pantalla se actualiza con `runOnUiThread`.

## Cómo ejecutarlo

Abre la carpeta en Android Studio y ejecuta la app en un emulador o en un móvil con Android 7.0 o superior.

## Contenido

| Fichero | Qué es |
|---|---|
| `app/src/main/java/.../MainActivity.java` | Pantalla principal |
| `app/src/main/java/.../Telemetria.java` | Comunicación UDP con el servidor |
| `app/src/main/res/layout/activity_main.xml` | Interfaz |
| `docs/` | Ilustración de cabecera |

> El servidor de telemetría no está incluido en este repo.

---

Proyecto del Grado en Tecnología Digital y Multimedia (UPV). Forma parte de mi [portfolio](https://quique-such.github.io/portafolio/).
