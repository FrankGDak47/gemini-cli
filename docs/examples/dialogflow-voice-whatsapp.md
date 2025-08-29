# Guía: Agente de Dialogflow para llamadas y WhatsApp 24/7 en español

Esta guía explica cómo crear un agente de Dialogflow que atienda llamadas telefónicas y mensajes de WhatsApp en español las 24 horas del día. Como ejemplo se utiliza el restaurante **Can Lampazas Paralelo** (bichotelabs.com) de Barcelona, España, pero los pasos funcionan para cualquier organización.

## Requisitos previos

1. Un proyecto de Google Cloud con facturación habilitada.
2. La API de Dialogflow CX, Cloud Speech-to-Text y Cloud Text-to-Speech activadas.
3. [gcloud](https://cloud.google.com/sdk/docs/install) instalado y autenticado: `gcloud auth login`.
4. Nodo `>=20` y `npm` para ejecutar scripts de ejemplo.
5. Una cuenta de WhatsApp Business o Twilio para integrar mensajes.

## Crear el agente

```bash
# Establece tu proyecto
PROJECT_ID="tu-proyecto"
gcloud config set project "$PROJECT_ID"

# Crea el agente con idioma español y zona horaria local
REGION="europe-southwest1"
AGENT_DISPLAY_NAME="Can Lampazas Recepcion"
DEFAULT_LANGUAGE="es"
TIME_ZONE="Europe/Madrid"

curl -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  "https://$REGION-dialogflow.googleapis.com/v3/projects/$PROJECT_ID/locations/$REGION/agents" \
  -d '{
    "displayName": "'"$AGENT_DISPLAY_NAME"'",
    "defaultLanguageCode": "'"$DEFAULT_LANGUAGE"'",
    "timeZone": "'"$TIME_ZONE"'",
    "description": "Recepción 24/7 para Can Lampazas Paralelo"
  }'
```

El comando anterior crea un agente de Dialogflow CX en español con la zona horaria especificada.

## Automatización con Terraform

Si prefieres administrar la infraestructura como código, Terraform permite crear el agente y habilitar servicios sin comandos manuales.

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = ">= 5.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = "europe-southwest1"
}

resource "google_project_service" "dialogflow" {
  service = "dialogflow.googleapis.com"
}

resource "google_dialogflow_cx_agent" "can_lampazas" {
  display_name          = "Can Lampazas Recepcion"
  default_language_code = "es"
  time_zone             = "Europe/Madrid"
  description           = "Recepción 24/7 para Can Lampazas Paralelo"
}

resource "google_cloud_run_domain_mapping" "webhook" {
  location = var.region
  name     = "api.bichotelabs.com"
  spec {
    route_name = google_cloud_run_service.webhook.name
  }
}
```

Ejecuta `terraform init` y luego `terraform apply` para aprovisionar automáticamente el agente y exponer el Webhook en tu dominio `bichotelabs.com`.

## Configurar voz con acento nacional

Para usar un acento marcado y agradable, configura las respuestas de voz con Cloud Text-to-Speech usando un timbre español. Por ejemplo:

```json
{
  "languageCode": "es-ES",
  "name": "es-ES-Neural2-B",
  "ssmlGender": "FEMALE"
}
```

Incluye esta configuración en las respuestas del agente o en la integración de telephony para obtener una voz femenina española natural.

## Integración telefónica

1. En la consola de Dialogflow CX ve a **Integrations > Telephony**.
2. Habilita el **Dialogflow Telephony Gateway**.
3. Asocia un número telefónico (puede ser de Twilio o un proveedor SIP) para recibir llamadas 24/7.
4. Configura los prompts iniciales con la voz anterior.

## Integración con WhatsApp

1. Usa Twilio o Meta WhatsApp Cloud API.
2. Configura un Webhook que envíe mensajes entrantes a tu agente de Dialogflow.
3. En Twilio, registra la URL del Webhook (por ejemplo, Cloud Functions o Cloud Run) que conecte con el agente.

Ejemplo de función de reenvío mínima en Node.js:

```javascript
import express from "express";
import fetch from "node-fetch";

const app = express();
app.use(express.json());

app.post("/webhook", async (req, res) => {
  const query = req.body.Body;
  const response = await fetch(`https://${process.env.REGION}-dialogflow.googleapis.com/v3/projects/${process.env.PROJECT_ID}/locations/${process.env.REGION}/agents/${process.env.AGENT_ID}/sessions/-:detectIntent`, {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${process.env.GOOGLE_ACCESS_TOKEN}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      queryInput: {
        text: { text: query },
        languageCode: "es"
      }
    })
  });
  const json = await response.json();
  const reply = json.queryResult.responseMessages[0]?.text?.text?.[0] || "";
  // Enviar `reply` de regreso al usuario vía API de WhatsApp
  res.send("ok");
});

app.listen(8080);
```

Esta función muestra cómo reenviar mensajes de WhatsApp hacia Dialogflow y devolver la respuesta.

## Personalización y dominio

- Ajusta nombres, descripciones y mensajes del agente para reflejar la identidad del **Restaurante Can Lampazas Paralelo**.
- Publica recursos web o formularios personalizados en `bichotelabs.com` que enlacen con tu número de WhatsApp o teléfono.
- Utiliza Terraform para mapear servicios como el Webhook a subdominios públicos (por ejemplo, `api.bichotelabs.com`) y mantener la infraestructura versionada.

## Próximos pasos

1. Define intents y respuestas específicas para tu servicio de recepción.
2. Entrena y prueba el agente desde la consola de Dialogflow.
3. Despliega la función de Webhook y verifica las integraciones.
4. Monitorea la actividad y ajusta el agente conforme recibas llamadas o mensajes.

Con estos pasos tendrás un agente de Dialogflow listo para recibir llamadas y mensajes de WhatsApp las 24 horas en español.
