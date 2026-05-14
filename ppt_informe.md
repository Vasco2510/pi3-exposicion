---
marp: true
theme: default
paginate: true
header: "Proyectos Interdisciplinarios 3 - UTEC"
footer: "Agente RAG para Orientación Sexual Anónima"
style: |
  section {
    background-color: #f0f7f4;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    color: #2c3e50;
  }
  h1 {
    color: #005088;
    text-shadow: none;
  }
  h2 {
    color: #16a085;
    border-bottom: 2px solid #16a085;
  }
  .bonus-pill {
    background: #e8f4f8;
    border-left: 5px solid #3498db;
    padding: 10px;
    font-size: 0.7em;
    border-radius: 5px;
    margin-top: 10px;
  }
  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
  }
  .highlight {
    background-color: #fff;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  }
---

# Implementación de Agente RAG

## Orientación sexual anónima para adolescentes

**Integrantes:**

- Joel Cayllahua |
- Abel Escobar 
- Piero Pilco
- Leonardo Montoya
- Luis Maquera

**Docente:** Giancarlo Espinoza Delgado
**Lugar:** El Carmen, Ica

---

# 1. Usuario en quién nos enfocamos 👤

**Perfil Central:** Adolescentes de **El Carmen (Ica)** entre 13 y 19 años.

- **Contexto:** Entornos rurales con fuerte juicio moral.
- **Hábitos:** Usuarios nativos digitales con acceso frecuente a smartphones.
- **Necesidad:** Resolver dudas sin exponer su identidad ante conocidos o personal de salud local.

<div class="bonus-pill">
<strong>Píldora Persona (Miguel Flores):</strong> Miguel tiene 16 años, teme ser juzgado en la botica del pueblo y prefiere investigar en su celular a altas horas de la noche para mantener su privacidad.
</div>

---

# Mapa de Empatía (Bonus Info) 🧠

<div class="grid-2">
<div class="highlight">
<h3>¿Qué Piensa y Siente?</h3>
<p>Miedo al "qué dirán". Siente que no hay adultos de confianza en el pueblo para hablar de sexualidad.</p>
</div>
<div class="highlight">
<h3>¿Qué Dice y Hace?</h3>
<p>Hace preguntas "en broma" para tantear. Busca en Google pero se confunde con info contradictoria.</p>
</div>
</div>

---

# 2. Problema Definido 🚩

Los adolescentes de El Carmen enfrentan una **barrera de acceso** a la salud reproductiva causada por el **miedo al estigma social**.

> "Necesitan un canal **24/7 y 100% anónimo**, porque el sistema tradicional los expone al juicio de su comunidad, aumentando el riesgo de embarazos no deseados y ETS."

<div class="bonus-pill">
<strong>Justificación:</strong> El sistema actual no garantiza el anonimato en comunidades pequeñas donde "todos se conocen", lo que aleja al usuario de la prevención.
</div>

---

# ¿Cómo podríamos...? (Bonus) 🔍

- ¿Cómo podríamos brindar orientación sin que sientan miedo al "qué dirán"?
- ¿Cómo asegurar disponibilidad inmediata en todo momento?
- ¿Cómo detectar casos que requieren derivación a un especialista real?

---

# 3. Matriz de Selección de Ideas 💡

Evaluamos múltiples soluciones basadas en **Viabilidad vs. Innovación**:

| Idea                        | Innovación | Viabilidad |
| :-------------------------- | :--------: | :--------: |
| **Agente RAG en WhatsApp**  | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Chatbot de flujo rígido     |     ⭐     |  ⭐⭐⭐⭐  |
| Telemedicina cámara apagada |   ⭐⭐⭐   |    ⭐⭐    |
| Caja anónima física         |     ⭐     |    ⭐⭐    |

<div class="bonus-pill">
<strong>Criterio Ganador:</strong> Se priorizó la facilidad de uso (WhatsApp) y la inteligencia de respuesta (LLM) sin costos elevados de infraestructura.
</div>

---

# 4. La Idea Ganadora 🏆

### **Agente RAG especializado vía WhatsApp**

Es un asistente inteligente que utiliza **Arquitectura RAG** (Retrieval-Augmented Generation) para responder dudas usando exclusivamente protocolos de salud validados.

**¿Por qué fue elegida?**

1. **Anonimato Total:** No requiere registro ni descargar apps nuevas.
2. **Confianza:** Respuestas basadas en fuentes médicas, no en "alucinaciones" de IA.
3. **Bajo Costo:** Utiliza infraestructura eficiente (Groq) para ser sostenible.

---

# ¿Por qué es innovadora? (Bonus) 🚀

<div class="grid-2">
<div class="highlight">
<strong>Tecnología RAG</strong><br>
A diferencia de un ChatGPT común, este agente consulta documentos específicos de obstetricia antes de responder.
</div>
<div class="highlight">
<strong>Triaje Inteligente</strong><br>
Capacidad de detectar "intención" para sugerir una cita con la obstetra local en casos complejos.
</div>
</div>

---

# Impacto y Valor (Bonus) ✨

- **Para el Usuario:** Espacio seguro y libre de prejuicios.
- **Para la Obstetra:** Automatiza dudas repetitivas y filtra casos críticos.
- **Valor Compartido:** Reduce costos en salud pública mediante la prevención temprana y mejora la alfabetización sexual.

---

# 5. Objetivo General 🎯

> **Implementar un prototipo de orientación sexual digital que elimine las barreras sociales de acceso mediante tecnología de lenguaje natural y anonimato garantizado.**

**¿Qué busca lograr?**

- Reducir la incidencia de ETS y embarazos adolescentes.
- Crear un puente de confianza entre el joven y el sistema de salud.
- Escalar un modelo de salud digital rural replicable.

---

# ¡Gracias por su atención! 📢

### ¿Tienen alguna pregunta?

**Proyecto:** Agente RAG para El Carmen
**Curso:** Proyectos Interdisciplinarios 3 - UTEC
