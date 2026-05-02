# The Daily Tech

Workflow inteligente de n8n que recopila noticias tecnológicas y de videojuegos, obtiene el tiempo de la zona, resume y clasifica la información con IA, y publica el daily en Discord y Gmail. Primero genera los embeds de Discord y los envía con el nodo oficial de Discord; después prepara y envía el boletín por Gmail con diseño HTML en modo oscuro.

![Vista general del workflow](docs/workflow_general.png)

## Índice

- [Objetivo](#objetivo)
- [Arquitectura del workflow](#arquitectura-del-workflow)
- [Fuentes de datos](#fuentes-de-datos)
- [Uso de IA](#uso-de-ia)
- [Configuración necesaria](#configuración-necesaria)
- [Resultado](#resultado)
- [Gestión de errores](#gestión-de-errores)
- [Cómo probarlo](#cómo-probarlo)
- [Cómo dejarlo funcionando cada día](#cómo-dejarlo-funcionando-cada-día)

## Objetivo

El objetivo del proyecto es automatizar un boletín diario útil y realista: cada mañana, el flujo consulta fuentes externas, selecciona noticias recientes, usa un modelo de lenguaje para generar resúmenes en español y entrega **The Daily Tech** en Discord y Gmail.

## Arquitectura del workflow

| Nodo | Función |
| --- | --- |
| `Test manual` | Permite probar el flujo desde el editor de n8n durante el desarrollo. |
| `Cada día 9 AM` | Programa la ejecución automática diaria a las 09:00. |
| `Recopilar fuentes` | Consulta RSS de medios tecnológicos y gaming, Reddit, GitHub Trending y wttr.in para el tiempo. También guarda errores parciales sin detener todo el flujo. |
| `Validar y preparar prompt` | Comprueba que haya noticias, construye el prompt editorial y añade los datos meteorológicos completos para que la IA los devuelva estructurados. |
| `Gemini resumir` | Usa un LLM de Google Gemini para resumir, clasificar y generar JSON válido. |
| `Modelo Gemini` | Credencial y configuración del modelo de lenguaje. |
| `Formatear mensajes Discord` | Convierte la respuesta de IA en lotes de embeds para Discord: portada, tarjetas por noticia, enlace, color y footer `fuente · categoría`. |
| `Enviar digest Discord` | Publica esos lotes en el canal mediante el nodo oficial de Discord conectado al webhook, con menos peticiones y reintento ante límite de solicitudes. |
| `Formatear email HTML` | Convierte la respuesta de IA en un email moderno, organizado por categorías, con informe meteorológico y detalle por horas. |
| `Enviar digest Gmail` | Envía el boletín final al correo configurado. |
| `Error Trigger` | Rama de gestión de errores para ejecuciones automáticas fallidas. |
| `Formatear error` | Prepara una alerta HTML con los datos del fallo. |
| `Enviar alerta error` | Envía por Gmail el aviso de error. |

![Ejecución correcta](docs/ejecucion_exitosa.png)

## Fuentes de datos

El workflow utiliza fuentes reales y externas:

- RSS de [El Chapuzas Informático](https://elchapuzasinformatico.com).
- RSS de [Xataka](https://www.xataka.com).
- RSS de [3DJuegos](https://www.3djuegos.com).
- RSS de [ElOtroLado](https://elotrolado.net).
- API pública de [Reddit](https://www.reddit.com/r/technology/).
- API pública de [GitHub Search](https://docs.github.com/en/rest/search/search#search-repositories).
- [wttr.in](https://wttr.in) para el tiempo.

## Uso de IA

El flujo utiliza Google Gemini mediante el nodo de modelo de lenguaje de n8n. La IA recibe los titulares, descripciones, enlaces y datos meteorológicos, y devuelve un JSON con:

- Resumen general del día.
- Lista de noticias resumidas.
- Categoría de cada noticia.
- Enlaces originales.
- Resumen meteorológico.
- Detalles completos del tiempo, incluyendo previsión por horas.

## Configuración necesaria

Antes de ejecutar el workflow hay que configurar:

1. Credencial de Google Gemini o Google AI Studio para el nodo `Modelo Gemini`.
2. Webhook de Discord configurado en el nodo `Enviar digest Discord`.
3. Credencial OAuth2 de Gmail para los nodos `Enviar digest Gmail` y `Enviar alerta error`.
4. Campo `sendTo` de los nodos de Gmail con el correo destinatario.
5. Zona horaria de n8n, para que `Cada día 9 AM` se ejecute a la hora esperada.
6. Workflow activado/publicado para que el disparador programado funcione en producción.

## Resultado

El workflow tiene dos salidas finales conectadas al mismo resumen de Gemini. Primero publica en Discord y después envía Gmail.

Discord publica embeds con:

- Portada del día con título **The Daily Tech**.
- Tarjetas por noticia con título enlazado.
- Descripción breve generada por IA.
- Color por categoría.
- Footer `fuente · categoría`.
- Lotes de hasta diez embeds para evitar exceso de peticiones.
- Nodo oficial de Discord, con reintento ante límite de solicitudes.

Gmail envía un correo HTML con:

- Título y asunto **The Daily Tech**.
- Diseño oscuro OLED.
- Noticias agrupadas por categorías.
- Resúmenes generados por IA.
- Enlaces a las fuentes originales.
- Informe meteorológico de Cartagena.
- Detalle por horas con temperatura, sensación térmica, viento, lluvia, humedad, presión, visibilidad, UV, nubosidad y otras probabilidades disponibles.

![Email final](docs/email_final.png)

## Gestión de errores

El flujo tiene dos niveles de control:

- En `Recopilar fuentes`, los fallos de una fuente concreta se guardan en `errors` y el flujo continúa si hay datos suficientes.
- La rama `Error Trigger -> Formatear error -> Enviar alerta error` envía una alerta cuando falla una ejecución automática.

Importante: el `Error Trigger` no se prueba con ejecuciones manuales normales. En n8n se activa cuando falla un workflow automático o cuando se configura como workflow de error.

![Rama de errores](docs/rama_errores.png)

## Cómo probarlo

1. Importar `adan_kevin_workflow.json` en n8n.
2. Configurar las credenciales de Gemini, Discord y Gmail.
3. Ejecutar `Test manual`.
4. Revisar la salida de `Recopilar fuentes`.
5. Revisar el JSON devuelto por `Gemini resumir`.
6. Revisar los lotes de embeds generados en `Formatear mensajes Discord`.
7. Confirmar que llegan los embeds desde `Enviar digest Discord`.
8. Revisar el HTML generado en `Formatear email HTML`.
9. Confirmar que llega el correo desde `Enviar digest Gmail`.

## Cómo dejarlo funcionando cada día

Para uso real, hay que guardar el workflow, activarlo/publicarlo y dejar n8n ejecutándose en un entorno disponible. El nodo `Cada día 9 AM` no se queda esperando cuando se ejecuta manualmente desde el editor: en ese caso n8n lanza una prueba inmediata. La ejecución automática solo ocurre cuando el workflow está activo y llega la hora programada.

Las opciones más viables son:

- **n8n Cloud**: es la opción más sencilla y estable, porque n8n se encarga del servidor, HTTPS, actualizaciones y disponibilidad. Es la mejor opción si se quiere usar el workflow a diario sin administrar infraestructura.
- **Oracle Cloud Always Free**: es la opción gratuita más realista para uso personal 24/7. Permite crear una VM gratuita, instalar Docker y levantar n8n con volumen persistente. Requiere más configuración técnica y normalmente pide tarjeta para verificar la cuenta, pero no depende de que el ordenador personal esté encendido.
- **PC propio, mini PC o Raspberry Pi**: también puede ser gratis si ya se tiene el equipo. Se instala n8n con Docker y se deja encendido. Es simple para uso personal, aunque depende de la conexión eléctrica e internet de casa.
