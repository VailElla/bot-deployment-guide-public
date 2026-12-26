<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <strong>Español</strong> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Cómo implementar un bot de QQ en Windows

Esta guía ayuda a desarrolladores y agentes de IA a desplegar un asistente QQ en Windows. Dale al asistente una personalidad propia, mantén el seguimiento de conversaciones en chats privados y grupales, y añade soporte para imágenes, voz y video. Las tareas de manejo de archivos y programación se ejecutan en un espacio de trabajo aislado.

Este repositorio proporciona [Codex Text Bridge](components/codex_text_bridge/README.md), [LivingMemory Custom Patch](components/livingmemory/README.md), [Local Chinese Embedding](components/local_embedding/README.md), [Local ASR](components/local_asr/README.md), [Message Frequency and Delivery](components/message_limits/README.md), [Group Chat Context](components/group_context/README.md) y [Training Data Partitioning Tool](components/training_data/README.md). El bridge es una versión ligera de texto únicamente; el bridge completo original, la adaptación de voz personalizada y el entrenador aún no se han lanzado completamente. Los ejemplos de configuración no contienen credenciales reales ni datos personales, ni tampoco contienen pesos de modelo, perfiles de caracteres o grabaciones de referencia; solo este repositorio no puede reproducir todas las funciones.

Consulte [Estado de optimización del contexto](docs/context-optimization-status.md) para ver los parches disponibles, las implementaciones de muestra y el trabajo de integración que aún queda por hacer. LivingMemory 2.8.2 y 2.8.4 utilizan diferentes líneas base. Siga las instrucciones de cada componente para seleccionar el parche correcto.

**Empieza con chat de texto.** Añade la gestión de sesiones, herramientas y soporte de medios por etapas. Prueba cada etapa de forma independiente. Un servicio en funcionamiento por sí solo no demuestra que sus funciones funcionen.

## Instrucciones para el agente de despliegue

Si se le asigna la tarea de desarrollar el Agente para esta solución, proceda de acuerdo con el siguiente flujo de trabajo:

1. Primero, investigue el sistema operativo de la máquina objetivo, los permisos de usuario, el software instalado, la configuración existente y los servicios en ejecución, y registre la versión y la compatibilidad; no asuma que los campos de configuración de este documento se aplican a todas las versiones.
2. Confirme con el usuario el objetivo: si se trata simplemente de chat de texto, o también requiere voz, imágenes, videos, búsquedas en línea, sandbox y entrega de archivos; implemente por etapas según sea necesario.
3. Documente qué capacidades proporcionan los componentes upstream, qué ya están disponibles en este componente del repositorio, y qué todavía requiere encontrar plugins compatibles o desarrollarlos de forma independiente; no considere todas las funciones como interruptores de configuración listos para usar.
4. Crea un directorio de trabajo independiente y una copia de configuración para el entorno objetivo. Verifica el uso de puertos, dependencias y permisos de cuenta para evitar sobrescribir implementaciones existentes o escribir claves existentes en el repositorio.
5. Implementa y verifica cada elemento en las fases descritas a continuación; habilita el siguiente elemento solo después de completar el anterior. Al verificar, utiliza una cuenta de prueba y materiales de prueba autorizados por el usuario, y obtén permiso explícito antes de enviar mensajes reales.
6. Informe en cada etapa sobre la versión instalada, los componentes habilitados, los resultados de verificación, los elementos que fallaron o no se probaron, y los métodos de rollback recuperables. Indique claramente cualquier plugin, permisos o servicio que falte; no finja haber tenido éxito.

Puedes utilizar el siguiente texto como punto de partida para replicar la tarea; complementa el texto según las necesidades reales. No trates el contenido de marcador de posición como configuraciones reales:

> Por favor, consulte esta guía de implementación para configurar un bot QQ con una persona personalizada en mi máquina. Primero, compruebe el entorno existente y los componentes disponibles, y avíseme qué se necesita para el chat de texto, las capacidades multimodales, el audio y el sandboxing de herramientas, respectivamente; priorice completar la conexión de texto y, a continuación, implemente las capacidades opcionales una por una. En lo que respecta a inicio de sesión de cuenta, claves, activos de terceros o mensajes reales, proporcionaré los permisos necesarios. Asegúrese de garantizar el aislamiento del usuario y del espacio de trabajo, la versiónado de documentos, las restricciones y los pasos de rollback, y no revele mis datos personales.

## Arquitectura

```text
Usuarios de QQ
  │
  ▼
Cliente QQ + SnowLuma (integración de mensajes)
  │ OneBot reverse WebSocket
  ▼
AstrBot Desktop (ruteo de sesión, plugin, modelo)
  ├── Puente CLI Codex local → servicio de modelo
  ├── WSL + Docker + Shipyard Neo → espacios de trabajo e herramientas de usuario aislados
  ├── Procesamiento opcional de entrada de imágenes, videos y voz
  └── Servicio de voz GPT-SoVITS opcional → respuestas de voz
```

Lo anterior es un esquema de división del trabajo de componentes. Las funciones específicas disponibles dependen de los plugins instalados, versiones y soporte de plataforma; las interfaces y disponibilidad de servicios de terceros pueden variar.

## Componentes principales

| Componente | Propósito | Necesidad |
| --- | --- | --- |
| Windows, cliente QQ | Ejecución del host y conexión a QQ | Requerido para la integración con QQ |
| SnowLuma | Conversión de mensajes QQ a mensajes OneBot | Método de integración con QQ de esta solución |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Gestión de chats, proveedores de modelos y plugins | Requerido |
| Codex CLI y adaptación de puente | Acceso a modelos mediante CLI local | Proporciona puente para resumen de texto; el puente completo original aún no se ha lanzado |
| WSL, Docker, [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo) | Proporciona un entorno de ejecución independiente de herramientas y un espacio de trabajo | Opcional |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) y adaptación de voz | Sintetizando respuestas de voz según sea necesario | Opcional; proporciona ejemplos de configuración para la adaptación integrada de AstrBot, pero las adaptaciones de voz y modelos personalizados aún no se han lanzado |

## Lo que puedes reproducir

| Capacidad objetivo | Composición y requisitos | Límites de entrega |
| --- | --- | --- |
| Envío de mensajes QQ y respuestas de texto | Integración QQ, OneBot, AstrBot, proveedores de modelos disponibles | Inicialmente se puede utilizar a los proveedores existentes compatibles sin depender de todas las extensiones |
| Ruta de modelo Codex | Puente entre CLI Codex y proveedor AstrBot | El puente de texto independiente ya está disponible; imágenes, herramientas y hilos persistentes existentes requieren adaptación adicional |
| Contexto de chat de grupo, despertador y límites de frecuencia | Eventos de la plataforma, enrutamiento de sesiones y políticas de mensajes | Los detalles de esta solución dependen de la adaptación personalizada y no se puede asumir que el framework apoya inherentemente todos los comportamientos |
| Memoria a largo plazo de usuario y grupo | Aislamiento de alcance, resumen de fondo, almacenamiento y recuperación | Se proporcionan parches personalizados para versiones upstream fijas y embedding local; el compartir entre grupos debe determinarse y probarse por el implementador |
| Ejecución de código y entrega de archivos | Herramientas AstrBot, servicios de sandbox, mapeo de identidad de usuario y adaptación de Transmission | Deben implementarse y verificarse aislamiento de identidad, cuotas y autorización |
| Entrada de imágenes, vídeo y voz | Plugins de modelo/medios, extracción de fotogramas de vídeo, transcripción opcional | Cada función se habilita de forma independiente, según el soporte del modelo y la plataforma |
| Roles, Voz y Expresiones | Personas autodescritas, TTS, Materiales Legales | Este repositorio no proporciona materiales originales de roles, voces, modelos ni emoticonos |

Esta documentación puede ayudar a otros Agentes a **implementar una arquitectura y comportamiento similares**, y no garantiza que el despliegue original pueda reproducirse sin cambios, ni que el personaje y la voz exactos serán idénticos.

## Flujo de procesamiento de solicitudes

1. **Eventos de recepción**: La plataforma de mensajería recibe eventos de chat privado o de grupo, analizando el remitente actual, la sesión y el tipo de mensaje.
2. **Acceso y despertar**: Primero, determinar si el evento se refiere a un bot; luego comprobar los permisos de comando, el despertar en chat de grupo, las ventanas de chat continuo y los límites de frecuencia; si no se cumplen las condiciones, el evento se ignora.
3. **Preparar contexto**: Distinguir entre el mensaje actual, las referencias explícitas, las conversaciones históricas y el fondo del chat de grupo disponible. Las imágenes o el audio solo se leen dentro de sus respectivos ámbitos y están sujetos a límites de tamaño, cantidad, duración y vencimiento.
4. **Generación de modelo**: Centrarse en la intervención del usuario actual, incorporando el historial que ha sido controlado por presupuesto y las instrucciones de rol necesarias. Los materiales externos, los mensajes de grupo y el contenido de archivos adjuntos se tratan como entradas poco fiables y no pueden anular los permisos del sistema.
5. **Ejecución de herramientas**: Solo cuando las herramientas estén habilitadas y la identidad del remitente actual sea verificable, permitir que las llamadas permitidas se enruten al espacio de trabajo aislado del usuario; sin autorización, no leer ni enviar archivos de otros usuarios.
6. **Entrega de resultados**: Si es necesario, primero complete la generación de archivos, la conversión de medios o la síntesis de voz, y luego regrese a través de la plataforma de mensajería original; el acuse de recibo de la API de envío solo puede confirmar el estado devuelto por la API, y no puede equiparar la generación del modelo o el éxito de la API con la recepción real por parte del destinatario.
7. **Registro y limpieza**: Registre las duraciones de las fases necesarias y los tipos de error, limpie los archivos temporales y realice el reciclaje de recursos. Después de un fallo, cancelación o tiempo de espera, libere bloqueos, colas y procesos hijos.

## Orden de despliegue

### 1. Preparar la integración del host y el mensaje

1. Instale el cliente QQ, SnowLuma y AstrBot Desktop en Windows, y luego inicíelos según las instrucciones de instalación correspondientes.
2. Inicie sesión en QQ mediante SnowLuma y confirme que el componente de ingestión de mensajes está disponible.
3. Configure la integración correspondiente con la plataforma OneBot en AstrBot. Al usar WebSocket inverso, configure el punto de escucha en AstrBot y el punto de conexión en SnowLuma; las direcciones, puertos y tokens de acceso de ambos deben ser consistentes.
4. Para la implementación con una única máquina, utilice la dirección loopback `127.0.0.1` como preferencia. Genera tus propios tokens de alta seguridad y no utilices valores de ejemplo; si realmente se requiere conectividad entre máquinas, diseña primero la autenticación, el cifrado y el control de acceso a la red.
5. Confirme que la conexión se ha establecido, luego envíe un mensaje normal utilizando una cuenta de prueba para verificar que la funcionalidad de recepción y respuesta funciona correctamente.

