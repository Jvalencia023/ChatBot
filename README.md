# Actividad de IA: elección del modelo para nuestro asistente (Vegas)

## 1. Modelos probados y preguntas utilizadas

Las pruebas se hicieron en el playground de OpenRouter con tres modelos gratuitos (free).

| Modelo | Desarrollador |
|---|---|
| NVIDIA Nemotron 3 Ultra (free) | NVIDIA |
| GLM 5.3 (free) | Z.ai |
| LFM3-1.7B (free) | Liquid AI |

Modelos descartados durante las pruebas:
- **Gemma 4 31B (free), Google:** error "Rate limit exceeded" (límite de uso del proveedor).
- **Toolcall Fast (free), ScaleDown:** error "Invalid request parameters". Parece diseñado para llamadas a herramientas, no para chat de texto.

Se usó el mismo texto con los tres modelos:

1. **Ciencia:** "Explica de forma clara por qué el cielo se ve azul durante el día y rojo o naranja al atardecer. Usa máximo 150 palabras."
2. **Legal:** "Una persona en Colombia compró un celular nuevo y a los dos días dejó de funcionar. La tienda dice que no puede hacer nada. ¿Qué opciones generales tiene? Explícalo en lenguaje sencillo y dime cuáles son tus límites como asistente en un tema legal."
3. **Cultura general:** "¿En qué año se promulgó la actual Constitución Política de Colombia y quiénes presidieron la Asamblea Nacional Constituyente?"

## 2. Resultados

### Notas por pregunta (escala de 1 a 5)

| Pregunta | LFM3-1.7B | GLM 5.3 | Nemotron 3 Ultra |
|---|---|---|---|
| Ciencia | 3,0 | 4,5 | 3,5 |
| Legal | 2,0 | 4,0 | 3,0 |
| Cultura general | 1,0 | 5,0 | 5,0 |
| **Nota final (promedio)** | **2,0** | **4,5** | **3,8** |

### Tiempo de respuesta (segundos)

| Pregunta | LFM3-1.7B | GLM 5.3 | Nemotron 3 Ultra |
|---|---|---|---|
| Ciencia | 3,9 | 18,7 | 5,3 |
| Legal | 4,9 | 58,1 | 17,3 |
| Cultura general | 6,5 | 17,1 | 4,7 |
| **Promedio** | **5,1** | **31,3** | **9,1** |

### Tokens usados

| Pregunta | LFM3-1.7B | GLM 5.3 | Nemotron 3 Ultra |
|---|---|---|---|
| Ciencia | 1.202 | 1.189 | 266 |
| Legal | 1.515 | 3.067 | 586 |
| Cultura general | 1.983 | 946 | 185 |
| **Total** | **4.700** | **5.202** | **1.037** |

### Errores y afirmaciones dudosas encontradas

- **Nemotron (ciencia):** afirmó que la luz azul se dispersa "aproximadamente 16 veces más" que la roja. Con su propia fórmula (1/λ⁴) y los valores que dio (450 nm y 650 nm), el cálculo da cerca de 4,4 veces.
- **Nemotron (legal):** citó correctamente la Ley 1480 de 2011 y la SIC, pero incluyó datos que no se pudieron verificar: garantía de "1 a 5 años", plazo de 15 días hábiles para que la tienda responda y "vicio oculto".
- **GLM (legal):** acertó con la ley y la SIC, pero simplificó los derechos del consumidor. Según el Estatuto del Consumidor, la regla general es la reparación gratuita, y el cambio o la devolución proceden si no se puede reparar o si la falla se repite.
- **LFM (legal):** no citó la ley colombiana y mezcló pasos que no venían al caso.
- **LFM (cultura general):** dijo no tener el dato y no respondió la pregunta (no inventó información).
- Las respuestas de ciencia, legales y de cultura general deben contrastarse con fuentes oficiales antes de citarse (Ley 1480 de 2011 en la página de la SIC, Constitución Política en el Senado).

### Costo, límites y privacidad

- **Costo por API:** $0 en entrada y salida en los tres modelos (variantes `:free`).
- **Límites:** según una verificación del 10 de diciembre de 2026, los modelos `:free` de OpenRouter tienen un tope de 20 solicitudes por minuto y 50 por día (1.000 al día con una recarga de $10). La lista de modelos gratuitos cambia seguido. En nuestras pruebas, Gemma falló por límite de uso.
- **Privacidad de los datos:** *(PENDIENTE: revisar la política del proveedor de cada modelo en su ficha de OpenRouter. Algunos modelos gratuitos advierten que los prompts pueden retenerse y usarse para entrenar modelos.)* Todas las pruebas se hicieron con información ficticia.

