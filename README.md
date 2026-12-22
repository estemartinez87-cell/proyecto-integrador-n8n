# Nexo: agente de triaje de soporte SAP FI

Proyecto integrador del curso de automatización con IA, construido en n8n.
**Autora:** Estela Martinez

Nexo recibe consultas de usuarios contables sobre errores en SAP FI, decide si necesita buscar en una base de incidencias conocidas y responde con la solución documentada. Si no la encuentra, escala el caso a un consultor. Cada ejecución deja un reporte en Slack para la supervisión humana.

## Estado del proyecto

| Módulo | Alcance | Estado | Archivo |
|---|---|---|---|
| M1 | Agente base, una herramienta y observabilidad | Completo | [`checkpoint1_estela_martinez.json`](checkpoint1_estela_martinez.json) |
| M2 | Multiagente | Pendiente | |
| M3 | Memoria | Pendiente | |
| M4 | Integraciones | Pendiente | |
| M5 | RAG | Pendiente | |
| M6 | Voz | Pendiente | |

## Arquitectura

```mermaid
flowchart LR
    A[Chat Trigger] --> B[AI Agent<br/>Triaje SAP FI]
    B --> C[Armar log de auditoría]
    C --> D[Slack<br/>#log-agente]
    M[Claude Haiku 5.5] -. modelo .-> B
    T[Google Sheets<br/>Consultar_Incidencias_SAP] -. herramienta .-> B
```

| Nodo | Función |
|---|---|
| Chat Trigger | Recibe la consulta en texto libre |
| AI Agent - Triaje SAP FI | Razona, decide si usa la herramienta y redacta la respuesta |
| Anthropic Chat Model | Modelo de lenguaje (`claude-haiku-5-5`) |
| Consultar_Incidencias_SAP | Lee la base de incidencias, filtrada por la categoría que elige el agente |
| Armar log de auditoría | Resume la consulta, el uso de la herramienta y la respuesta |
| Slack - Log de observabilidad | Envía el reporte al canal `log-agente` |

## Decisiones de diseño

- **System Prompt modular:** rol, ámbito, objetivo, reglas de decisión, acciones no permitidas, escalamiento y formato de respuesta.
- **Autonomía del agente:** la herramienta está conectada de forma lateral. No hay nodos IF ni Switch antes del agente.
- **Límite de iteraciones:** máximo de 6 vueltas, para evitar bucles y controlar el costo.
- **Control de respuestas inventadas:** el agente solo propone soluciones registradas en la base y cita el identificador de la incidencia.
- **Solo lectura:** el agente no modifica la planilla ni ejecuta acciones en SAP.
- **Observabilidad ante fallas:** si el agente falla o llega al límite de iteraciones, el reporte también se envía, con estado `ERROR`.

## Estados de respuesta

| Estado | Cuándo se usa |
|---|---|
| `RESUELTO` | Hay una incidencia coincidente con solución documentada |
| `ESCALADO` | No hay coincidencia o el caso sigue en análisis |
| `FALTAN_DATOS` | El mensaje no trae ningún dato concreto para buscar |
| `INFORMATIVO` | Saludos y temas fuera de ámbito |

## Cómo usarlo

**Requisitos:** una instancia de n8n y credenciales de Anthropic, Google Sheets y Slack.

1. Crear una planilla de Google Sheets con una pestaña llamada `Incidencias` y estas columnas:

   `id_incidencia`, `categoria`, `transaccion`, `codigo_error`, `sintoma`, `causa`, `solucion`, `estado`, `responsable`

2. Cargar en `categoria` uno de estos valores: `PERIODOS_Y_DOCUMENTOS`, `CUENTAS_A_PAGAR`, `IMPUESTOS_Y_RETENCIONES`, `TESORERIA_Y_BANCOS` o `FIORI_Y_ACCESOS`.
3. En n8n, importar el archivo `.json` con **Import from File**.
4. Seleccionar las credenciales propias en los nodos de Anthropic, Google Sheets y Slack.
5. En `Consultar_Incidencias_SAP`, reemplazar la URL por la de la planilla propia.
6. En el nodo de Slack, elegir el canal de destino y agregar la app de n8n a ese canal.

## Casos de prueba

| Mensaje | Estado esperado | ¿Usa la herramienta? |
|---|---|---|
| Me sale el error F5 201 al contabilizar en FB60 | `RESUELTO` | Sí |
| La percepción no aparece al cargar una factura en FB60 | `ESCALADO` | Sí |
| SAP no anda | `FALTAN_DATOS` | No |
| Hola, ¿qué podés hacer? | `INFORMATIVO` | No |

Los resultados suponen que la planilla contiene una incidencia resuelta para el código F5 201 y otra en estado `EN_ANALISIS` para la percepción.

## Seguridad

- El archivo exportado no incluye claves ni contraseñas: cada usuario configura sus propias credenciales.
- Las incidencias utilizadas son datos de ejemplo, sin información de clientes.
- La planilla original es de acceso restringido.
