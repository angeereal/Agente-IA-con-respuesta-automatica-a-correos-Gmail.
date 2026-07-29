```json
{
  "name": "Agente IA - Respuesta Automática de Correos Gmail",
  "nodes": [
    {
      "name": "Disparador Gmail - Nuevo Correo",
      "id": "n8n-gmailtrigger-0001",
      "type": "n8n-nodes-base.gmailTrigger",
      "typeVersion": 1.2,
      "position": [220, 300],
      "parameters": {
        "pollTimes": {
          "item": [
            {
              "mode": "everyMinute"
            }
          ]
        },
        "simple": false,
        "filters": {
          "readStatus": "unread",
          "q": "-label:Respondido-IA"
        },
        "format": "resolved",
        "options": {}
      },
      "credentials": {
        "gmailOAuth2": {
          "id": "PLACEHOLDER_GMAIL_CREDENTIAL_ID",
          "name": "Gmail account"
        }
      }
    },
    {
      "name": "Filtrar Correos Validos",
      "id": "n8n-if-0002",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [460, 300],
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "loose"
          },
          "conditions": [
            {
              "leftValue": "={{$json.textPlain || $json.text || \"\"}}",
              "rightValue": "",
              "operator": {
                "type": "string",
                "operation": "notEmpty"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "continueOnFail": true
    },
    {
      "name": "Preparar Contexto Correo",
      "id": "n8n-set-0003",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [680, 220],
      "parameters": {
        "mode": "manual",
        "assignments": {
          "assignments": [
            {
              "id": "a1",
              "name": "remitente",
              "type": "string",
              "value": "={{$json.from?.value?.[0]?.address || $json.from || \"\"}}"
            },
            {
              "id": "a2",
              "name": "asunto",
              "type": "string",
              "value": "={{$json.subject || \"(sin asunto)\"}}"
            },
            {
              "id": "a3",
              "name": "cuerpo",
              "type": "string",
              "value": "={{$json.textPlain || $json.text || \"\"}}"
            },
            {
              "id": "a4",
              "name": "threadId",
              "type": "string",
              "value": "={{$json.threadId}}"
            },
            {
              "id": "a5",
              "name": "messageId",
              "type": "string",
              "value": "={{$json.id}}"
            }
          ]
        },
        "options": {}
      }
    },
    {
      "name": "Generar Respuesta IA",
      "id": "n8n-openai-0004",
      "type": "n8n-nodes-base.openAi",
      "typeVersion": 1.8,
      "position": [900, 220],
      "parameters": {
        "resource": "text",
        "operation": "message",
        "modelId": {
          "__rl": true,
          "value": "gpt-4o-mini",
          "mode": "list"
        },
        "messages": {
          "values": [
            {
              "role": "system",
              "content": "Eres un asistente de atencion al cliente por correo electronico. Responde de forma clara, profesional, cordial y concisa en el mismo idioma del correo recibido. No inventes datos que no esten en el mensaje original. Si la solicitud requiere accion humana (reembolsos, temas legales, quejas graves), indica que el equipo humano dara seguimiento en breve."
            },
            {
              "role": "user",
              "content": "=Remitente: {{$json.remitente}}\nAsunto: {{$json.asunto}}\n\nCuerpo del correo:\n{{$json.cuerpo}}\n\nRedacta una respuesta adecuada a este correo."
            }
          ]
        },
        "options": {
          "temperature": 0.4,
          "maxTokens": 500
        }
      },
      "continueOnFail": true,
      "credentials": {
        "openAiApi": {
          "id": "PLACEHOLDER_OPENAI_CREDENTIAL_ID",
          "name": "OpenAi account"
        }
      }
    },
    {
      "name": "Enviar Respuesta Gmail",
      "id": "n8n-gmail-0005",
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [1120, 220],
      "parameters": {
        "resource": "message",
        "operation": "reply",
        "messageId": "={{$('Preparar Contexto Correo').item.json.messageId}}",
        "message": "={{$json.message?.content || $json.text}}",
        "options": {
          "threadId": "={{$('Preparar Contexto Correo').item.json.threadId}}"
        }
      },
      "continueOnFail": true,
      "credentials": {
        "gmailOAuth2": {
          "id": "PLACEHOLDER_GMAIL_CREDENTIAL_ID",
          "name": "Gmail account"
        }
      }
    },
    {
      "name": "Etiquetar Como Respondido",
      "id": "n8n-gmail-0006",
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [1340, 220],
      "parameters": {
        "resource": "label",
        "operation": "addLabels",
        "messageId": "={{$('Preparar Contexto Correo').item.json.messageId}}",
        "labelIds": [
          "={{$env.GMAIL_LABEL_RESPONDIDO_ID}}"
        ]
      },
      "continueOnFail": true,
      "credentials": {
        "gmailOAuth2": {
          "id": "PLACEHOLDER_GMAIL_CREDENTIAL_ID",
          "name": "Gmail account"
        }
      }
    },
    {
      "name": "Trigger de Error",
      "id": "n8n-errortrigger-0007",
      "type": "n8n-nodes-base.errorTrigger",
      "typeVersion": 1,
      "position": [680, 480],
      "parameters": {}
    },
    {
      "name": "Notificar Error por Correo",
      "id": "n8n-gmail-0008",
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [900, 480],
      "parameters": {
        "resource": "message",
        "operation": "send",
        "sendTo": "={{$env.ADMIN_ALERT_EMAIL}}",
        "subject": "=Error en Agente IA de Correos: {{$json.workflow?.name}}",
        "message": "=Se produjo un error en el workflow.\n\nNodo: {{$json.execution?.lastNodeExecuted}}\nMensaje: {{$json.execution?.error?.message}}",
        "options": {}
      },
      "credentials": {
        "gmailOAuth2": {
          "id": "PLACEHOLDER_GMAIL_CREDENTIAL_ID",
          "name": "Gmail account"
        }
      }
    }
  ],
  "connections": {
    "Disparador Gmail - Nuevo Correo": {
      "main": [
        [
          {
            "node": "Filtrar Correos Validos",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Filtrar Correos Validos": {
      "main": [
        [
          {
            "node": "Preparar Contexto Correo",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "Preparar Contexto Correo": {
      "main": [
        [
          {
            "node": "Generar Respuesta IA",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Generar Respuesta IA": {
      "main": [
        [
          {
            "node": "Enviar Respuesta Gmail",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Enviar Respuesta Gmail": {
      "main": [
        [
          {
            "node": "Etiquetar Como Respondido",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Trigger de Error": {
      "main": [
        [
          {
            "node": "Notificar Error por Correo",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "settings": {
    "executionOrder": "v1",
    "saveManualExecutions": true,
    "callerPolicy": "workflowsFromSameOwner",
    "errorWorkflow": ""
  },
  "pinData": {
    "Disparador Gmail - Nuevo Correo": [
      {
        "json": {
          "id": "1899abc1234def56",
          "threadId": "1899abc1234def56",
          "from": {
            "value": [
              {
                "address": "cliente.ejemplo@dominio.com",
                "name": "Cliente Ejemplo"
              }
            ]
          },
          "subject": "Consulta sobre mi pedido",
          "textPlain": "Hola, queria saber el estado de mi pedido numero 10234. Gracias.",
          "date": "2026-07-29T09:00:00.000Z"
        }
      }
    ]
  },
  "staticData": {},
  "meta": {
    "assumptions": [
      "El usuario no especifico el proveedor de IA; se asume OpenAI (nodo oficial n8n-nodes-base.openAi) por ser la integracion de IA generica mas estandar y directamente soportada en n8n. Puede sustituirse por el nodo oficial de Anthropic si el usuario lo prefiere.",
      "Se asume que el correo se gestiona con Gmail (nodo oficial n8n-nodes-base.gmail / gmailTrigger) via OAuth2, no IMAP generico.",
      "Se asume que la deteccion de correos ya respondidos se hace mediante una etiqueta de Gmail 'Respondido-IA' (idempotencia), creada previamente por el usuario o via API de Gmail.",
      "Se asume polling cada minuto para el trigger, ya que no se especifico frecuencia.",
      "Se asume que la respuesta debe redactarse en el mismo idioma del correo original, sin instrucciones explicitas de tono mas alla de 'profesional y cordial'.",
      "Se asume un limite de 500 tokens y temperatura 0.4 para respuestas consistentes y no muy largas.",
      "Casos sensibles (reembolsos, quejas legales) se derivan a intervencion humana en el propio texto generado, no mediante un flujo de escalado separado."
    ],
    "defaults": {
      "aiModel": "gpt-4o-mini",
      "temperature": 0.4,
      "maxTokens": 500,
      "pollFrequency": "everyMinute",
      "labelRespondido": "Respondido-IA",
      "retryPolicy": "continueOnFail habilitado en nodos criticos (sin retries automaticos configurados; anadir Retry On Fail manualmente si se requiere)"
    },
    "contract": {
      "inputSchema": {
        "type": "object",
        "properties": {
          "id": { "type": "string" },
          "threadId": { "type": "string" },
          "from": { "type": "object" },
          "subject": { "type": "string" },
          "textPlain": { "type": "string" }
        },
        "required": ["id", "threadId", "textPlain"]
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "message": {
            "type": "object",
            "properties": {
              "content": { "type": "string" }
            }
          }
        }
      },
      "examplePayloads": {
        "input": [
          {
            "id": "1899abc1234def56",
            "threadId": "1899abc1234def56",
            "from": { "value": [{ "address": "cliente.ejemplo@dominio.com" }] },
            "subject": "Consulta sobre mi pedido",
            "textPlain": "Hola, queria saber el estado de mi pedido numero 10234. Gracias."
          }
        ],
        "output": [
          {
            "message": {
              "content": "Hola, gracias por escribirnos. Su pedido numero 10234 se encuentra en proceso de envio. Le avisaremos en cuanto sea despachado. Saludos."
            }
          }
        ]
      }
    },
    "integrationCompliance": {
      "status": "verified",
      "requiredIntegrations": ["gmail", "openai"],
      "usedNodes": [
        "Disparador Gmail - Nuevo Correo",
        "Enviar Respuesta Gmail",
        "Etiquetar Como Respondido",
        "Notificar Error por Correo",
        "Generar Respuesta IA"
      ],
      "policy": "direct-first-party",
      "reasons": []
    },
    "templateCredsSetup": {
      "gmailOAuth2": "Configurar credencial OAuth2 oficial de Gmail en n8n (Credentials > Gmail account) con acceso a gmail.readonly, gmail.send y gmail.labels.",
      "openAiApi": "Configurar credencial de OpenAI (API key) en n8n (Credentials > OpenAi account).",
      "env": {
        "ADMIN_ALERT_EMAIL": "Correo del administrador que recibira alertas de error.",
        "GMAIL_LABEL_RESPONDIDO_ID": "ID de la etiqueta de Gmail usada para marcar correos ya respondidos por el agente (crearla previamente en Gmail y copiar su ID)."
      }
    },
    "notes": [
      "Flujo principal cubre el 'happy path': recibir correo no leido y sin etiqueta, generar respuesta con IA y enviarla como reply en el mismo hilo.",
      "TODO: si se requiere mayor precision en respuestas (uso de base de conocimiento interna), sustituir el nodo 'Generar Respuesta IA' por un nodo de agente LangChain (@n8n/n8n-nodes-langchain.agent) con herramientas de recuperacion (RAG).",
      "TODO: anadir un nodo de deteccion de idioma explicito si se requiere soporte multilenguaje mas robusto.",
      "Flujo complementario sugerido (no incluido): revision humana previa al envio mediante nodo Wait + aprobacion manual, para casos de alto riesgo."
    ]
  },
  "version": 2
}
```