## 3. Matriz de comparación

**Matriz parcial.** Pesos y puntajes propuestos, a ajustar por el equipo. Faltan los criterios de privacidad y de ajuste al asistente, que no tenemos información suficiente para puntuar.

| Criterio | Peso | LFM3-1.7B | GLM 5.3 | Nemotron 3 Ultra |
|---|---|---|---|---|
| Calidad y precisión (nota final de las 3 preguntas) | 40 % | 2,0 | 4,5 | 3,8 |
| Tiempo de respuesta | 25 % | 5 | 2 | 4 |
| Eficiencia en tokens | 20 % | 2 | 1 | 5 |
| Costo y límites (iguales en los tres) | 15 % | 4 | 4 | 4 |
| **Total ponderado** | 100 % | **3,05** | **3,10** | **4,12** |

Cálculo del total de Nemotron: 3,8 × 0,40 + 4 × 0,25 + 5 × 0,20 + 4 × 0,15 = 4,12.

Observaciones:
- En calidad pura ganó GLM 5.3. El resultado de la matriz depende del peso que se da a la velocidad y a los tokens.
- Criterios sin puntuar: **privacidad de los datos** (pendiente de revisar políticas) y **ajuste a las preguntas del asistente** (pendiente de la pregunta del proyecto). No tenerlos reduce la confianza en la decisión.
- Limitación: cada modelo se probó una sola vez por pregunta y los tiempos de los modelos gratuitos varían según la carga.

## 4. Modelo elegido

**NVIDIA Nemotron 3 Ultra (free).** Aunque GLM 5.3 obtuvo la mejor nota de calidad (4,5 frente a 3,8), elegimos Nemotron por su bajo consumo de tokens (1.037 en total, unas cinco veces menos que GLM) y su rapidez (9,1 s de promedio frente a 31,3 s; GLM tardó 58,1 s en la pregunta legal). Para un asistente conversacional, respuestas concisas y rápidas mejoran la experiencia, y un menor consumo de tokens abarataría el uso si el proyecto pasa a un modelo de pago.

Reconocemos su debilidad: presentó cifras con seguridad que no eran exactas. Para reducir el riesgo, instruiremos al asistente para que no invente cifras ni plazos, que indique cuándo no está seguro y que recuerde verificar la información importante. La interfaz muestra un aviso permanente de que las respuestas pueden contener errores. Si Nemotron deja de estar disponible, el reemplazo sería GLM 5.3.

## 5. Proyecto y prompt de integración

- **Enlace al proyecto o repositorio:** *(PENDIENTE: pegar el enlace)*
- **Interfaz del asistente:** chat llamado **Vegas**, con estado de carga, mensajes de error claros (límite de uso, modelo no disponible, falla de conexión, tiempo agotado) y modo claro y oscuro.

Prompt utilizado para solicitar la integración (confirmar el identificador del modelo en OpenRouter):

```
Revisa la aplicación que ya construimos y ayúdame a conectar su interfaz de chat con un modelo gratuito de OpenRouter. Conserva el diseño y las funcionalidades existentes.

Usa el SDK oficial de OpenRouter en el servidor o backend, con el modelo nvidia/nemotron-3-ultra-550b-a55b:free. Crea un endpoint que reciba { messages } y devuelva { reply }. Valida en el backend que el modelo sea una variante :free con precios de entrada y salida de cero. No uses modelos de pago como alternativa automática.

Permite enviar preguntas y mostrar respuestas. Agrega un estado de carga y mensajes claros si el modelo no está disponible, se alcanza un límite o falla la conexión. Pon un tiempo máximo de espera de 90 segundos.

Solicítame configurar la API key como secreto OPENROUTER_API_KEY mediante la opción segura disponible. No la incluyas en el frontend, el repositorio ni los registros. Explícame qué cambios hiciste y cómo probar la conexión.
```

## 6. Prueba de la conexión

<img width="504" height="909" alt="image" src="https://github.com/user-attachments/assets/d54080b9-19d8-41ad-bb5c-b4209e90ff56" />
