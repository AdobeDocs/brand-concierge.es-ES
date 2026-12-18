---
title: Preguntas frecuentes
description: Obtenga respuestas a las preguntas frecuentes sobre Adobe Brand Concierge.
role: User,Admin
level: Beginner
TQID: https://experienceleague.adobe.com/R-s7wgJ5jtCXnBiLMVdW-6db7cTgSgaJwq4x6IlEJqY
product_v2:
  - id: b6ee73fe-bdc6-47d9-99a2-80194514dd40
    internal-label: Brand Concierge
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 3b8de3b1e81e084333b7f6d2602494d13152780b
workflow-type: tm+mt
source-wordcount: '2782'
ht-degree: 1%
---
# Preguntas frecuentes

Lea esta sección para obtener respuestas a las preguntas frecuentes sobre Brand Concierge.

## General

### ¿Por qué utilizar Brand Concierge? ¿Qué problema resuelve?

Adobe Brand Concierge es una plataforma conversacional auténtica que ayuda a las marcas a atraer compradores a través de conversaciones personalizadas y guiarlas desde la detección de productos o servicios hasta el siguiente paso de su recorrido de compra. En lugar de exigir a los compradores que naveguen por varias páginas y conecten la información ellos mismos, les permite describir sus necesidades, explorar opciones y realizar acciones relevantes dentro de la conversación.

Brand Concierge combina las fuentes de conocimientos configuradas con los datos de clientes y el contexto de la conversación disponibles mediante integraciones configuradas para que la experiencia sea relevante para el comprador. Los visitantes pueden hacer preguntas, comparar ofertas y continuar explorando en función de sus intereses y requisitos. Con las habilidades e integraciones adecuadas configuradas, también pueden agregar productos a un carro de compras a través de la integración nativa de Adobe Commerce MCP (Model Context Protocol), completar formularios a través de una integración estándar, reservar una reunión o conectarse con un representante humano.

Su equipo configura las fuentes de conocimiento, la expresión de marca, las habilidades y las integraciones que configuran esta experiencia. Brand Concierge también evalúa las conversaciones y recomienda actualizaciones para ayudar a su equipo a mejorarlas con el tiempo. El objetivo es simplificar el recorrido de compra conectando las acciones de descubrimiento, toma de decisiones y conversión en una experiencia conversacional coherente y alineada con la marca.

### ¿En qué se diferencia Brand Concierge de los bots de chat?

Brand Concierge utiliza IA generativa para responder a las preguntas de los visitantes desde las fuentes de conocimiento configuradas del conserje, en lugar de depender de respuestas fijas y con scripts o resultados web genéricos. Para obtener información acerca de cómo configurar el contenido que se usa para responder preguntas, vea [Crear y administrar fuentes de conocimientos para Brand Concierge](knowledge-sources/knowledge-sources.md).

### ¿Puedo utilizar Brand Concierge tanto para B2C como para B2B?

Sí. Los casos de uso incluyen:

* **B2C:** descubrimiento de productos, asistencia para compras, atención al cliente, recomendaciones personalizadas.
* **B2B:** evaluaciones guiadas, comparaciones de características, programación de reuniones, enrutamiento de representantes de ventas, reserva de consultas.

### ¿Qué industrias pueden utilizar Brand Concierge?

Brand Concierge se puede utilizar en una amplia gama de sectores, incluidos el comercio minorista y electrónico, los viajes y la hospitalidad, los servicios financieros, la sanidad (con controles de conformidad), los medios de comunicación y el entretenimiento, y la tecnología y el software. Básicamente, cualquier sector que ayude a los clientes a encontrar información y tomar decisiones puede beneficiarse de la implementación de Brand Concierge.

### ¿Brand Concierge debe estar en el mismo dominio que mi sitio web?

No. Brand Concierge no depende del dominio: no es necesario que la instancia coincida con el dominio del sitio en el que está implementada.

## Datos y privacidad

### ¿Son seguros los datos del cliente?