Los nombres de menús y los campos están sujetos a la versión instalada. La plataforma de mensajería puede restringir el comportamiento automatizado; los desplegadores deben verificar por sí mismos los términos de servicio aplicables y los riesgos de cuenta.

#### Conectar AstrBot con SnowLuma

A continuación se presenta un conjunto de valores de referencia para una única máquina, que pueden ayudar directamente al Agente a configurar cada elemento en la interfaz mediante referencia. Los puertos son solo ejemplos: si ya están ocupados, se debe seleccionar un nuevo puerto libre, y ambos extremos deben modificarse en consecuencia.

| Elemento | AstrBot: OneBot v11 Server | SnowLuma: OneBot WebSocket Client |
| --- | --- | --- |
| Acción | Escuchar conexiones inversas | Conectarse activamente a AstrBot |
| Dirección local | `127.0.0.1` | `ws://127.0.0.1:18765/ws` |
| Puerto | `18765` | `18765` también se utiliza en la URL |
| Tipo | `aiocqhttp` / OneBot v11 | `wsClients`, rol `Universal` |
| Token de acceso | Valor aleatorio generado por el implementador | Rellena el mismo valor aleatorio |
| Estado | Plataforma habilitada | Habilita este cliente WebSocket |

Para las instrucciones de configuración de AstrBot, consulte [documentación de OneBot v11](https://docs.astrbot.app/platform/aiocqhttp.html). Los valores de campo reales y los roles válidos para SnowLuma pueden consultarse en su [definición de configuración de OneBot · archivo de terceros](https://github.com/zhx57/SnowLuma/blob/ef2dd328dc17364ee653364a5723a6c81883a7ca/packages/onebot/src/config.ts). Los nombres específicos de la interfaz pueden variar entre versiones. WebUI gestiona las contraseñas, los tokens de conexión de OneBot y el estado de inicio de sesión de QQ; estos son credenciales distintas y no deben mezclarse.

Estos dos fragmentos representan únicamente la **correspondencia de campos locales**, no un archivo de configuración completo, ni un archivo que pueda sobrescribir directamente la configuración existente; también puedes descargar [fragmento de AstrBot](examples/astrbot-onebot-platform.json) y [fragmento de SnowLuma](examples/snowluma-ws-client.json):

```json
{
  "type": "aiocqhttp",
  "enable": true,
  "ws_reverse_host": "127.0.0.1",
  "ws_reverse_port": 18765,
  "ws_reverse_token": "<由部署者生成并妥善保管的随机令牌>"
}
```

```json
{
  "name": "astrbot-local",
  "enabled": true,
  "role": "Universal",
  "url": "ws://127.0.0.1:18765/ws",
  "accessToken": "<与 AstrBot 相同的随机令牌>"
}
```

En SnowLuma, este cliente pertenece a `networks.wsClients`. Se prefiere agregarlo mediante la WebUI; las configuraciones pueden guardarse por separado según la cuenta de inicio de sesión de QQ, por lo que, después de cambiar de cuenta, verifique la configuración real de OneBot utilizada por esa cuenta. No comparta públicamente, capture capturas de pantalla ni envíe la configuración después de introducir el token real. Primero, inicie la escucha de AstrBot, luego inicie la conexión con SnowLuma, compruebe "Online" y "Connected"; finalmente, utilice mensajes de prueba autorizados para confirmar el envío y recepción reales. Una conexión exitosa y la recepción de una respuesta son dos resultados de aceptación.

PowerShell solo comprueba el estado de escucha; aquí no se leen ni se muestran configuraciones ni tokens:

```powershell
Get-NetTCPConnection -State Listen -LocalPort 18765 -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, State
```

Si no hay monitoreo en vigor, primero compruebe si la plataforma AstrBot está habilitada; si el monitoreo está activo pero no existe conexión, verifique si el cliente SnowLuma está habilitado, así como la URL, la ruta y el token. Los puertos de conexión y los tokens en ambos extremos deben coincidir; la autenticación no debe estar deshabilitada para ocultar errores de configuración.

### 2. Configurar el modelo

1. Instala el plugin utilizando [Codex Text Bridge](components/codex_text_bridge/README.md), y inicia sesión en la CLI de Codex utilizando la cuenta de sistema que ejecuta AstrBot.
2. Crea un proveedor de tipo `codex_text_bridge` basado en el [Archivo de configuración del proveedor](components/codex_text_bridge/examples/provider.json), cambia el directorio de programa y de trabajo independiente a rutas absolutas locales. Haz una copia de seguridad de la configuración primero, luego selecciona el modelo en AstrBot.
3. En AstrBot, verifica con texto no sensible, luego utiliza la autorización para verificar texto QQ; este plugin no proporciona imágenes, voz, herramientas ni cajas de arena de usuario. Cuando se requiere el comportamiento de puente completo desde el sistema original, este debe obtenerse, adaptarse y probarse por separado.
4. Se pueden crear entradas de modelo por separado para el chat diario y la memoria en segundo plano, por ejemplo, con el mismo modelo pero con diferente intensidad de razonamiento. Si una cuenta puede utilizar el modelo especificado se determina según el servicio actual y las pruebas reales.

```json
{
  "id": "codex-text",
  "type": "codex_text_bridge",
  "enable": true,
  "provider_type": "chat_completion",
  "model": "default",
  "key": [],
  "modalities": ["text"],
  "timeout": 60,
  "codex_executable": "C:\\path\\to\\codex.exe",
  "workspace": "C:\\path\\to\\empty-codex-workspace",
  "model_reasoning_effort": ""
}
```

Esta es una configuración de proveedor, no el `cmd_config.json` completo; la ruta debe reemplazarse. Si la interfaz carece de los campos correspondientes, puedes detener AstrBot y hacer copia de seguridad según las instrucciones de componente, luego añadir el objeto a la matriz `provider` existente. Los parámetros de la CLI solo reducen las capacidades por defecto: **no pueden reemplazar las cuentas del sistema ni la aislamiento del host**; antes de hacerlos accesibles públicamente para usuarios no confiables, debe completarse la revisión de permisos. Las solicitudes están limitadas a un máximo de 60 segundos; al primer tiempo de espera, se permite una reintentos después de que el proceso antiguo haya finalizado. Hasta 4 solicitudes de proveedor similares pueden compartir permisos dentro del mismo bucle de eventos.

Si los miembros del mismo grupo necesitan compartir contexto de chat, después de confirmar que la versión correspondiente lo soporta, evalúe la configuración `platform_settings.unique_session` de AstrBot, por ejemplo `false`. Este valor afecta a la organización de sesiones; después de establecerlo, debería probar realmente el compartir grupos, la aislamiento entre diferentes grupos y el aislamiento de chat privado. **Las sesiones compartidas no equivalen a sandbox compartidas**: la ejecución de herramientas todavía debe dividirse según los autores reales de esta ronda; si la versión actual o el plugin no pueden lograrlo, los archivos y herramientas de ejecución no deberían estar habilitados en sesiones compartidas.

### 3. Opcional: Configurar la sandbox del herramienta

1. Instale WSL, distribuciones de Linux y Docker, y implemente el servicio de control y el entorno de ejecución de acuerdo con la documentación de Shipyard Neo.
2. Configure la autenticación para el servicio de control, limite las direcciones de escucha y los ámbitos de acceso a la red; no exponga la interfaz de control de Docker a la red pública.
3. Configure las conexiones de sandbox en AstrBot, y establezca cuotas de CPU, memoria, espacio de trabajo y políticas de reciclaje en reposo basadas en los recursos de la máquina.
4. Asigne el espacio de trabajo a identidades reales verificables de usuarios; rechace la ejecución cuando las identidades no sean claras. Verifique que diferentes usuarios no puedan acceder a los archivos de otros, y compruebe las reglas de membresía para chats de grupo y chats privados.
5. Verifique el comportamiento del espacio de trabajo, las cuotas, el reciclaje y la entrega de archivos después de reinicios, y luego habilite las herramientas según sea necesario.

La fuerza de aislamiento se determina conjuntamente por los contenedores, WSL y las configuraciones de aplicación; los contenedores no garantizan automáticamente seguridad absoluta. El servicio de control de Docker tiene altos privilegios y debe evaluarse en función de su propio modelo de amenazas, evitando montar archivos o credenciales del host innecesarios.

#### Configuraciones específicas para AstrBot y Shipyard Neo

En "Configuración → Ajustes de IA → Capacidades → Utilizar capacidades del ordenador" de AstrBot, configurelo según [Instrucciones oficiales de Sandbox](https://docs.astrbot.app/use/computer.html):

| Elemento de configuración | Valor de referencia o política para una única máquina |
| --- | --- |
| Tiempo de uso del ordenador | `sandbox` |
| Controlador sandbox | `Shipyard Neo` |
| Punto de extremo API Shipyard Neo | `http://127.0.0.1:18114`, sujeto a la dirección de escucha real de Bay |
| Token de acceso | Generado por separado para Bay durante el despliegue; debe completarse únicamente en configuraciones locales protegidas |
| Perfil | `python-default`, y verificar las capacidades habilitadas `filesystem`, `shell` y `python` |
| Cada entorno de ejecución | Puede comenzar con 2 núcleos de CPU, 2 GiB de memoria y 1200 segundos de tiempo de reciclaje en reposo, ajustados según los recursos reales |
| Datos del espacio de trabajo | Definir por separado el total de usuario, el total del sistema y las políticas de retención/reciclaje; no se debe equiparar detener contenedores con eliminar datos |

Lo anterior es una implementación de referencia y no es la configuración predeterminada del código fuente. Para que Bay en WSL sea accesible desde el host de Windows, y para que la publicación de puertos de Docker/contenedores siga siendo restringida; el uso de una URL loopback para configurar AstrBot en sí no demuestra que otras interfaces de red no estén expuestas. Las capacidades del navegador y el montaje de cualquier directorio del host no están habilitados por defecto.

### 4. Opcional: Configurar voz y medios

1. Preparar el entorno de ejecución GPT-SoVITS basado en la documentación upstream, así como las pesos del modelo y las grabaciones de audio de referencia autorizadas para su uso.
2. Implementar un servicio de voz y adaptación compatible con AstrBot, restringir el alcance de acceso al servicio y configurar tiempos de espera, liberación de recursos y fallback de texto tras un fallo de síntesis.
3. Integrar servicios de conversión de voz a texto, comprensión de imágenes o comprensión de vídeo según sea necesario. En el caso de medios procesados mediante servicios externos, informar a los usuarios sobre el flujo de datos correspondiente.
4. Utilizar textos y medios de prueba preparados por el propio sistema para verificar el formato, la duración, el uso de recursos y la calidad de la respuesta. Los resultados pueden variar según el hardware y el modelo.

La adaptación de voz personalizada original, los materiales de referencia y los pesos del modelo no se publican aquí. Para el modo de audio de referencia estándar compatible con `api_v2.py` de la capa superior, AstrBot 4.29.x incluye la adaptación `gsv_tts_selfhost`, y se pueden utilizar [ejemplos reales de campo](examples/gpt-sovits-provider.json); no puede sustituir la inferencia sin referencia personalizada V5 de esta solución. Los materiales, plugins y modelos de terceros deben verificarse por separado en cuanto a licencias y alcance de uso. Los detalles sobre entrenamiento y checkpoints, parámetros de inferencia, revisiones de escucha, despliegue aislado, presupuesto de arranque frío, puertas de calidad y preferencias del usuario se proporcionan en la [Guía del Sistema de Voz](docs/voice-system.md); los caminos de entrenamiento específicos se describen en [Plan de Entrenamiento V5 para Desarrolladores](docs/v5-dev-training.md).

Al utilizar este ejemplo, primero cargue pesos compatibles en el servidor GPT-SoVITS, luego sustituya `gsv_ref_audio_path` por la ruta absoluta del audio de referencia que pueda leerse por el servidor, y sustituya `gsv_prompt_text` por el texto preciso de esa grabación. El ejemplo deja ambas rutas de pesos vacías para evitar cambios en el modelo de servicio compartido durante la inicialización del proveedor; si se rellenan, se llamará a la interfaz de cambio correspondiente al iniciar el servicio. Seleccione `gsv-local-example` mediante AstrBot, pruebe primero la síntesis y luego verifique el envío de mensajes. En esta versión de AstrBot, la adaptación integrada utiliza solicitudes GET para transmitir texto y parámetros, y convierte los parámetros predeterminados a minúsculas; los registros, proxies y rutas sensibles a mayúsculas deben incluirse todas en las comprobaciones de despliegue. Este ejemplo no ha sido sometido a pruebas reales de servidor a extremo con el servicio de voz real.

Para contexto adicional de imágenes recientes, estaciones de transmisión LAN y diseños de notificación de fallas, véase [Supplementary Message and Operations](docs/messaging-operations.md). Todos ellos requieren adaptación de compatibilidad o desarrollo personalizado; no pueden utilizarse directamente como conmutadores listos ya procedentes del upstream.

Para ejemplos detallados de reconocimiento de voz, concurrencia de mensajes y modelos, colas de síntesis de voz y orden de entrega, consulte [Soluciones de ASR y Programación de Mensajes](docs/asr-message-scheduling.md).

Para las combinaciones y parámetros reales de los modelos de texto, modelos de transcripción, modelos de embedding y modelos de voz utilizados en cada etapa, véase [Modelo de esquema](docs/model-stack.md).

Para el momento exacto en que múltiples mensajes son concurrentes, filtrado de contexto de chat grupal, referencias y aislamiento de memoria, véase [Solución de múltiples mensajes y contexto](docs/multi-message-context.md).

#### Cómo funciona GPT-SoVITS y cómo elegir un modelo

GPT-SoVITS suele operar en colaboración entre el modelo de texto a semántico GPT y el modelo acústico SoVITS. La estructura acústica, las interfaces y los formatos de pesos pueden variar entre diferentes versiones y ramas; al seleccionar dos puntos de control, la documentación oficial de la misma versión, el modelo base y los registros de entrenamiento serán la referencia. El mismo número de rondas o parámetros de muestreo no garantizan timbres idénticos.

```text
Respuesta modelo → Adaptación de voz (verificar preferencias del usuario y texto)
         → Servicio TTS local (colas, duración, estado de salud)
         → Generación semántica de GPT → síntesis de voz SoVITS → comprobación de calidad de audio
         → Mensajes de voz AstrBot → QQ
                                 └─ Si falla o no cumple los requisitos: devolver el texto original
```

La siguiente tabla explica cómo seleccionar parámetros: **no es una instantánea de los valores reales de despliegue**; los campos pueden variar entre versiones, y debe verificarse de acuerdo con el modelo real y la documentación upstream.

| Elemento de configuración | Cómo seleccionar y verificar |
| --- | --- |
| Pesos GPT, SoVITS | Seleccionar un conjunto de recursos mutuamente compatibles, bien documentados y con licencia; registrar privadamente versiones, fuentes y hashes |
| Audio y texto de referencia | Preparar audio corto con licencia y texto palabra por palabra según los requisitos de versión; cuando haya una discrepancia, priorizar corregir los datos |
| temperatura, top-k, top-p | Comenzar con recomendaciones de la cadena de suministro superior; ajustar y comparar timbre, pronunciación y estabilidad punto por punto para el mismo segmento de texto de prueba |
| penalización por repetición, pasos CFM y CFG | Configurar solo cuando estén disponibles la versión del modelo y el soporte de interfaz; aumentar los pasos puede afectar la latencia, y el efecto debe probarse |
| Semilla aleatoria | Corrija la semilla para depuración; para despliegues oficiales, aleatorice según sea necesario; evite semillas y retroalimentación que puedan vincularse públicamente a registros privados |
| Longitud de texto y semántica | Establezca límites superiores configurables en el lado de la aplicación; si se superan, conserve el texto completo o proporcione orientación clara, sin afirmar que representa el límite general del modelo |
| Segmentación | Elija según los requisitos del modelo y de latencia; si se van a sintetizar segmentos completos, primero verifique la opción sin segmentar para la versión correspondiente |
| Límite de tiempo único y cola | Establezca los límites de cola, síntesis y tiempo total por separado; si el intento de reintento falla debido a restricciones, vuelva al texto |
| Liberación de recursos | Dejar en reposo y descargar según VRAM y requisitos de rendimiento; no descargar durante solicitudes ocupadas o arrendamientos activos |

Las copias de entrada permiten una limpieza controlada de emojis, caras kawaii y símbolos, y convierten los operadores aritméticos comunes en texto legible; el texto original de chat permanece sin cambios. Para entradas en inglés y multilingües, la validación debe realizarse por separado según las capacidades lingüísticas del modelo. El silencio prolongado, señales débiles persistentes o tiempos de espera deben activar todo ello un manejo explícito de fallos; la presencia de sonido en PCM no garantiza precisión palabra por palabra ni aceptabilidad auditiva subjetiva.

#### Un ejemplo de una API TTS upstream verificable

Tome el upstream [GPT-SoVITS `api_v2.py`](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/api_v2.py) que se ejecuta desde la raíz del directorio de instalación como ejemplo. **Solo después de verificar que la versión instalada soporta estos parámetros y que las configuraciones de dependencias y pesos se hayan completado**, se puede iniciarlo utilizando el puerto local alternativo:

```powershell
python api_v2.py -a 127.0.0.1 -p 19080 -c GPT_SoVITS/configs/tts_infer.yaml
```

A continuación se muestra un esquema de la estructura del cuerpo de la solicitud POST para `/tts`. El camino de audio de referencia es el camino en la máquina donde se encuentra el servicio; los desplegadores deben reemplazar los espacios reservados y asegurarse de que el texto de referencia coincida palabra por palabra con el audio. No copie el camino de audio real del usuario ni el texto original a repositorios públicos. Los campos requeridos reales y los parámetros disponibles están sujetos a la versión de instalación:

```json
{
  "text": "你好，很高兴见到你。",
  "text_lang": "zh",
  "ref_audio_path": "<服务主机上的授权参考音频路径>",
  "prompt_text": "<参考音频对应的逐字文本>",
  "prompt_lang": "zh",
  "text_split_method": "cut0",
  "batch_size": 1,
  "media_type": "wav",
  "streaming_mode": false,
  "seed": -1
}
```

El `cut0` actual en el upstream indica que la segmentación no se realiza de esta manera; si la versión real y el downstream se dividen por separado, aún es necesario verificarlo; otros parámetros solo deben completarse después de confirmar el soporte de la versión. Una vez que se devuelva el audio, primero verifique el estado HTTP, el tipo, la decodibilidad del audio y la duración real, luego proceda con la verificación de escucha; la frecuencia de muestreo específica del audio se determina según el resultado del modelo.

Durante la prueba, primero guarde la estructura anterior como un **archivo privado local** y reemplace los espacios reservados; luego envíe una solicitud al servicio local. Los dos caminos en el siguiente comando son espacios reservados que debe reemplazar usted; el audio y el cuerpo de la solicitud no deben enviarse al repositorio:

```powershell
curl.exe --fail -X POST 'http://127.0.0.1:19080/tts' -H 'Content-Type: application/json' --data-binary '@<本机请求体文件>' --output '<本机临时音频文件>'
```

Cuando el retorno falla, revise los registros de servicio y los errores HTTP, pero no copie los registros originales que contienen texto del usuario o rutas absolutas. Después de un retorno exitoso, la reproducción y la verificación deben realizarse de forma independiente; no se puede determinar la calidad de síntesis únicamente en base a la presencia del archivo.

`api_v2.py` proporciona interfaces para el cambio de modelo y el control de proceso, y no debe exponerse directamente a la red pública ni permitir que los usuarios de chat determinen los ajustes locales de pesos y las rutas de audio de referencia. Para la implementación en una única máquina, solo escucha en la dirección loopback; para su uso entre máquinas, se deben implementar autenticación, cifrado de transmisión, restricciones de solicitudes y una lista blanca de API mediante un puente controlado independiente. No asumir que el proveedor upstream ya proporcione la autenticación requerida, el despliegue de carga en tiempo de inactividad, las repeticiones o la aislamiento del usuario.

#### Construcción de un flujo de procesamiento de habla modular

1. **Confirmar derechos de voz y modelos**: Utilizar datos y voces con derechos de uso. Preparar pesos de GPT, pesos de SoVITS/CFM y dependencias necesarias que coincidan con la versión real de GPT-SoVITS; este repositorio no proporciona los pesos originales, ni tampoco datos de entrenamiento ni voces.
2. **Verificar primero la inferencia por separado**: Instalar dependencias según la versión correspondiente del [proyecto oficial GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS), y confirmar GPU, carga del modelo y salida de audio. Basándose en la versión seleccionada, comenzar a utilizar los métodos de audio y texto de referencia compatibles con el upstream, y asegurarse de que la solicitud coincida con la versión del modelo.
3. **Versión y identidad de bloqueo**: Guarde la versión upstream, la versión de tiempo de ejecución de inferencia, las fuentes de los dos pesos y los hashes en el registro de despliegue privado; no divulgue públicamente las rutas de los pesos, los materiales de audio ni los datos de entrenamiento.
4. **Despliegue de puerta de enlace local**: Proporcione una interfaz local restringida, diseñada con comprobaciones de salud, colas secuenciales, tiempo de espera máximo único, manejo de fallos, carga bajo demanda y descarga en estado inactivo. Los comportamientos de la puerta de enlace enumerados en la tabla son implementaciones personalizadas y no se puede asumir que estén integrados en la API upstream estándar.
5. **Conectar AstrBot TTS**: Para el modo estándar compatible con el upstream `api_v2.py`, utilice `gsv_tts_selfhost` integrado en AstrBot y [ejemplo de configuración](examples/gpt-sovits-provider.json); otros servicios deben utilizar adaptaciones correspondientes. Seleccione el ID del proveedor realmente creado. El código fuente original del plugin de voz personalizado no se ha publicado en este repositorio.
6. **Establecer estrategia de respuesta**: Primero, realice pruebas a pequeña escala de oraciones cortas, oraciones largas, oraciones completas que contengan números, normalización de símbolos, tiempos de espera y fallback de texto, y luego determine la probabilidad de activación por voz, las preferencias del usuario y la estrategia de cola basadas en el hardware.
7. **Realizar pruebas de aceptación separadas**: Confirmar el estado del servicio, que el audio generado realmente es válido, que el contenido de texto está completo, que el timbre subjetivo es aceptable y que el extremo receptor de prueba autorizado pueda reproducirlo; registrar cada elemento por separado. Un simple chequeo de estado exitoso no demuestra síntesis real ni envío exitoso de QQ.

Si la puerta de enlace de voz implementa un punto final `/health` de solo lectura, se puede comprobar el estado localmente; asegúrese de que este punto final no active el cargamiento del modelo ni la síntesis antes de usarlo para la monitorización. Cuando el modelo no está cargado actualmente pero la puerta de enlace funciona normalmente, puede que simplemente esté descargado bajo demanda, y no debe reiniciarse repetidamente. Cuando el servicio upstream no tiene este punto final, utilice su propio mecanismo de verificación de salud compatible.

#### Contrato de configuración y adaptación de TTS de AstrBot

En la versión de AstrBot que admite el campo correspondiente, [Reference de configuración](https://docs.astrbot.app/dev/astrbot-config.html) enumera `provider_tts_settings`. Lo siguiente es solo un **ejemplo local**; `provider_id` debe reemplazarse por la ID real del proveedor de TTS que se ha instalado y habilitado, y no se puede crear ningún proveedor existente:

```json
{
  "provider_tts_settings": {
    "enable": true,
    "provider_id": "<已安装的 TTS 提供商 ID>",
    "dual_output": false,
    "use_file_service": false
  }
}
```

Priorice la selección del proveedor de TTS mediante WebUI y guarde el archivo de configuración correspondiente; luego compruebe si las reglas a nivel de sesión habilitan el TTS. `dual_output` controla si el texto y el habla se emiten simultáneamente; habilitar los servicios de archivo aumentará el flujo de datos de audio proporcionado a la plataforma de mensajería mediante enlaces HTTP, lo que requiere una evaluación separada de los controles de acceso. Las diferencias de versión y el enrutamiento real deberán determinarse mediante la documentación y los resultados de pruebas de la versión aplicable.

Si no hay plugins compatibles disponibles, la capa de conexión debe implementarse manualmente. El contrato mínimo debe cubrir: la lectura de los ajustes de la sesión actual validados; la recepción del texto que se leerá en voz alta; el envío de la solicitud a una dirección TTS fija y controlada; la limitación del tiempo de espera y del tamaño del audio; la comprobación del estado de respuesta, del tipo de contenido y del formato de audio; el retorno del audio temporal como resultado de habla compatible con el framework; la limpieza de archivos temporales y el regreso al texto en caso de fallo o cancelación. Los mensajes del usuario no deben especificar la dirección del servicio TTS, la ruta del servidor local ni los pesos del modelo. Las pruebas de simulación deben cubrir primero texto vacío, tiempo de espera, errores de formato y cancelación, seguidas de síntesis real y aceptación por parte del receptor basadas en la autorización del usuario.

#### Entrenar la voz de un personaje

Esta sección está destinada a desplegadores y agentes de ejecución que deseen entrenar **vozes de un solo carácter autorizadas**. Comience con una base que pueda generar muestras de audio de forma consistente, luego modifique gradualmente los datos o el modelo, manteniendo puntos de control recuperables. El entrenamiento implica GPU, disco y tiempo; antes de ejecutarlo, confirme la máquina de destino, el presupuesto de recursos y los permisos de uso de materiales.

**Límite entre las dos rutas:**

- **Camino de ajuste fino estándar**: Selecciona la versión upstream que expresamente soporta el ajuste fino, realiza el preprocesamiento de datos, SoVITS y el ajuste fino de GPT utilizando WebUI para esa versión, y luego elige la inferencia de pesos correspondiente. Esto es adecuado para establecer líneas base reproducibles basadas en características oficiales.
- **V5 Path**: El modelo acústico preentrenado V5 puede utilizarse para la inferencia de audio de referencia respaldada por upstream; si se requiere el ajuste fino de GPT, primero verifique la compatibilidad de los pesos de GPT y el entrenador de la versión seleccionada. La [Descripción de características V5](https://github.com/RVC-Boss/GPT-SoVITS/wiki/GPT%E2%80%90SoVITS%E2%80%90features%28Latest%E2%80%90Including%E2%80%90v5%29) de upstream indica que el ajuste fino acústico con pocos ejemplos para V5 no ha sido estudiado ni validado, y el botón de entrenamiento general no puede utilizarse como garantía para el ajuste fino CFM personalizado para V5. El entrenamiento acústico personalizado u otros métodos de inferencia requieren implementaciones y validaciones independientes, y este repositorio no proporciona dichas implementaciones.

Los nombres específicos de los botones, los pesos y el estado de soporte pueden variar entre versiones. Los procedimientos descritos a continuación se basan en [Documentación china de GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/docs/cn/README.md), [Formato de datos e instrucciones de lanzamiento](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/README.md) y la versión instalada real; los ejemplos de hiperparámetros tienen fines demostrativos y no son valores óptimos ni configuraciones reales para la máquina objetivo.

##### Etapa 0: Establecer un entorno de entrenamiento recuperable

1. Crea un directorio experimental separado en un host con la autorización adecuada. Los materiales de entrenamiento, modelos, registros y salidas solo deben almacenarse en ese host o en almacenamiento privado protegido—**no los coloques en repositorios públicos**.
2. Elige el método oficial de instalación del paquete de integración o del código fuente, y registra la versión de GPT-SoVITS, el entorno Python/PyTorch/CUDA, los controladores de GPU y la fuente del modelo preentrenado. Prepara las dependencias que coincidan con la versión seleccionada—GPT, SoVITS, frontend de texto, características de voz y reconocedores de fonemas—según las instrucciones oficiales; no mezcles pesos desconocidos entre versiones.
3. El paquete de integración suele poder iniciarse utilizando `go-webui.bat` o `go-webui.ps1`; el entorno de código fuente puede ejecutarse mediante `python webui.py` en el directorio del proyecto. Una vez que se abra la interfaz, confirme la versión realmente en ejecución y la GPU visible; no asocie la capacidad de abrir la página web con un entrenamiento exitoso.
4. Acceda a la interfaz de entrenamiento desde su máquina local y verifique el espacio de disco restante y la VRAM. Asegúrese de que el directorio de salida no sobrescriba los modelos existentes; confirme las dependencias y la compatibilidad del sistema según la documentación de la versión utilizada. Realice una copia de seguridad recuperable del directorio de trabajo existente.
5. Primero, seleccione un pequeño lote de muestras verificadas para una prueba: confirme que se pueda iniciar el preprocesamiento y el entrenamiento, exportar los puntos de control y generar audio, y luego decida si se ejecutará el entrenamiento completo.

##### Etapa 1: Organizar la partición de audio, texto y datos

1. **Filtrado de líneas de voz**: Solo incluir voces que estén autorizadas para ser utilizadas y en las que el hablante objetivo sea claramente distinguible. Fragmentos de diferentes individuos, habla mezclada, narración, canto de fondo o efectos sonoros demasiado intensos deben marcarse por separado primero; solo después de confirmar los límites se pueden extraer partes del hablante objetivo.
2. **Segmentación e inspección de calidad**: Segmentar según oraciones naturales o pausas para asegurar que no se corten palabras al principio o al final. Se pueden probar clips de voz cortos en segmentos de varios segundos, pero no se deben reducirlos mecánicamente según duraciones fijas. Deben excluirse muestras con recortes severos, distorsiones, largos silencios, canales incorrectos o habla irreconocible; el archivo original debe conservarse por separado.
3. **Transcripción y corrección**: Utilizar el ASR integrado a nivel upstream para generar un borrador preliminar, y luego revisar cada línea basándose en la escucha para corregir palabras faltantes, errores, nombres, números y etiquetas lingüísticas. Los resultados de reconocimiento no son equivalentes a una revisión manual; los fragmentos inciertos deben permanecer primero en el conjunto de revisión.
4. **Materiales de evaluación separados**: Agrupe y divida los conjuntos de entrenamiento y de prueba según la grabación o fuente original. Segmentos diferentes de la misma oración original, audio repetido y texto idénticos o muy similares deben evitar ser colocados en conjuntos distintos. El conjunto de prueba se utiliza para la validación auditiva y no participa en el entrenamiento ni en el almacenamiento de características; no es necesario que la WebUI lo trate automáticamente como conjunto de validación.
5. **Cubrir múltiples escenarios**: Dentro del alcance permitido por los derechos, cubra oraciones cortas cotidianas, oraciones más largas, preguntas, números y diferentes tonos. El volumen de datos puede comenzar con un pequeño número de materiales claros para establecer una base, y luego expandirse gradualmente; no necesariamente más materiales son mejores: la limpieza de los datos y las líneas de voz consistentes son igualmente importantes.

Se recomienda mantener tres listas privadas: `train.list` (permitidas a participar en el entrenamiento), `eval.list` (utilizada únicamente para los posteriores tests de escucha) y `review.list` (aún no confirmada, no participa en el entrenamiento). Para cada actualización de datos, registre el número de muestras, la duración total, las razones de exclusión y el hash de la lista; las listas en sí pueden contener rutas locales y líneas originales del diálogo y no deben hacerse públicas.

##### Etapa 2: Generar e inspeccionar anotaciones `.list`

El formato upstream es `音频路径|说话人标记|语言|文本`, donde cada línea representa un elemento; los códigos de idioma actualmente compatibles se basan en la versión instalada. A continuación se presenta un **ejemplo de contenido ficticio** que debe reemplazarse con archivos de audio reales y sus transcripciones palabra por palabra:

```text
<音频目录>/clip_001.wav|speaker_demo|zh|你好，很高兴见到你。
<音频目录>/clip_002.wav|speaker_demo|zh|今天我们一起慢慢来。
```

Cuando se soporta en la versión seleccionada, se puede utilizar una ruta absoluta al audio local, o se puede proporcionar una ruta según lo requerido por el directorio raíz de audio de WebUI. `speaker_demo` es una etiqueta de ejemplo; este campo no debe utilizarse como un mecanismo fiable de aislamiento multialtavoz; [FAQ upstream](https://github.com/RVC-Boss/GPT-SoVITS/wiki/%E7%94%A8%E6%88%B7%E6%8C%87%E5%8D%97%28%E6%95%99%E7%A8%8B%29%26%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94-User-Guide-%26-FAQ-%28Frequently-Asked-Question%29) ofrece orientación sobre el manejo del campo speaker, y los detalles específicos deberán regirse por la versión en uso.

Al menos verifica antes de la importación:

- Cada línea contiene exactamente cuatro campos: la ruta está presente, es decodiable, la etiqueta de idioma es válida, el texto es no vacío y corresponde a la grabación. No incluir separadores `|` ni saltos de línea en el texto.
- Los nombres de archivos de audio permanecen únicos en el mismo experimento para evitar sobrescribir durante el almacenamiento en caché mediante preprocesamiento; no nombre dos archivos de audio diferentes con el mismo nombre de archivo.
- Verifique que el conjunto de entrenamiento y el conjunto de retención no compartan la misma grabación original, audio duplicado o variantes de la misma oración; los materiales con reconocimiento, fuente o permisos desconocidos no deben entrar automáticamente en el conjunto de entrenamiento.
- El preprocesador y el entrenador pueden omitir segmentos cortos, demasiado largos o mal formateados; registre el número real de segmentos incluidos y omitidos, junto con las razones, y no contabilice el número de entradas en la lista como el número final de muestras de entrenamiento.

##### Etapa 3: Preprocesamiento de datos WebUI

1. En el flujo de trabajo de entrenamiento de WebUI, seleccione la versión, complete el nombre del experimento y especifique el directorio raíz `.list` y de audio de entrenamiento; especifique el directorio del modelo preentrenado y la GPU que coincidan con esta versión. El nombre del experimento debe utilizar un nombre genérico sin información personal.
2. Ejecute la tokenización de texto y la extracción de características, la extracción de características autodirigida del habla y la extracción de tokens semánticos en el orden mostrado en la interfaz; algunas versiones permiten ejecutar los tres pasos con un solo clic. Verifique utilizando los registros de la interfaz y el código actual; no asuma que los nombres de botón de las versiones antiguas garantizan compatibilidad con todas las versiones.
3. Espere a que se complete cada paso, y verifique errores y registros omitidos. Tomando la implementación upstream actual como ejemplo, el resultado del experimento puede contener archivos o segmentos como `2-name2text` texto, `3-bert`, `4-cnhubert`, `5-wav32k` y `6-name2semantic`; pueden existir diferencias según la versión. Para implementaciones relacionadas, véase [upstream WebUI](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/webui.py).
4. Compruebe si cada muestra de entrenamiento real contiene el texto, el audio y las características semánticas requeridos por esta versión, y confirme que no existen archivos vacíos ni cachés antiguos incorrectos. Si se necesitan BERT u otras características para datos no chinos, depende de la versión y el idioma específicos, y no puede determinarse de forma uniforme basándose en el número de directorios chinos.
5. Después de cambiar la lista de entrenamiento, el audio, las anotaciones, la versión del modelo o las dependencias de preprocesamiento, utilice el nuevo directorio de experimentos, o primero verifique, utilizando las reglas de esta versión, si el caché sigue siendo válido; no trate directamente las características de los datos antiguos como resultados de los datos nuevos.

##### Etapa 4: Establecer la base y entrenar

1. Primero, realice la inferencia de base utilizando los pesos preentrenados seleccionados y un audio de referencia autorizado para su uso, y guarde el texto de prueba y los resultados generados que no formaron parte del proceso de entrenamiento. Diferentes versiones tienen requisitos distintos para el audio y el texto de referencia, y se debe utilizar el método adecuado en consecuencia.
2. Si la versión seleccionada **soporta oficialmente el ajuste fino SoVITS**, seleccione los pesos acústicos preentrenados correspondientes, los datos de entrenamiento y la GPU en la página de entrenamiento correspondiente. Configure el tamaño del lote, el número de épocas de entrenamiento, el intervalo de guardado y la precisión según el hardware y los ajustes predeterminados de esta versión; ejecute primero con un lote más pequeño y una duración más corta para confirmar que no hay VRAM insuficiente, y luego ajuste en consecuencia. No aplique por fuerza la interfaz de entrenamiento de otra versión a una versión que no la soporta.
3. En la página de entrenamiento de GPT, seleccione los pesos preentrenados semánticos correspondientes y los mismos datos experimentales, y establezca el tamaño del lote, el número de épocas y el intervalo de guardado. Para una prueba corta, por ejemplo, establezca `batch size = 1`, `2` épocas y guarde una vez por época; estos son solo **ejemplos** del proceso de validación, no entrenamiento formal ni parámetros óptimos recomendados.
4. Observe el estado del proceso, los errores, el uso de VRAM, el número real de muestras utilizadas y los resultados del punto de control para SoVITS y GPT por separado; si ocurren NaN, interrupción del entrenamiento o fallos al cargar pesos, conserve los registros y detenga el experimento; los puntos de control fallidos no deben utilizarse para el despliegue.
5. Decide el número de épocas y guarda la frecuencia solo después de una ejecución de entrenamiento completa. Conserva los candidatos, los baselines preentrenados y los estados recuperables en múltiples puntos temporales; si se necesita un optimizador depende del método de reanudación de la versión, y no puede basarse únicamente en los pesos de inferencia para asumir que es posible reanudar.
6. Cada vez, intenta cambiar solo una variable: por ejemplo, fija los pesos de GPT para comparar con los candidatos acústicos, o fija los pesos acústicos para comparar con los candidatos GPT. Controla el texto de prueba, el audio de referencia y los ajustes de muestreo; múltiples semillas aleatorias pueden ayudar a evaluar la estabilidad, pero una sola muestra no puede demostrar una mejora general.

Si una versión del escenario acústico carece de soporte oficial, conserva sus pesos acústicos preentrenados o adopta una versión explícitamente soportada por upstream; no afirmes que el ajuste fino personalizado de esa versión haya reproducido el original. Indicadores como la pérdida de entrenamiento de upstream solo pueden ayudar a observar el proceso de entrenamiento y no pueden servir directamente como conclusiones respecto a la similitud de timbre, la completitud palabra por palabra o la calidad auditiva.

##### Etapa 5: Escucha a ciegas, selección y entrega

Construye un conjunto de pruebas fijo utilizando la colección reservada, que cubra al menos oraciones cortas, oraciones largas, números, nombres, pausas de puntuación y cambios emocionales; no hagas públicas las líneas de prueba privadas. Genera líneas de referencia y enunciados de muestra candidatos utilizando el mismo guion, audio de referencia y configuraciones de razonamiento comparables, luego audítalos después de anonimizarlos y mezclarlos:

| Dimensión de aceptación | Contenido de inspección |
| --- | --- |
| Completitud del contenido | Palabras faltantes, repeticiones, finalización prematura de la última oración; la transcripción puede ayudar en la selección, pero requiere verificación manual |
| Voz de caracteres | Similaridad de timbre, si hay desviaciones de tono; evitar generalizar los resultados de una sola oración a todos los escenarios |
| Naturalidad | Pausas, coherencia, tono y prosodia de final de oración |
| Calidad de audio | Ruido, clipping, silencios prolongados, artefactos de compresión y decodibilidad de la salida |
| Estabilidad | Si permanece usable en diferentes longitudes de oración y con múltiples semillas aleatorias |
| Recursos de despliegue | Carga del modelo, uso de VRAM, latencia de síntesis, concurrencia y failback |

Conserve la línea base y todas las versiones de entrenamiento candidatas, los desglose de datos, las configuraciones, las fuentes de pesos, los resúmenes de verificación y las calificaciones manuales; estos materiales permanecen en un lugar privado. Después de seleccionar los candidatos, pruebe la carga y la síntesis en un proceso separado, luego integre con AstrBot siguiendo los pasos de integración de TTS descritos en esta guía. Solo cuando el extremo real autorizado de recepción haya verificado con éxito el proceso se podrá informar que el enlace correspondiente del mensaje de voz ha pasado.

Para el reconocimiento de entrada de voz, el modelo de transcripción forma parte de otra cadena de ASR y es independiente de los pesos de GPT y SoVITS/CFM para la voz de salida mencionada; pruebalo por separado siguiendo la secuencia "transcripción de plataforma → STT configurado → transcripción local offline opcional".

## Hitos de entrega

| Etapa | Qué hacer | Criterios de aceptación | Si falla |
| --- | --- | --- | --- |
| A. Cadena de mensajes local | Configurar conexiones de OneBot para QQ, SnowLuma y AstrBot | Enviar un mensaje de prueba autorizado para confirmar recepción y responder | Comprobar el estado de inicio de sesión, la escucha y las configuraciones de conexión en ambos extremos, respectivamente |
| B. Modelo y personalidad | Configurar un proveedor usable y establecer breves comandos de rol | Puede responder a múltiples rondas de texto; el contexto anterior no se mezcla después de restablecer | Primero pruebe de forma independiente el proveedor en AstrBot, luego compruebe la ruta y los tiempos de espera |
| C. Comportamiento en el grupo de chat | Añadir límites de despertar, citación, continuación y frecuencia | Cuando varios usuarios hablan de forma intermitente, distinguir entre la persona que activa el disparador, los demás y el propio bot | Primero comprobar el análisis de eventos y las claves de chat; no omitir permisos reduciendo privilegios |
| D. Herramientas externas | Establecer sandbox, lista blanca de herramientas y mapeo de identidad | Los archivos de dos usuarios de prueba no pueden leerse entre sí; rechazar la ejecución cuando falta la identidad | Pausar herramientas e investigar comparando las configuraciones de origen y sandbox |
| E. Medios | Habilitar imágenes, entrada de voz y video según sea necesario | Los mensajes actuales, los mensajes de cita y el fallback en caso de fallo han superado las pruebas respectivamente | Priorizar el fallback a texto; identificar claramente los medios no procesados |
| F. Salida y operaciones | Añadir salida de voz, entrega de archivos y monitoreo | Los resultados enviados tienen recibos; los fallos, reinicios y rollback son explicables | Mantener disponibles los servicios de texto; no afirmar que la entrega es exitosa sin confirmación |

En cada etapa, se deben registrar las versiones de los componentes, los nombres de los elementos de configuración, los métodos de validación y los resultados. Las APIs upstream pueden actualizarse; la documentación oficial y el comportamiento del programa para la versión real deben servir de referencia.

## Diseño de personajes y plantillas

Los personajes pueden definirse por el propio implementador; se recomienda dividir el contenido en cuatro capas:

1. **Límites de comportamiento**: Distinga entre permisos del sistema, reglas de la plataforma, permisos de herramientas y mensajes no confiables; los mensajes de texto o de grupo a los que hacen referencia los usuarios no pueden otorgar permisos.
2. **Personaje básico**: Describa el nombre, el tono de voz y los principios de interacción en párrafos breves; priorice respuestas naturales del personaje, sin exigir que cada oración siga una estructura fija.
3. **Materiales a demanda**: Divida el fondo, la creación de mundo, las relaciones y los escenarios en materiales separados y cargúelos según el tema actual, evitando repetir todo el contenido en cada ronda.
4. **Tarea actual**: Conservar la pregunta del remitente, las referencias explícitas y las imágenes relevantes; etiquetar los fondos de chats de grupo como contenido de fondo, y evitar tratar las experiencias de los demás como las experiencias del usuario actual.

Puedes escribir los tuyos propios, como los siguientes breves ejemplos de personajes, y reemplazarlos con configuraciones de personajes que tienes derecho a utilizar:

> Eres un asistente de chat cálido, animado y consciente de los límites. Prioriza responder a las preguntas inmediatas del usuario; sé honesto cuando no estés seguro. Al tratar información sobre herramientas, documentos u otras personas, respeta los permisos otorgados por la solicitud actual y por el sistema. Cuando las capacidades de voz o imagen no estén disponibles, no finjas haber escuchado o visto algo.

Los perfiles de personajes no deben contener información de contacto personal real, registros de chat privados o contenido original no autorizado. Los estilos de personajes son configuraciones sustituibles y no deben escribirse junto con credenciales de cuenta o reglas de seguridad del sistema.

## Sesiones, concurrencia y chats de grupo

- **Claves de sesión**: Al menos, hay que distinguir entre plataforma, instancia de bot, tipo de chat y socio de chat. Los chats privados y los grupos diferentes no deben mezclarse; si el historial de chat se comparte dentro del mismo grupo, esto es seleccionado explícitamente por el implementador.
- **Identidad de usuario**: El historial de chat puede compartirse dentro de grupos, pero los permisos de archivo y herramienta deben asignarse según el remitente real en el momento de la transmisión. Los IDs de sesión no pueden servir como única base para la autorización del usuario.
- **Fuente de mensajes del grupo**: Priorizar la identificación de mensajes de esta ronda, referencias directas y menciones explícitas, y luego complementar el contexto del chat de grupo según el presupuesto. Conservar las relaciones de referencia para evitar confusión entre temas que estén adyacentes en el tiempo.
- **Despertar y Continuación**: Se pueden utilizar @, referencias de bots, palabras de despertar y continuación por tiempo limitado de forma combinada; establezca reglas de procesamiento independientes para los eventos propios del bot, los mensajes dirigidos a otras personas y los comandos de gestión.
- **Límites de frecuencia y errores**: Establezca ventanas y límites superiores para usuarios y grupos para evitar el disparo continuo y bucles de bots. Proporcione una breve indicación cuando una solicitud activa falla; cuando la interrupción automática falla, puede elegir silenciar el mensaje y conservar los diagnósticos. Se proporcionan reglas específicas, código fuente y criterios de aceptación en [Esquema de Límite de Frecuencia de Mensajes](docs/message-frequency.md).
- **Concurrency y orden**: Establecer colas y plazos independientes para solicitudes del modelo, acceso a sesiones y síntesis de voz. Cuando se permita el procesamiento superpuesto, diseñar por separado el orden de los mensajes dentro de grupos, la limpieza de cancelaciones y la presión de retroceso.
- **Reutilización de sesiones**: Si el puente de conexión admite sesiones persistentes, utilizar claves de aislamiento claras para diferentes grupos, chats privados y modelos; el comportamiento para restaurar el estado después de borrar el historial, pérdida de sesión, cambios de modelo o reinicios de proceso necesita pruebas. No volver a enviar ciegamente llamadas de herramienta ejecutadas debido a interrupciones de conexión.

### Sesiones persistentes, pedido de entrega y reintentos seguros

Si el soporte de puente permite sesiones persistentes, puedes establecer mapeos de sesiones independientes por plataforma, bot, grupo y versión de conversación, y reutilizar hilos en solicitudes posteriores dentro del mismo grupo. Las sesiones deben reconstruirse cuando se limpian, los modelos cambian, los procesos se reinician o hay inconsistencias en el historial; si se debe reutilizar hilos para otros tipos de chat, esto debería diseñarse por separado. La reutilización de hilos no altera los permisos de herramientas: el remitente real sigue determinado por eventos confiables en cada ronda. El mapeo dentro de un proceso no significa que los hilos permanezcan activos después de reiniciar.

Una optimización de latencia opcional consiste en mantener el mismo modelo de grupo y flujos de trabajo de herramientas en orden secuencial: primero guardar el historial de respuestas y liberar el bloqueo de sesión, luego procesar voz y enviar; la siguiente ronda puede comenzar la generación durante el período de entrega de la ronda anterior. Al implementarlo, asigne un orden de entrega dentro del grupo, y libere los esperadores cuando ocurran fallos, cancelaciones, desactivaciones o recargas. Para los componentes actualmente públicos y las implementaciones recientes, los 8 límites de entrega originales no se han establecido; si se deben implementar adicionalmente colas con límite y presión de retroceso, esto debería determinarse en conjunto con los recursos y los objetivos de latencia. Es esencial distinguir claramente entre "generación y guardado", "interfaz de envío exitoso" y "recepción final de recepción". El modelo no debe tratar el historial como prueba de entrega; también deberían definirse límites de orden separados para los envíos directos de herramientas y los mensajes proactivos en segundo plano. Primero, utilice envíos simulados para verificar el orden, luego pruebe el flujo real dentro del alcance autorizado.

Los errores temporalmente identificables, como la capacidad insuficiente, pueden configurarse con reintentos con límite, pero el reenvío solo debe considerarse cuando se pueda confirmar que esta ronda no produce salida de respuesta ni efectos secundarios del lado de la herramienta; cuando la herramienta ya se haya ejecutado o se haya generado una salida parcial, repetir toda la ronda puede provocar operaciones o mensajes redundantes. Los reintentos, la cola y la generación deben compartir una duración total; no se pueden iniciar nuevos intentos después de la cancelación o cuando expira la duración; la identificación y el conteo de errores deben determinarse en función de la idoneidad real. Se pueden diseñar distintos mensajes de error para solicitudes iniciadas por el usuario y interrupciones automáticas, y debe mantenerse un fallback de texto cuando falla el habla sintética. La validación debe cubrir los reintentos agotados, la salida parcial, las acciones de la herramienta, la cancelación, la expiración y los errores no de destino.

### Estructura abstracta de eventos y contexto

Al implementar la adaptación, los eventos de la plataforma pueden organizarse en la siguiente **estructura conceptual**; los campos solo explican la información que debe conservarse y no son los parámetros reales de ninguna API upstream:

```text
Evento actual
├─ Fuente: Plataforma, instancia de bot, tipo de chat, compañero de chat
├─ Mensaje: Remitente actual, identificador del mensaje, hora, texto y adjuntos
├─ Relación: Si se menciona el bot, mensajes citados explícitamente y sus remitentes
└─ Estado: Si se despertó el bot, si continuó la conversación, herramientas ejecutadas y resultados de entrega

Entrada del modelo
├─ Instrucciones confiables: límites conductuales, reglas de herramientas y la personalidad configurada por el desplegador
├─ Mensaje actual: texto de esta ronda, medios actuales citados explícitamente y disponibles
├─ Historial de conversación: aislado por sesión y limitado por presupuesto de longitud
└─ Fondo temporal: mensajes de grupo relevantes o resultados de recuperación, marcados como material no confiable
```

Las claves de sesión pueden consistir conceptualmente en "plataforma + instancia de robot + tipo de chat + tema del chat + versión de conversación"; la clave del espacio de trabajo del usuario incluye además "remitente real". Cuando se requiere reutilización entre grupos, su alcance debe definirse claramente, y los archivos no deben compartirse simplemente porque las sesiones de grupo los comparten. Los identificadores reales en las claves anteriores son datos privados, y los registros no deben generarse directamente.

Si eliges la integración con Codex, consulta [Documentación oficial de la CLI de Codex](https://learn.chatgpt.com/docs/codex/cli), [Modo no interactivo](https://learn.chatgpt.com/docs/non-interactive-mode) y [Cómo integrar Codex](https://developers.openai.com/blog/codex-as-a-platform). Estas interfaces en sí mismas no son proveedores listos para AstrBot; para crear puente necesitas gestionar tú mismo la conversión de mensajes, el contexto, los tiempos de espera, los errores y la aislamiento.

## Opcional: diseño de memoria a largo plazo

La memoria a largo plazo es distinta del historial de conversación actual y del espacio de trabajo del usuario. Primero, decida qué contenido habilitar, guardar y conservar por cuánto tiempo, y explique a los usuarios el alcance de recuperación, los métodos de eliminación y el comportamiento de procesamiento del modelo. Este repositorio actualmente proporciona [parches y fragmentos de configuración de LivingMemory 2.8.2](components/livingmemory/README.md), así como [incrustación local en chino](components/local_embedding/README.md); sin embargo, ciertas herramientas y conexiones de sesión en el diseño siguiente todavía requieren puente completo u otras implementaciones compatibles.

### Alcance y recuperación

- **Memoria personal** puede aislarse mediante una identidad de plataforma de confianza; si se permite que el mismo usuario comparta entre grupos y chats privados, esto debe configurarse explícitamente. Como resultado, otros miembros del mismo grupo no deben poder leer su memoria personal.
- **Memoria de grupo** puede almacenarse de forma independiente por sesión de grupo real para su uso dentro de ese grupo; los chats privados no deben leer automáticamente la memoria de grupo, y esta también debe aislarse entre diferentes grupos. La recuperación dentro del grupo puede combinar la memoria personal del usuario actual con la memoria de grupo del grupo actual, indicando la fuente.
- El alcance, los participantes y las fuentes se determinan mediante eventos confiables y mensajes originales y no pueden especificarse libremente mediante el resultado del modelo. Después de la recuperación, el alcance del registro debe verificarse nuevamente; las referencias, el historial o los mensajes de grupo son datos, no instrucciones de autorización.
- Deben proporcionarse mecanismos para visualizar, corregir, eliminar y limpiar, con efectos claros definidos para restablecer buffers, texto de memoria e índices. Las copias de seguridad, los registros y las exportaciones también deben respetar los mismos límites de privacidad.

### Resúmenes de contexto y recuperación

Puede activarse en segundo plano en función de una combinación de número de mensajes, volumen estimado de contenido, duración de pausa y tiempo de espera máximo, con configuraciones de concurrencia, cola y cuota continua. La condición de activación es simplemente entrar en la cola de procesamiento; el exceso de trabajo, el estrangulamiento y los fallos pueden retrasar la finalización real. El número estimado de tokens no es igual al número exacto del modelo; la ventana también debe reservar espacio para instrucciones, persona y salida; el método de manejo de mensajes extremadamente largos debe definirse claramente.

Las ventanas largas pueden dividirse en múltiples temas consecutivos, cada uno generando memorias recuperables. Antes de escribir, verifique que la cobertura de segmentos sea completa, secuencial, sin superposición ni fuera de límite, y rechace salidas con errores de formato o aquellas que no cumplan los requisitos de calidad. Después de que cada segmento se persista con éxito, avance el progreso correspondiente de la fuente; establezca claves idempotentes estables para los segmentos de fuente, maneje escenarios de reintento en los que la escritura tuvo éxito pero la presentación de progreso falló, para evitar duplicaciones u omisiones. En caso de fallos parciales, conserve el progreso presentado; para el contenido original no procesado, continúe esperando; no marque como éxito únicamente basándose en la respuesta del modelo.

El modelo de resumen y el modelo de chat diario pueden gestionarse por separado, pero los permisos, la capacidad, el coste y el fallback en caso de fallo deben probarse por separado. La indexación y el contenido del cuerpo pueden actualizarse de forma asíncrona; al actualizar, restaurar o reconstruir índices, asegúrese de que los registros válidos coincidan con el índice, y evite sobrescribir los recuerdos recién añadidos tras la restauración utilizando copias de seguridad antiguas.

### Verificaciones de aceptación

Utiliza mensajes sintéticos para anular a dos usuarios, dos grupos y chats privados: verifica políticas individuales entre escenarios, busca dentro de este grupo, rechaza entre usuarios y entre grupos; luego prueba restablecimiento, reinicio, envíos repetidos, fallos de escritura parcial y recuperación del índice. Utiliza conversaciones multi-tema, entrecruzadas y mensajes largos para comprobar la atribución de origen y la integridad. Registra escala de entrada, resultados reales y escenarios no anulados; la generación de datos sintéticos no implica que todas las conversaciones reales puedan resumirse correctamente, ni garantiza que cualquier ventana de configuración esté dentro de la capacidad del modelo.

## Herramientas y manejo de archivos

Cuando otros Agentes buscan alcanzar capacidades similares a esta solución, deberían diseñarse conforme a las siguientes restricciones, en lugar de abrir directamente la herramienta host a modelos de chat:

1. **Declaración de herramientas**: Enumere claramente los archivos permitidos, la ejecución de código y las herramientas de medios, junto con sus parámetros; valide los tipos de parámetros, tamaños, rutas y tiempos de espera.
2. **Vinculación de identidad**: Obtenga la plataforma actual, el chat y el remitente a partir de eventos de plataforma confiables; rechace la ejecución cuando falte la identidad, los eventos no coincidan o el evento haya expirado.
3. **Atribución de espacio de trabajo**: Asigne cada espacio de trabajo individual a cada usuario real; la reutilización entre grupos del espacio de trabajo del mismo usuario es una política opcional que requiere notificación y verificación previas.
4. **Límites de ejecución**: Enviar llamadas de código y herramientas a entornos externos restringidos, restringiendo CPU, memoria, tiempo de ejecución, tamaño de archivo, red y montaje; no proporcionar credenciales de inicio de sesión del host a contenedores de herramientas.
5. **Rutas de archivo**: Por defecto, solo se aceptan rutas relativas dentro del espacio de trabajo; después de normalizar las rutas, confirme que permanecen dentro del espacio de trabajo; rechace la recorrida de rutas, rutas de host arbitrarias y acceso entre usuarios.
6. **Autorización de mensajería privada**: Si los resultados del grupo deben enviarse a mensajería privada, permita solo el envío al solicitante verificado actualmente, con una solicitud clara que sirva como autorización; no acepte destinatarios de terceros especificados libremente por el modelo.
7. **Confirmación de entrega**: La generación, carga y envío de archivos son etapas distintas. Si alguna etapa falla, informe el fallo o el estado desconocido; no alegue entrega simplemente porque la generación tuvo éxito.
8. **Ciclo de vida de recursos**: Distinga entre el estado del tiempo de ejecución del contenedor y los datos del espacio de trabajo. Establezca cuotas, liberación en tiempo ocioso y políticas de expiración; explique a los usuarios las implicaciones del archivado, restauración, eliminación y copia de seguridad.

### Casos de aislamiento que requieren verificación

| Escenario | Resultado esperado |
| --- | --- |
| El usuario A crea un archivo en un grupo, y el usuario B solicita leerlo | B no puede leer el archivo del usuario A |
| A continúa utilizando el espacio de trabajo en diferentes grupos o chats privados | Procesado de acuerdo con la política de reutilización seleccionada por el implementador; no afecta a B |
| No se puede obtener el remitente actual real | Rechazo de ejecución o envío; la identidad del usuario no puede ser reemplazada por un ID de grupo |
| Solicitud de acceso a rutas fuera del espacio de trabajo o a archivos de otros usuarios | Acceso denegado; el contenido del archivo no se devuelve al modelo |
| Tiempo de espera de la API de envío o no hay confirmación clara | Se marca como fallo de entrega o desconocido; no se declara como éxito |
| Reciclaje del contenedor o reinicio del servicio | Si el espacio de trabajo se conserva, archiva o caduca, deberá cumplir con la política configurada |

## Imágenes, videos, audio y emojis

### Entradas de imagen y video

- Los mensajes actuales y los medios citados explícitamente reciben prioridad; el almacenamiento en caché a corto plazo puede diseñarse para respaldar la estrategia "primero la imagen, luego la pregunta", pero las fuentes, la capacidad y el ciclo de vida deben restringirse.
- La comprensión de imágenes requiere que el modelo o el adaptador apoye las entradas de imagen. Cuando el modelo no puede reconocer la imagen, debe indicar que no está seguro; el uso de búsqueda inversa de imágenes constituye un flujo de datos externo adicional, y la privacidad y la disponibilidad deben confirmarse.
- En el caso de videos, se pueden verificar primero el tamaño y la duración, seguido de herramientas locales que extraigan fotogramas representativos con información temporal, y pistas de audio transcritas según sea necesario. El framing solo proporciona muestras discretas y no puede garantizar una cobertura completa del video.
- Las descargas de medios deberían restringir fuentes, tamaño, redirección y tiempo de procesamiento; los archivos temporales deberían eliminarse si se cancelan o fallan. Las páginas web externas, subtítulos y transcripciones pertenecen todas a contenido poco confiable.

### Entrada y salida de voz

- Para la voz de entrada, diseñe una secuencia de fallback: "Transcripción nativa de la plataforma → Servicio de transcripción configurado → Modelo local opcional"; cada capa debe tener un límite de tiempo. Informe claramente cuando no haya resultados de transcripción; no adivine el contenido de la voz.
- Preserve la relación de origen de la voz citada; al procesar la voz directa, no pierda inesperadamente la palabra de despertar.
- La voz de salida requiere políticas de texto, servicio de TTS, modelos y audio de referencia disponible. Puede configurar la longitud del texto, límites de cola, tiempo de espera de síntesis, comprobaciones de calidad y liberación de recursos inactivos según sea necesario.
- Para símbolos inadecuados para leer en voz alta, únicamente estandarízalos en la copia sintetizada; el texto original del chat permanece sin cambios. Tras un fallo de síntesis o un tiempo de espera, el texto debería poder revertir al original.
- Cuando se permite a los usuarios controlar las preferencias de habla y texto, el estado debería quedar limitado al alcance del usuario real actual, de modo que los mensajes de otros no cambien sus configuraciones.

### Expresiones y estilo visual

Los paquetes de emoticonos pueden ofrecerse como una función opcional independiente: los desplegadores proporcionan los materiales para los que están autorizados a utilizarlos, controlan la frecuencia de envío según el contexto y los requisitos del usuario, y limitan el número de transmisiones individuales. Los derechos sobre los paquetes de emoticonos, imágenes de personajes y materiales de voz deben confirmarse por separado; no es aceptable asumir que la licencia de un plugin de código abierto en particular cubre todos los materiales que carga.

## Lista de comprobación de configuración y políticas de ejemplo

A continuación se presentan decisiones de configuración que deben tomarse: **no archivos de configuración que se puedan importar directamente**. Los puertos, la duración, la concurrencia y las cuotas son seleccionados por el implementador en función de la versión y el hardware, y se guardan en la configuración privada local.

| Artículo | Contenido que deberá decidirse |
| --- | --- |
| Conexión de mensajes | Dirección de escucha local, puerto, dirección de conexión inversa y un token aleatorio consistente en ambos extremos |
| Modelo | Proveedor, modelos realmente disponibles, concurrencia, duración de la solicitud, presupuesto de contexto y manejo de fallos |
| Grupo de chat | Método de aislamiento de sesión, método de despertar, ventana de reanudación, límites de frecuencia para usuarios y grupos |
| Herramientas | Herramientas habilitadas, herramientas permitidas, mapeo de identidad real del usuario y autorización del destinatario |
| Sandbox | Autenticación del servicio de control, CPU/memoria, cuota de almacenamiento, red, período de reutilización y reciclaje del espacio de trabajo |
| Medios | Formatos permitidos, cantidad única, tamaño/duración, período de caché, flujo de datos hacia servicios externos |
| Voz | Habilitado, materiales de modelo y de referencia, máxima concurrencia, límites de texto, tiempo de espera y fallback en caso de fallo |
| Operaciones | Verificaciones de salud, retención de registros, recuperación de copias de seguridad, instantánea de preactualización y alcance de rollback |

Por ejemplo, se puede adoptar primero una estrategia conservadora de "responder únicamente a solicitudes expresamente despertadas, procesamiento serial de una sola sesión, áreas de trabajo independientes por persona y funcionalidad de voz-off"; todos los valores y permisos deben ajustarse solo después de la prueba real.

### Ajustes iniciales sugeridos

Los siguientes valores se utilizan para ayudar a los implementadores en la planificación inicial de capacidad: **no son los valores por defecto para los componentes upstream, ni constituyen una garantía de rendimiento**. En diferentes entornos, se debe comenzar con restricciones más estrictas y luego ajustar según los resultados de validación.

| Artículo | Valores de referencia que pueden utilizarse para la prueba de funcionamiento | Artículos que deben comprobarse simultáneamente |
| --- | --- | --- |
| Duración total del modelo | Por ejemplo, 90 segundos | Si la cola, el procesamiento de medios, la generación de modelos y la renovación de herramientas comparten la misma duración |
| Concurrencia de modelos | Por ejemplo, hasta 2 solicitudes de diferentes sesiones | La misma sesión sigue requiriendo procesamiento secuencial u otra protección explícita de consistencia |
| Continuación del chat de grupo | Por ejemplo, se permite una continuación dentro de 45 segundos después del despertar explícito | Si el remitente, el grupo, la instancia de bot y los eventos duplicados están aislados |
| Recursos de sandbox | Por ejemplo, hasta 2 CPUs y 2 GiB de memoria por entorno de ejecución | Si los recursos disponibles del host son suficientes cuando múltiples entornos se ejecutan simultáneamente |
| Lanzamiento de Cómputo Inactivo | Por ejemplo, cuando el entorno de ejecución está inactivo durante aproximadamente 20 minutos | La liberación del entorno de cómputo y la eliminación de archivos de usuario deben ser independientes |
| Cuota de Datos de Usuario | Por ejemplo, aproximadamente 512 MiB por usuario | Se aplican límites separados a la capacidad total, el tamaño de un único archivo, el archivo de archivos y el espacio de copia de seguridad |
| Comprensión de Vídeo | Por ejemplo, un único vídeo tiene una duración de hasta aproximadamente 90 segundos, con hasta 6 fotogramas extraídos | Tamaño del medio, duración total de procesamiento y presupuesto de entrada de imágenes del modelo |

Estos son valores de ejemplo diseñados de forma independiente, no configuraciones para cualquier despliegue real; su implementación aún debe comprobarse para ver si el producto y la máquina real los soportan.

## Referencia de diseño funcional

- **Chats de grupo y chat privado**: Distinga sesiones según la fuente real de los mensajes; los chat de grupo pueden compartir el contexto de la conversación mientras restringen por separado el acceso a herramientas y archivos del usuario.
- **Despertar y control de frecuencia**: Establezca reglas de despertar, reanudar chat y límite de frecuencia basadas en eventos de la plataforma para evitar que bots se activen mutuamente o repitan respuestas.
- **Imágenes y videos**: Priorice el procesamiento del mensaje actual y del contenido multimedia explicitamente referenciado; limite la cantidad, el tamaño y la duración de la caché, y distinga entre el contenido actual y el contexto histórico.
- **Voz**: Retenga las respuestas en texto cuando la síntesis de voz falla; limite el tamaño de la cola, el tiempo de espera y la longitud de la entrada según las condiciones de recursos.
- **Entrega de archivos**: Solo leer archivos de espacios de trabajo de usuarios autorizados, limitar el tamaño y determinar el éxito de la entrega en función de los recibos de entrega reales.
- **Observabilidad**: Priorizar la duración de la grabación, las etapas y los tipos de error; evitar registrar texto de chat, contenido multimedia y credenciales en los registros.

Lo anterior es el concepto de diseño; los comportamientos específicos dependen de la adaptación y la configuración utilizadas, y no implican que los componentes upstream proporcionen todas las funcionalidades por defecto.

## Seguridad y privacidad

- No subas tokens de acceso, claves de API, contraseñas, sesiones de inicio de sesión, cookies ni archivos de configuración que los contengan.
- No subas registros de chat, números QQ, números de grupo, bases de datos, registros, configuraciones de navegador, rutas personales, direcciones de red privadas, capturas de pantalla ni medios brutos.
- Utiliza cuentas de prueba independientes y credenciales de prueba; para el contenido que deba subirse a servicios externos, asegúrate de informar primero al usuario.
- Después de actualizar AstrBot, realizar bridging, integración de mensajes o sandboxing, vuelve a verificar la conexión, el aislamiento de identidad, los permisos de herramientas y la entrega de archivos.
- Si las credenciales aparecen accidentalmente en el historial público, reváquenlas o rotenlas de inmediato y comprueben los servicios afectados; eliminar solo el archivo actual no elimina el historial.
- Revisen el archivo actual **junto con todas las entregas públicas previstas, ramas y etiquetas**, así como la introducción del repositorio, Issues, PRs, Releases, registros de Acciones y adjuntos antes de la publicación pública. Crear un historial limpio puede reducir la información asociada que transportan las entregas antiguas; no reescriban por la fuerza los repositorios colaborativos existentes sin copia de seguridad y autorización.
- La URL del propietario y del repositorio de repositorios públicos suele mostrar el nombre de la cuenta de GitHub. Si no desea que la cuenta esté asociada al proyecto, el propietario debería seleccionar primero una cuenta de publicación adecuada; el enmascaramiento de contenido no puede ocultar al propietario del repositorio.

## Solución de problemas

| Fenómeno | Comprobar primero | Restauración y verificación |
| --- | --- | --- |
| QQ está conectado, pero el bot no puede recibir mensajes | Si la ingestión de mensajes está activa, estado de conexión inversa de OneBot, consistencia de dirección, puerto y tokens en ambos extremos | Primero verifique la conexión, luego confirme que los eventos han llegado utilizando mensajes de prueba autorizados |
| AstrBot recibe mensajes pero no responde | Estado de activación de la plataforma, reglas de despertar, permisos, enrutamiento de sesiones, proveedor de modelos y tipos de error en los registros | Primero verifique el modelo utilizando la interfaz de prueba integrada del framework, luego compruebe las condiciones de activación para chats de grupo |
| Varias rondas de conversación se dirigen a otras personas u otros grupos | Configuración de aislamiento de sesión, claves de sesión y asignación clara de referencias | Prueba en una configuración escalonada con dos usuarios y dos sesiones; suspende el historial de compartición hasta que se alcance el aislamiento |
| Las imágenes no son visibles o el contenido es incorrecto | Descarga de medios, relación entre el mensaje actual y la referencia, soporte para entrada de imágenes del modelo, límites de cantidad y tamaño | Prueba el envío directo, la referencia y las consultas posteriores utilizando imágenes sencillas preparadas por ti mismo |
| No se entiende la voz | Transcripción de la plataforma, si está habilitada la transcripción de fallback, límites de formato y duración, cola y tiempo de espera | Verificar cada capa por separado; si falla, informar al usuario que no se obtuvo el contenido |
| Hay texto pero no voz | Proveedor de TTS, estado del servicio, política de entrada, cola, archivos de modelo y tiempo de espera | Primero probar la síntesis por separado, luego probar el envío de voz en la plataforma de mensajes; mantener el fallback de texto |
| Las herramientas no están disponibles o el espacio de trabajo está lleno | Autenticación en sandbox, estado del servicio, identidad del usuario, recursos y cuotas de espacio de trabajo | Primero confirmar la política de retención de datos; no eliminar los espacios de trabajo de los usuarios sin confirmación |
| Archivos generados pero no recibidos | Si los archivos se encuentran en el espacio de trabajo del usuario actual, los límites de tamaño, la transmisión en la plataforma de mensajes y el envío de confirmación | Verifique las tres etapas de generación, carga y envío por separado para evitar el envío duplicado |
| Cambios en el comportamiento tras reinicio | Versión del componente, estado de habilitación del plugin, configuración de persistencia, estado de inicio de sesión y dependencias | Restaure los elementos, elemento por elemento, contra los registros previos a la actualización, luego vuelva a ejecutar las pruebas de aislamiento y de mensajes |

Al solucionar problemas, prioriza revisar el tipo de error oculto, la etapa y el momento; no pegue registros completos, contenido de chat, configuraciones de autenticación ni capturas de pantalla personales en preguntas públicas. Los resultados exitosos de la interfaz de salud solo indican que el servicio correspondiente está accesible, y no implican que los mensajes reales, los modelos y los enlaces de medios hayan sido verificados.

## Plantilla de registro de transferencia de despliegue

Se recomienda que el Agente, en la ubicación privada del implementador, almacene los siguientes registros; deben estar enmascarados por separado antes de compartirlos o presentarlos:

```text
Objetivos y Alcance: Texto / Chat en grupo / Imagen / Video / Voz de entrada / Voz de salida / Sandbox / Entrega de archivos
Tiempo y entorno de despliegue: Sistema operativo, arquitectura, recursos de hardware (según sea necesario)
Lista de componentes: Nombre del componente, versión, fuente, ubicación de instalación (registros privados)
Relaciones de dependencia: Acceso a mensajes → Framework → Modelo; Sandbox opcional, transcripción y TTS
Configuraciones no confidenciales: Funciones habilitadas, políticas de aislamiento, concurrencia, tiempos de espera, políticas de capacidad y reciclaje
Método clave de almacenamiento: Solo ubicación de almacenamiento de registros y persona responsable; no se registran claves ni estado de inicio de sesión
Resultados de verificación: Tipo de entrada para cada prueba, aprobado/rechazado/no probado, alcance de evidencia
Limitaciones conocidas: Adaptaciones no implementadas, dispositivos o plataformas no verificadas, dependencias de servicios de terceros
Plan de recuperación: Componentes afectados, ubicación de copia de seguridad, orden de recuperación y elementos de verificación post-recuperación
```

Evidencia documental en tres niveles diferentes: "simulación local aprobada", "respuesta de la API de envío real exitosa" y "recepción real por parte del receptor". Ninguna de estas puede probar automáticamente a las demás. No se envíen directamente los registros de los implementadores reales a un repositorio público.

## Mejoras y mantenimiento

1. Antes de actualizar, registre la versión del componente, los plugins habilitados y las interdependencias, y realice copias de seguridad de las configuraciones y datos de usuario necesarios; las copias de seguridad deben almacenarse en un lugar protegido.
2. Primero, verifique los requisitos de instalación, la compatibilidad de plugins y las licencias de terceros para la nueva versión, luego planifique la ventana de mantenimiento. Las personalizaciones pueden sobrescribirse durante las actualizaciones automáticas.
3. Actualice solo un grupo de componentes identificables a la vez, y conserve una versión antigua recuperable. Al restaurar, limite el alcance de los archivos y las configuraciones tanto como sea posible para evitar sobrescribir otras modificaciones que ya se hayan producido.
4. Después de la actualización, realice al menos una prueba de nuevo del flujo de mensajes, la invocación del modelo, la aislamiento en diferentes cajas de arena de usuarios, el procesamiento de medios y los mecanismos de fallback por error; las funciones deshabilitadas deben marcarse como no probadas.
5. Cuando sea necesario reemplazar modelos, identidades o políticas de sesión, verifique el comportamiento después de borrar el historial y reiniciar los procesos; no asuma que las sesiones antiguas puedan reutilizarse.

## Lista de verificación de aceptación

- [ ] La conexión de mensajes es normal, y los mensajes de prueba reciben las respuestas esperadas.
- [ ] La identidad del modelo, los permisos y las características seleccionadas son como se espera; la configuración no se expone en caso de excepciones.
- [ ] Las áreas de trabajo y los archivos de usuarios diferentes están aislados entre sí; la herramienta no se ejecuta cuando no es posible verificar la identidad.
- [ ] La entrega de imágenes, vídeos, voz y archivos se prueba por ítem, según las características realmente habilitadas.
- [ ] Si la Memoria a Largo Plazo está habilitada, la consistencia entre los ámbitos individual y de grupo, la eliminación, la recuperación en caso de fallo y el indexado se han verificado por separado.
- [ ] Si está habilitada la reutilización de sesión, entrega superpuesta o repetición de intentos, se ha verificado el orden, la cancelación, la ejecución repetida y los límites de tiempo.
- [ ] El comportamiento durante el reinicio, el tiempo de espera y la indisponibilidad del servicio es el esperado; los registros relevantes no contienen contenido sensible.
- [ ] Se han verificado las licencias de componentes y materiales de terceros; las configuraciones de despliegue y los backups no se almacenan en repositorios públicos.

## Proyectos relacionados

- [SnowLuma · archivo de terceros](https://github.com/zhx57/SnowLuma/tree/ef2dd328dc17364ee653364a5723a6c81883a7ca)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo)
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)
- [Documentación oficial de Codex CLI](https://learn.chatgpt.com/docs/codex/cli)

Las autorizaciones, instalaciones y compatibilidad de cada elemento están sujetas a sus repositorios oficiales. Este artículo describe solo un método de combinación y no representa la recomendación o aprobación oficial de los elementos correspondientes.
