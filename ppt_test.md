---
marp: true
theme: default
paginate: true
header: "Proyectos Interdisciplinarios 3 - UTEC"
footer: "Agente RAG para Orientación Sexual Anónima"
style: |
  section {
    background-color: #FFFDF5; /* Color arena clara/crema */
    font-family: 'Georgia', serif;
    color: #3E2723; /* Marrón oscuro para legibilidad */
    padding: 40px;
  }
  h1 {
    color: #A0522D; /* Terracota / Color arcilla */
  }
  h2 {
    color: #D2691E; /* Color arena dorada / bronce */
    border-bottom: 2px solid #D2691E;
    margin-bottom: 20px;
  }
  .bonus-info {
    background: #FDEBD0; /* Fondo naranja muy suave */
    border-left: 5px solid #A0522D;
    padding: 15px;
    font-size: 0.85em;
    border-radius: 4px;
    margin-top: 20px;
    color: #5D4037;
  }
  table {
    width: 100%;
    margin-top: 20px;
    border-collapse: collapse;
  }
  th {
    background-color: #A0522D;
    color: white;
    padding: 10px;
  }
  td {
    padding: 10px;
    border: 1px solid #D7CCC8;
  }
---

# Implementación de Agente RAG

## Orientación sexual anónima para adolescentes

**Integrantes:**
**Integrantes:**
- Joel Cayllahua
- Abel Escobar
- Piero Pilco
- Leonardo Montoya
- Luis Maquera


**Docente:** Giancarlo Espinoza Delgado
**Lugar:** El Carmen, Ica

---

# 1. Usuario enfocado

El proyecto se centra en adolescentes de 13 a 19 años de la comunidad de El Carmen, Ica.

- **Perfil:** Jóvenes nativos digitales con acceso a smartphones.
- **Contexto:** Entorno rural con barreras sociales y juicio moral.
- **Necesidad:** Acceso a información veraz sin la exposición pública que implica acudir a centros de salud locales.

<div class="bonus-info">
<strong>Información complementaria (Ficha Técnica Persona):</strong> 
El usuario tipo (ej. Miguel, 16 años) presenta frustración por no encontrar canales de comunicación seguros y motivación por obtener orientación técnica sin ser juzgado por su entorno social.
</div>

---

# 2. Problema definido

Los adolescentes de El Carmen enfrentan una barrera de acceso a la salud reproductiva debido al estigma social.

- **Definición:** El miedo al juicio de la comunidad impide que los jóvenes busquen información preventiva.
- **Consecuencia:** Aumento del riesgo de embarazos no deseados y contagio de ITS.

<div class="bonus-info">
<strong>Justificación:</strong> La falta de privacidad en las interacciones presenciales dentro de comunidades pequeñas es el factor determinante que aleja al usuario de los servicios de salud tradicionales.
</div>

---

# 3. Matriz de selección de ideas

Comparativa de soluciones evaluadas según innovación y viabilidad técnica:

| Idea                        | Nivel de Innovación | Viabilidad Técnica |
| :-------------------------- | :------------------ | :----------------- |
| **Agente RAG vía WhatsApp** | Alta                | Alta               |
| Chatbot de flujo rígido     | Baja                | Media              |
| Telemedicina tradicional    | Media               | Baja               |
| Campañas físicas anónimas   | Baja                | Media              |

<div class="bonus-info">
<strong>Criterio de elección:</strong> Se seleccionó el Agente RAG por su escalabilidad, bajo costo de implementación y alta tasa de adopción al utilizar una plataforma familiar (WhatsApp).
</div>

---

# 4. La idea ganadora

### Asistente virtual basado en arquitectura RAG

Es un agente inteligente que utiliza Retrieval-Augmented Generation para proporcionar respuestas precisas basadas exclusivamente en protocolos médicos validados.

**Razones de selección:**

- **Anonimato:** No requiere registro de usuario.
- **Precisión:** Reduce las alucinaciones de la IA al consultar documentos médicos específicos.
- **Accesibilidad:** Funciona en dispositivos básicos mediante chat.

---

# 5. Objetivo general

Implementar un prototipo de orientación sexual digital que elimine las barreras de acceso mediante tecnología de lenguaje natural.

**Propósitos principales:**

1. Facilitar información confiable 24/7.
2. Reducir la incidencia de riesgos en salud reproductiva en adolescentes.
3. Crear un puente de confianza entre el usuario y el sistema de salud.

---

# Cierre

El proyecto propone una solución tecnológica adaptada a la realidad rural, priorizando la privacidad del usuario.

**¿Tienen alguna pregunta?**