Sí. Brand Concierge garantiza la seguridad de los datos de los clientes cumpliendo con el RGPD y la CCPA, procesando datos en la infraestructura segura de Adobe, proporcionándole control sobre el uso de los datos y salvaguardando las conversaciones mediante el cifrado y el registro de auditoría.

Todas las conversaciones se producen en sus propiedades, no en servidores de terceros.

### ¿Los datos de los clientes permanecen en mi región?

Sí. Brand Concierge se basa en la residencia de datos, de modo que los datos personales recopilados durante una conversación (por ejemplo, un nombre, una dirección de correo electrónico o una dirección de correo electrónico) siguen siendo locales de acuerdo con las regulaciones regionales aplicables.

### ¿Qué fuentes de datos puedo conectar?

Puede conectar los siguientes tipos de fuentes de datos a Brand Concierge:

| Tipo de Source de datos | Orígenes/detalles disponibles |
|------------------|---------------------------|
| **Producto y contenido** | Catálogos de productos<br>Sistemas de inventario<br>Bases de conocimiento y documentación<br>Contenido del sitio web a través de la carga de URL CSV<br>Contenido de Adobe Experience Manager<br>Datos de Adobe Commerce |
| **Datos del cliente** | Perfiles de Adobe Experience Platform<br>Datos de comportamiento de Adobe Analytics<br>Atributos de cliente de origen<br>API de terceros (configuradas) |
| **Formato de archivo CSV** | Una columna que contiene las direcciones URL del sitio web<br>Brand Concierge rastrea las direcciones URL y extrae el contenido automáticamente<br>Se pueden cargar varios archivos CSV en diferentes áreas de contenido para procesar las actualizaciones de estado en tiempo real<br>2 |

Todos los datos siguen sus reglas de gobernanza.

### ¿Pueden los clientes excluirse de la personalización?

Sí. Los clientes que no desean participar reciben respuestas útiles sin personalización de comportamiento. Puede configurar la administración de la exclusión para que coincida con sus políticas de privacidad.

### ¿Hay implicaciones para el consentimiento o la privacidad?

Sí. **Datos de conversación:** Si la conversación incluye información personal o identificable, la recopilación, el almacenamiento y el uso debe cumplir con su consentimiento y política de privacidad (por ejemplo, RGPD, CCPA). **Analytics:** Cuando Concierge envía eventos a Experience Platform o Analytics, dichos eventos pueden estar sujetos al consentimiento y al control existentes (por ejemplo, cadenas de consentimiento y etiquetas de uso de datos). Recomendamos tratar a Concierge como cualquier otra experiencia digital de origen: asegúrese de que el banner de consentimiento y las preferencias de su sitio cubran los datos y análisis de conversación y chat, y alinee los datos de evento con su estrategia de consentimiento. Debe contar con una revisión legal y de cumplimiento antes del lanzamiento.

## Perfiles y personalización

### ¿Pueden los visitantes continuar una conversación cuando se mueven entre páginas?

Las conversaciones duraderas permiten a los visitantes continuar una conversación en Brand Concierge entre páginas dentro del mismo dominio y sesión. Una sesión finaliza tras 30 minutos de inactividad y un cambio de día de calendario inicia una nueva sesión. Esta continuidad no se extiende a todos los dominios y es diferente de la memoria de conversación a largo plazo. Confirme la habilitación de la conversación fija para la implementación antes de depender de la continuidad entre páginas.

### ¿Concierge utiliza perfiles de clientes (por ejemplo, Real-Time CDP) para adaptar las respuestas? ¿Qué sucede si el visitante está a mitad de camino a través de un recorrido?

Brand Concierge puede personalizar las respuestas mediante el contexto de conversación y los datos de clientes disponibles a través de integraciones configuradas. Esto incluye la búsqueda y personalización de perfiles mediante una integración nativa con Adobe Real-Time Customer Data Platform (Real-Time CDP). Los datos de cliente disponibles dependen de las integraciones configuradas para la implementación. Actualmente no se admiten respuestas según el estado del recorrido.

## Despliegue y cronología

