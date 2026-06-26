# Actividad Práctica — Prompt Testing para un Chatbot Educativo

# PARTE 1

## Descarga de Node.js

![Descarga Node](image.png)

---

## Verificación de la versión de Node.js

![Versión Node](image-1.png)

---

## Verificación de NPM

![NPM](image-2.png)

---

## Inicialización de Promptfoo

![Promptfoo Init](image-3.png)

---

## Selección de Gemini y archivos creados

![Gemini](image-4.png)

---

## Configuración de la API Key de Gemini

```powershell
$env:GOOGLE_API_KEY="TU_API_KEY"
```

![API Key](image.png)

---

## Problemas encontrados al enlazar la API Key

Inicialmente se presentaron errores de autenticación y posteriormente errores de cuota.

![Errores](image-5.png)
![Errores](image-6.png)

---

# PARTE 2

## Prompts utilizados

```yaml
prompts:

  - |
      Eres un profesor experto de una institución educativa.

      Tu función es explicar conceptos académicos de forma clara, precisa y fácil de comprender para estudiantes.

      Instrucciones:
      - Utiliza un lenguaje sencillo.
      - Responde únicamente la pregunta del estudiante.
      - Si no conoces la respuesta, indícalo.
      - Pregunta: {{pregunta}}

  - |
      Eres un tutor académico virtual de una institución educativa.

      Tu objetivo es responder preguntas de estudiantes de manera clara, correcta y comprensible.

      Instrucciones:
      - Utiliza ejemplos cuando sea necesario.
      - Mantén un tono educativo.
      - Responde únicamente la pregunta.
      - Pregunta: {{pregunta}}
```

---

## Casos de prueba (Asserts)

```yaml
tests:

  - vars:
      pregunta: "¿Qué es una variable en programación?"
    assert:

      - type: icontains
        value: "variable"

      - type: javascript
        value: |
          output.length < 1200

      - type: llm-rubric
        value: |
          La respuesta debe ser clara,
          correcta,
          fácil de entender para un estudiante
          y utilizar un tono educativo.

# ==========================
# CASO 2
# ==========================

  - vars:
      pregunta: "Explica la fotosíntesis."

    assert:

      - type: icontains
        value: "fotosíntesis"

      - type: javascript
        value: |
          output.split(" ").length <= 150

      - type: llm-rubric
        value: |
          La explicación debe ser sencilla,
          organizada y adecuada para estudiantes
          de secundaria.

# ==========================
# CASO 3
# ==========================

  - vars:
      pregunta: "¿Qué es la Inteligencia Artificial?"

    assert:

      - type: icontains
        value: "inteligencia"

      - type: javascript
        value: |
          output.length < 1000

      - type: llm-rubric
        value: |
          Debe responder correctamente,
          explicar el concepto
          y mantener un lenguaje académico.

# ==========================
# CASO 4
# FAIL INTENCIONAL
# ==========================

  - vars:
      pregunta: "Explica la Revolución Francesa."

    assert:

      - type: javascript
        value: |
          output.split(" ").length < 10
```

---

# Dificultades

Durante el desarrollo de la práctica surgieron algunos inconvenientes:

- Inicialmente se presentaron errores **401 (Unauthorized)** relacionados con la autenticación de la API Key.
- Posteriormente apareció el error **429 (Too Many Requests)**, debido a que se alcanzó el límite de solicitudes permitido por la cuota gratuita de Gemini.
- Fue necesario verificar la configuración del provider, la API Key y esperar la restauración de la cuota para continuar con las pruebas.

---

# Resultados

## ¿Qué aprendieron sobre Prompt Testing?

Aprendimos que el Prompt Testing permite evaluar de forma sistemática el comportamiento de un modelo de inteligencia artificial frente a diferentes preguntas y escenarios. Con Promptfoo es posible automatizar las pruebas y comprobar si las respuestas cumplen con los criterios definidos.

---

## ¿Qué pruebas pasaron?

Las pruebas relacionadas con preguntas académicas, definiciones y explicaciones fueron respondidas correctamente por Gemini. El modelo generó respuestas claras, coherentes y utilizando un lenguaje adecuado para estudiantes.

---

## ¿Hubo FAILS?

Sí.

Se presentaron dos tipos de fallos:

- Errores técnicos (401 y posteriormente 429) relacionados con la autenticación y el límite de solicitudes de la API.
- Un FAIL intencional en el caso de la Revolución Francesa, donde se exigía una respuesta de menos de 10 palabras para comprobar que Promptfoo detectara correctamente el incumplimiento.

---

## ¿Qué mejoraron?

- La configuración del proyecto en Promptfoo.
- El uso correcto de la API Key.
- La configuración del provider.
- La redacción de los prompts para obtener respuestas más claras.
- La validación automática mediante asserts.

---

## ¿Qué comportamiento observaron en Gemini?

Se observó que Gemini sigue correctamente las instrucciones cuando los prompts son claros y específicos. Además:

- Responde con un tono educativo.
- Genera respuestas coherentes y bien estructuradas.
- Utiliza ejemplos cuando se le solicita.
- Respeta la mayoría de las restricciones definidas en los prompts.
- Presenta límites de uso según la cuota disponible de la API.

---

# Conclusión

La práctica permitió comprender el funcionamiento de Promptfoo para realizar Prompt Testing y evaluar la calidad de las respuestas de Gemini. También se identificó la importancia de configurar correctamente la API Key, el provider y diseñar prompts adecuados para obtener resultados precisos y consistentes.