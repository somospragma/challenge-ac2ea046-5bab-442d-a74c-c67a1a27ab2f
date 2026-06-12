# Implementar un sistema de notificaciones en tiempo real

Necesitamos implementar un sistema de notificaciones en tiempo real para una plataforma de fintech. El sistema debe permitir que diferentes microservicios se comuniquen entre sí utilizando Kafka como el intermediario de mensajes. El objetivo es garantizar que las notificaciones se entreguen de manera eficiente y en el momento correcto.

## Informacion General

| Campo | Valor |
|-------|-------|
| **Tema** | Sistemas de Mensajería con Kafka |
| **Nivel** | junior-l2 |
| **Tipo** | practical |
| **Tiempo estimado** | 3-4 horas |

## Fases del Reto

### Fase 0: Configuración del Proyecto

**Objetivo:** Obtener el proyecto base funcional enviando el Código Base a un asistente de IA, que lo analizará, corregirá errores y generará un ZIP listo para usar.

**Tiempo estimado:** 15-30 minutos

**Instrucciones:**

- Asegúrate de tener instalado para ejecutar el proyecto: Un IDE o editor de código.
- Copia todo el contenido del campo **Código Base** de este reto — incluyendo el texto de instrucciones que aparece al inicio.
- Abre un asistente de IA (Claude en claude.ai, ChatGPT o Gemini — se recomienda Claude), pega el contenido copiado en el chat y envíalo.
- El asistente analizará los archivos, corregirá errores y generará un archivo ZIP descargable. Descárgalo y extráelo en la carpeta donde quieras trabajar.
- Verifica que el proyecto arranca sin errores.

**Entregable:** El proyecto compila/arranca sin errores.

<details>
<summary>Pistas de conocimiento</summary>

- Copia el Código Base completo incluyendo el texto de instrucciones al inicio — esas instrucciones le indican al asistente exactamente qué hacer con los archivos.
- Si el asistente no genera el ZIP automáticamente al terminar el análisis, escríbele: "genera el ZIP ahora".
- Si el proyecto tiene errores al arrancar, comparte el mensaje de error con el mismo asistente para que lo corrija.

</details>

### Fase 1: Configuración Inicial

**Objetivo:** Configurar un entorno básico de Kafka para el intercambio de mensajes entre microservicios.

**Tiempo estimado:** 1 hora

**Instrucciones:**

- Configura un entorno de Kafka que permita a los microservicios enviar y recibir mensajes.

**Entregable:** Entorno de Kafka configurado y funcionando.

<details>
<summary>Pistas de conocimiento</summary>

- Piensa en cómo los microservicios se conectan y desconectan del broker de Kafka.
- Recuerda que los mensajes deben ser persistentes.

</details>

### Fase 2: Envío de Mensajes

**Objetivo:** Implementar la funcionalidad para que un microservicio envíe mensajes a través de Kafka.

**Tiempo estimado:** 1 hora

**Instrucciones:**

- Implementa la funcionalidad para que un microservicio envíe mensajes a un tópico específico en Kafka.

**Entregable:** Microservicio capaz de enviar mensajes a Kafka.

<details>
<summary>Pistas de conocimiento</summary>

- Considera la estructura de los mensajes y cómo se serializan.
- Piensa en posibles errores de conexión y cómo manejarlos.

</details>

### Fase 3: Recepción de Mensajes

**Objetivo:** Implementar la funcionalidad para que un microservicio reciba mensajes de Kafka.

**Tiempo estimado:** 1 hora

**Instrucciones:**

- Implementa la funcionalidad para que un microservicio reciba mensajes de un tópico específico en Kafka.

**Entregable:** Microservicio capaz de recibir mensajes de Kafka.

<details>
<summary>Pistas de conocimiento</summary>

- Considera cómo procesar los mensajes recibidos y cómo manejar posibles desbordamientos.
- Piensa en la latencia y cómo minimizarla.

</details>

## Dimensiones Evaluadas

- **queEs**: ¿Qué es Kafka y por qué se utiliza en este escenario?
- **comoSeUsa**: ¿Cómo se configura un entorno de Kafka para la comunicación entre microservicios?
- **erroresComunes**: ¿Qué errores comunes pueden ocurrir al enviar o recibir mensajes en Kafka y cómo los manejas?

## Criterios de Evaluacion

- Entorno de Kafka configurado y funcionando.
- Microservicio capaz de enviar mensajes a Kafka.
- Microservicio capaz de recibir mensajes de Kafka.

---

*Reto generado automaticamente por Challenge Generator - Pragma*