### ¿Cuánto tiempo se tarda normalmente en publicar?

Con un trabajo paralelo y una colaboración activa, muchas implementaciones llegan a go-live en unas 6-9 semanas. El ensayo se puede iniciar rápidamente una vez que las entradas (direcciones URL, catálogo, directrices de marca) estén listas. Después de la configuración del acuerdo y la producción, puede pasar por el ajuste de calidad y un despliegue controlado (por ejemplo, 5 % y luego escalar al 100 % en una semana).

## Configuración y control

### ¿Al agregar una dirección URL de sitio web se incluyen todas las páginas vinculadas y PDF?

No. Una fuente de conocimiento de vínculos a sitios web rastrea las direcciones URL que se proporcionan individualmente, en un archivo CSV o a través de un mapa del sitio. No incorpora automáticamente todos los vínculos de una página añadida. Para incluir un PDF vinculado desde esa página, proporcione también la URL de PDF. Este ámbito se aplica a los vínculos de sitios web, no al índice de IA de contenido de AEM conectado. Consulte [Crear una fuente de conocimientos de vínculos a sitios web](knowledge-sources/knowledge-sources.md#create-a-website-links-knowledge-source).

### ¿Brand Concierge repetirá una respuesta a una pregunta frecuente aprobada palabra por palabra?

No necesariamente. Brand Concierge redacta las respuestas a partir de sus fuentes de conocimiento configuradas; si se incluye una pregunta frecuente, se proporciona información, no un script de respuesta fijo. No trate la ingesta de preguntas frecuentes o las instrucciones de respuesta como una garantía de redacción textual. Ver [Crear y administrar fuentes de conocimiento para Brand Concierge](knowledge-sources/knowledge-sources.md).

### ¿Puedo mejorar las respuestas sin volver a implementar el código del sitio web?

Sí. Revise las conversaciones y los comentarios, identifique la información de origen que falta o las lagunas de instrucciones y guarde los cambios correspondientes en la fuente de conocimiento o instrucción en Compositor. Permita que se complete el procesamiento de origen necesario y, a continuación, pruebe los cambios guardados en los conjuntos de vista previa y evaluación. Para un conserje que ya está activo, realice la validación en un entorno de prueba antes de aplicar cambios a la producción. Estos cambios de configuración guardados no requieren la reimplementación del código de sitio web; los cambios en el cliente web o el código de integración son independientes. Ver [Mejorar las respuestas mediante conversaciones y evaluaciones](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### ¿Cómo pueden las consultas de búsqueda en el sitio ayudar a mejorar mi conserje?

Revise manualmente las consultas de búsqueda del sitio no identificadas para identificar la información que los visitantes necesitan y los huecos en el contenido. El representante de Select realiza consultas como preguntas de evaluación y proporciona las respuestas esperadas basadas en sus fuentes de conocimiento. Utilice los resultados para restringir el contenido de origen o las instrucciones y vuelva a realizar la prueba. Ver [Mejorar las respuestas mediante conversaciones y evaluaciones](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### ¿Cómo controlo la voz de la marca?

Puede controlar la voz de su marca directamente en la interfaz de usuario configurando elementos como el tono (que va desde formal a casual), el idioma (desde simple a técnico) y la personalidad (por ejemplo, útil, entusiasta o profesional). Además, puede definir patrones de respuesta mediante plantillas y ejemplos, y establecer protecciones para aplicar reglas de conformidad y límites. Comience con las instrucciones de referencia de Adobe y adapte esta configuración para reflejar la identidad única de su marca.

### ¿Hay protecciones de seguridad integradas más allá de lo que configuro?

Sí. Las protecciones de seguridad, junto con los filtros de contenido y profanidad, se aplican a nivel de sistema independientemente de su propia configuración. Cualquier cosa específica de su marca o sector se puede superponer mediante las instrucciones que configure.

### ¿Qué sucede cuando Brand Concierge no puede responder a una pregunta?

Puede configurar comportamientos de reserva para determinar cómo responde Brand Concierge cuando no puede responder a una pregunta. Las opciones incluyen mostrar un mensaje &quot;No puedo ayudar con eso&quot;, sugerir preguntas alternativas, vincular a recursos de autoservicio o escalar automáticamente la consulta a un agente humano. Elija lo que mejor funcione para su marca.

### ¿Puedo personalizar el diseño visual?

Sí. Personalice todos los elementos visuales, incluidos:

* Colores y marca
* Fuentes y tipografía
* Estilos de botón
* Posición del widget
* Diseños de tarjeta
* Formato de respuesta

Los SDK proporcionan componentes predeterminados y opciones de personalización completas.

### ¿Cuánto tiempo tarda la instalación?

La duración de la configuración puede depender del tipo de implementación. Una implementación básica que incluye un catálogo de productos existente, contenido de preguntas más frecuentes estándar y configuración predeterminada puede tardar entre 3 y 5 días en configurarse. Por otro lado, las implementaciones avanzadas con integraciones personalizadas, una personalización extensa, flujos de trabajo complejos y reglas de conformidad personalizadas pueden tardar entre 2 y 4 semanas en completarse.

### ¿Cómo funcionan la previsualización y las pruebas?

Brand Concierge incluye herramientas de prueba integradas:

| Herramienta de prueba | Funcionalidades |
|--------------|----------|
| **Modo de vista previa** | Simular las conversaciones con los clientes<br>Ajustar la configuración en tiempo real<br>Ver los cambios al instante<br>Compartir los vínculos de vista previa con su equipo |
| **Vista de comprobador** | Valorar las respuestas con los pulgares arriba/abajo<br>Proporcionar comentarios estructurados en 4 categorías<br>Agregar comentarios detallados<br>Rastrear comentarios en el panel |

Todas las pruebas se realizan antes de realizar la implementación en los clientes.

### ¿Pueden los clientes programar reuniones con nuestro equipo?

Sí. Los clientes pueden programar reuniones con su equipo o iniciar una conversación en vivo con un representante usando la habilidad **Entrega a ventas** con las integraciones de **Meeting Booking** y **Live Chat**. Los representantes conectan su calendario y establecen su disponibilidad en Adobe Marketo Qualifier. Usted elige cómo se dirigen los visitantes a ellos y, a continuación, activa la habilidad en Composer y define las intenciones que lo déclencheur. Una vez configurada, los clientes pueden solicitar una reunión o un chat en vivo durante una conversación sin abandonar el chat. Ver [reserva de reuniones y chat en vivo](sales-handoff/overview.md).

### ¿Cómo se generan los pares de preguntas y respuestas iniciales en mi base de conocimientos?

En el modo de generación automática, Brand Concierge aprovecha el contenido extraído de su propio sitio para generar un conjunto inicial de pares de preguntas y respuestas. A partir de ahí, revise y edite las preguntas y respuestas generadas en función de su propia experiencia antes de que se publiquen.

### ¿Mi base de conocimiento permanece actualizada a medida que cambia mi sitio?

Sí. El contenido se puede actualizar de forma regular o manual en cualquier momento, por lo que el contenido eliminado u obsoleto (como vínculos rotos, páginas retiradas, cambios de precios o productos interrumpidos) se puede borrar de la base de conocimiento.

### ¿Quién se encarga de la rápida ingeniería?

Los consultores de Adobe se encargan de la ingeniería rápida en segundo plano:

1. Puede responder a preguntas de configuración en la página Habilidades.
1. Proporcione conocimientos del producto, reglas empresariales y evite las palabras clave.
1. Envíe sus entradas.
1. Los consultores de Adobe utilizan sus respuestas para diseñar preguntas optimizadas.
1. Los cambios se reflejarán automáticamente en su conserje.

Esto garantiza que su conserje utilice patrones de mensajes de IA de prácticas recomendadas mientras mantiene los requisitos específicos de su marca.

## Expresión y tono de la marca

### Si pongo &quot;juguetón y entusiasta&quot; en Brand Expression, ¿la IA se excederá?

Sí que puede. Algunos clientes han informado de que la IA tiende a exagerar el entusiasmo cuando se establece como &quot;lúdica y entusiasta&quot;; por ejemplo, signos de exclamación dobles o superlativos fuertes. Para audiencias reguladas o médicas (por ejemplo, farmacéuticas, nutrición temprana), recomendamos disminuir el entusiasmo y el juego mientras mantiene el tono conversacional e informal. Use ajustes moderados y sintonice en función de los comentarios; para las industrias reguladas, inclinarse hacia lo &quot;conversacional&quot; en lugar de lo &quot;entusiasta&quot;.

## Rendimiento y análisis

### ¿Cómo se mide el éxito?

Puede medir la eficacia mediante el tablero de Brand Concierge. Utilice el tablero para realizar un seguimiento de métricas como:

| Métrica | Qué Rastrea |
|--------|----------------|
| **Participación** | Volumen de conversación, duración de la sesión |
| **Satisfacción** | puntuaciones de opinión, clasificaciones de comentarios |
| **Conversión** | Tasas de compra para asistencia frente a para asistencia |
| **Temas** | Preguntas y solicitudes más comunes |
| **Entrega** | Tasas y motivos de escalación |
| **Rendimiento** | Precisión de respuesta, tiempo de resolución |

También se puede integrar con Adobe Analytics para un análisis más profundo.

### ¿Con qué rapidez responde Brand Concierge a un visitante?

El tiempo de respuesta típico es de aproximadamente 2-3 segundos.

### ¿Qué debo hacer si la opinión cae?

Si observa una caída en la opinión, investigue las causas subyacentes revisando las consultas fallidas recientes, comprobando si hay huecos en el contenido, analizando los comentarios negativos, probando el tono adecuado y comprobando cualquier problema técnico. Una vez identificadas las causas básicas, aborde de inmediato las mismas y continúe monitoreando la mejoría.

## Integración y asistencia técnica

### ¿Por qué el conserje trabaja en la vista previa de Compositor pero no aparece en mi sitio web?

Una previsualización del Compositor en funcionamiento no reemplaza la configuración de la superficie de despliegue. Añada y guarde las reglas de dominio y ruta deseadas para que incluyan la página web que está probando. Compruebe también la secuencia de comandos instalada y la configuración del flujo de datos deseada. Una respuesta HTTP correcta por sí sola no establece que se haya seleccionado al conserje para la página. Consulte [Configurar la superficie](deployment/deployment.md#configure-the-surface) y [Verificar la implementación](deployment/deployment.md#verify-the-deployment).

### ¿Cómo debo evaluar la carga de secuencias de comandos y su impacto en el sitio web?

Mida las páginas representativas con y sin Brand Concierge Web SDK y Web Client, incluidas las visitas iniciales y repetidas. Compare bytes de secuencias de comandos transferidos, la capacidad de respuesta de la página y el tiempo desde que abre el conserje hasta que está listo. Si se evalúa la carga durante un periodo de inactividad o en la primera interacción, sopese la capacidad de respuesta de la página frente a la espera adicional cuando el visitante abre el conserje. Conservar el script, la configuración y el orden de inicialización documentados; no suponga un tamaño de paquete fijo, una latencia o una configuración de demora. Consulte [Instalación de Web SDK y cliente web](developer-customization-guide.md#installation).

### ¿La integración nativa de Commerce requiere una exportación de catálogo?

No. La ruta de detección nativa de Adobe Commerce utiliza el servicio de catálogo y Live Search a través de Commerce MCP. Cuando una aptitud llama a la integración, busca información a través de los servicios de Commerce conectados en lugar de utilizar un flujo de trabajo de exportación e importación de catálogos. Configure la conexión de Commerce correspondiente y adjúntela a las aptitudes que necesitan acceso al catálogo. La información devuelta refleja los datos disponibles a través de esos servicios, incluida su indexación y procesamiento de actualizaciones; una búsqueda activa no garantiza que ya haya disponible un cambio ascendente. Consulte [Configurar integraciones](concierge-management/concierge-management.md#configure-integrations).

### ¿Brand Concierge puede realizar transacciones específicas de la empresa?

Las acciones específicas de la empresa dependen de las integraciones y las capacidades back-end disponibles para el conserje. Si el servicio requerido no está disponible a través de una integración existente, se necesita asistencia de ingeniería para conectarlo a través de una API, MCP o una integración de agente como A2A. Configure la aptitud relevante para utilizar esa integración. Añadir una instrucción de cancelación o reembolso por sí sola no crea la capacidad back-end ni establece la compatibilidad nativa para esa transacción. Ver [Capacidades y límites](skills-and-integrations.md#capabilities-and-limits-the-self-serve-boundary).

### ¿Puede Brand Concierge funcionar como un sistema de generación aumentada de recuperación (RAG) en mi contenido y mis datos?

Sí. Brand Concierge crea una capa RAG a partir del conocimiento que ingiere. Cuando se crea una fuente de conocimiento a partir de direcciones URL o un mapa del sitio, Brand Concierge analiza el contenido y crea una base de datos vectorial a partir de él entre bastidores.

### ¿Necesito otros productos de Adobe?

No, pero mejoran el rendimiento:

| Opción de integración | Competencias |
|-------------------|--------------|
| **Independiente** | Funciona con el catálogo de productos y el contenido |
| **Con Adobe Experience Platform** | Perfiles de cliente unificados<br>Personalización avanzada<br>Consistencia en canales múltiples |
| **Con Adobe Commerce** | Inventario en tiempo real<br>Historial de pedidos<br>Integración del carro de compras |
| **Con Adobe Experience Manager** | Administración de contenido<br>Actualizaciones dinámicas<br>Compatibilidad con varios sitios |

### ¿Cómo funciona la integración de Adobe Commerce y admite Commerce as aS?

Brand Concierge se conecta a Adobe Commerce a través del MCP de Adobe Commerce (Model Context Protocol). Esto incluye compatibilidad nativa para clientes que ejecutan Commerce as a PaaS, que cubre una amplia gama de casos de uso básicos de autoservicio; variaciones más complejas o personalizadas pueden necesitar trabajo de back-end adicional.

### ¿Brand Concierge admite compras más allá de la exploración del catálogo y las recomendaciones?

Brand Concierge admite la detección de productos y la adición de productos a un carro de compras a través de la integración nativa de Adobe Commerce MCP (Model Context Protocol). Se deben configurar las habilidades relevantes y la integración de Commerce MCP para la implementación. El cierre de compra es una mejora futura planificada.

### ¿Qué sucede si mi sitio no está en Adobe?

Brand Concierge funciona con cualquier plataforma. JavaScript SDK se integra con cualquier sitio web y los SDK móviles funcionan con cualquier back-end de la aplicación.

### ¿Cómo funciona el traspaso de agentes?

Cuando se activa el traspaso de agentes, Brand Concierge transfiere al agente el historial de conversaciones completo, el perfil y el ID del cliente, la intención identificada, los detalles de los productos analizados y cualquier intento de resolución. Esto garantiza que los agentes tengan un contexto completo y puedan continuar la conversación sin problemas, sin que sea necesario que los clientes repitan la información.

### ¿Puedo utilizar varios idiomas?

Brand Concierge admite 10 idiomas de respuesta de texto: inglés, español, francés, alemán, italiano, portugués (Brasil), chino simplificado, chino tradicional, japonés y coreano. Select utiliza el idioma de respuesta cuando crea el conserje. Esta lista describe las respuestas de texto, no la compatibilidad con el lenguaje de voz. Consulte [Funciones multilingües](../getting-started/multilingual-capabilities.md).

### ¿Puedo rastrear eventos personalizados de Brand Concierge en mi propio análisis?

Sí. El conserje expone las funciones de devolución de llamada del lado del cliente que entran en déclencheur cuando un visitante se involucra con él, por lo que depende de usted qué eventos elija almacenar en déclencheur o rastrear.
