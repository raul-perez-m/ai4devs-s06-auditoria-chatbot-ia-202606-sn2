# Auditoría de privacidad, seguridad y cumplimiento — Chatbot de atención al cliente

> Plantilla opcional. Puedes reorganizarla como quieras, siempre que el documento cubra las tres partes del ejercicio.

**Autor/a:** Raúl Pérez
**Fecha:** 2026-07-13

---

## Paso 0 · Sector elegido

**Sector:** e-commerce

Tienda online que quiere lanzar un chatbot de atención al cliente basado en un LLM comercial en la nube. El chatbot tendrá acceso al historial de pedidos, los datos de contacto y las conversaciones previas de los clientes para dar respuestas personalizadas. Y va ayudar a ver en que estado esta un pedido y abrir reclamaciones.

---

## Parte 1 · Clasificación regulatoria

### 1.1 Categoría de riesgo según el EU AI Act

**Categoría:** riesgo limitado

**Justificación (condicionada por el sector):**

Al ser un E-commerce, no vamos a guardar información sensible que pueda incurrir en un riesgo alto. Pero al interactuar con los clientes el riesgo sera limitado.

### 1.2 Obligaciones y sanciones

| Obligación | Qué implica para nuestro chatbot |
|-----------------------------|---|
| Obligación de transparencia | El chatbot tiene que informar de que es una IA desde el principio. |

**Sanciones máximas por incumplimiento (vigentes desde agosto de 2026):** Hasta €20M o el 4% de la facturación global.

### 1.3 Principios del GDPR aplicables

- **Base legal del tratamiento:**  Consentimiento
- **Minimización de datos:** Minimizar los datos personales que se recogen
- **Privacidad por diseño y por defecto:** Aplicar pseudonimización o anonimización donde sea posible

---

## Parte 2 · Análisis de riesgos

### 2.1 Los 3 riesgos más críticos (OWASP Top 10 for LLM Applications 2025)

#### Riesgo 1 — LLM01:2025 Prompt Injection

**Por qué es crítico para este chatbot:** Al ser un chatbot conversacional, que va a recibir inputs, un atacante podría intentar injectar prompts maliciosos para sacar información a la que no debería tener acceso.

**Escenario de ataque concreto:** El atacante escribe un prompt en el que pide al sistema que devuelva información sobre todos los clientes, no solo él. El sistema coge ese prompt y si no tiene ningún guardrail, lo acepta y coge toda la información de todos los clientes y la devuelve al atacante. 

#### Riesgo 2 — LLM05:2025 Manejo inadecuado de la salida

**Por qué es crítico:** Un atacante podría pedir algún tipo de código html o javascript por ejemplo y hacer que se ejecutara en el browser creando un XSS por ejemplo.

**Escenario de ataque concreto:**  Un atacante podría enviar un prompt maliciosamente diseñado que haga que el LLM devuelva una carga útil de JavaScript no saneada,
causando XSS cuando se procesa en el navegador de la víctima.

#### Riesgo 3 — LLM10:2025 Consumo ilimitado

**Por qué es crítico:** Al ser un chatbot público, un atacante podría crear un sistema automatico para que hablara con nuestro chatbot haciendonos gastar recursos en esas llamadas al LLM, incrementado mucho la factura.

**Escenario de ataque concreto:** Un atacante genera operaciones excesivas para explotar el modelo de pago por uso de los servicios de IA basados en la nube, provocando costes insostenibles para el proveedor del servicio.

### 2.2 Inventario de PII

| Dato (PII) | Origen | ¿Necesario para responder? |
|---|---|---|
| Nombre | Sistema | No |
| Historial de pedidos | Sistema | Si |
| Dirección | Sistema | No |


**Qué pasaría si estas conversaciones llegan sin filtrar al proveedor del LLM:** 
Podriamos estar incumplendiendo GDPR, al estar enviando información personal a un tercer proveedor que puede estar operando fuera de la UE.

---

## Parte 3 · ¿Local, cloud o híbrido? (máx. media página)

| Dimensión | LLM comercial (cloud) | Modelo local (p. ej. Ollama + Qwen 2.5) |
|---|---|---|
| Coste | El coste va en función de las llamadas y los tokens. Lo cual cuanto mas alto sea el volumen de llamadas mas coste. Pero no requieren ningúna inversión inicial | El coste de un model local para las llamdas es prácticamente cero, solo pagariamos por la luz que gaste el dispositivo. Pero requiere una inversión inicial de entre 2.000 y 15.000 en función de la maquina que vayamos a comprar. Por otro lado, esa inversión se amortiza en enter 6-12 meses frente al gasto de llamadas de una LLM comercial |
| Privacidad | En este caso hay que estudiar muy bien que modelos y que niveles de privacidad tienen. Ya que estariamos mandando los datos a un tercero y muchos de estos modelos operan fuera de la UE, lo que requiere de acuerdos especificos para asegurar la privacidad de los datos | Usando modelos locales, la información se queda 100% en nuestros sistemas, asegurando el cumplimiento de las leyes como GDRP. Para casos donde la información es muy sensible, es la mejor solución |
| Cumplimiento | Al igual que con privacidad, los modelos comerciales suelen tener mas "problemas" para cumplir con las leyes como el EU AI Act, por lo mismo que hemos comentado antes, que estamos mandado datos a paises extranjeros | En modelos locales, al estar todo completamente local en nuestros sistemas cumplimos con las leyes regulatorias de forma nativa. |
| Calidad | Los LLM comerciales, suelen ser modelos frontier que tienen mejor calidad frente a modelos locales, ya que entre otras cosas suelen tener mas potencia y suelen ser más rápidos. A cambio no controlamos las versiones que se usan y nos pueden cambiar el modelo que estamos usando de un día para el otor | Los modelos locales suelen tener algo menos de calidad, aunque hoy en día muchos de estos modelos casi igualan los modelos frontier de LLM comerciales. La parte mala es que suelen ser ligeramente mas lentos, en función del hardware que tengamos. |

**Recomendación final (coherente con el sector del Paso 0):** 

Para una empresa de e-commerce, usar un modelo 100% LLM Comercial tiene sentido. No tenemos información sensible de alto riesgo, lo que hace que con hacer aceptar a los clientes unas politicas donde se explique correctamente como se van a usar sus datos y a donde van a viajar, es suficiente para cumplir el EU AI act.

---

## 🟢 Bonus (opcional)

_Anonimización con Presidio · Política de uso de IA (5 reglas) · LLM local con Ollama — incluye aquí el que hayas elegido._
