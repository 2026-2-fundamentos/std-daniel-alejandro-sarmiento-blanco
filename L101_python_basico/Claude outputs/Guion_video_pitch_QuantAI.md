# Guion del video pitch - QuantAI (máximo 5 minutos)

**Integrantes:** Daniel Alejandro Sarmiento Blanco (D), Juan Jose Monsalve Patiño (J), Alejandro Castro Parra (A).
Los tres deben aparecer en cámara y hablar. Texto hablado: unas 650 palabras (5 minutos a ritmo natural).

**Antes de grabar**

1. Ejecuten `python main.py --demo` con las APIs reales y graben la pantalla. Esa misma ejecución es la que se documenta en el PDF; si se repite, regeneren el PDF con `generar_entrega.py`.
2. En la edición, aceleren las esperas (x4 a x8) y dejen a velocidad normal los momentos clave: las líneas "Decisión:", las llamadas en paralelo, una regeneración (si ocurre), el diagnóstico y la respuesta final.
3. Tengan abiertos: `docs/arquitectura.png`, `docs/flujo.png`, la carpeta `imagenes/`, `reporte_caso_estudio.html`, `quantai/herramientas.py` y `quantai/agente.py`.
4. Suban el video a YouTube (puede ser "no listado") y pongan el enlace con `--video` al generar el PDF.

---

## Escena 1 - El problema (0:00 - 0:40) | D en cámara

**En pantalla:** portada del informe con el nombre del proyecto y los tres integrantes.

> Hola, somos Daniel, Juan José y Alejandro, y les presentamos QuantAI: análisis inteligente de los mercados financieros y evaluación del riesgo de cartera.
> Hoy muchas personas en Colombia invierten en acciones y ETF internacionales desde una aplicación, pero deciden mirando solo cuánto ganó un activo. Métricas como la volatilidad, la máxima caída o el valor en riesgo son difíciles de entender, y así terminan con carteras concentradas sin saberlo.
> QuantAI responde una pregunta concreta: ¿qué tan riesgosa es mi cartera para mi perfil y cómo debería rebalancearla? Y lo hace con un agente de IA que además genera y analiza imágenes para comunicar ese riesgo.

## Escena 2 - Arquitectura en LangChain (0:40 - 1:50) | J

**En pantalla:** `docs/arquitectura.png`; luego `agente.py` (la llamada a `create_agent`) y `herramientas.py` (un decorador `@tool`).

> El sistema tiene un solo agente construido con create_agent de LangChain 1.0. Su cerebro es Gemini, que decide en cada paso qué herramienta llamar mediante Tool Calling.
> El agente tiene seis herramientas. Las tres fijas de la práctica: generar_imagen_flux, analizar_imagen y resolver_problema. Y tres adicionales: obtener_datos_mercado, que descarga precios reales y calcula las métricas de riesgo; validar_consistencia, que comprueba si cada imagen comunica lo que dicen los datos; y generar_reporte.
> Usamos tres LLM con roles distintos: un modelo de Groq que escribe los prompts, Gemini que interpreta las imágenes y otro modelo de Groq, de 120 mil millones de parámetros, que emite el diagnóstico.
> El agente tiene memoria de la conversación, todas las respuestas se validan con esquemas Pydantic y un middleware registra cada decisión y cada herramienta en una traza.

## Escena 3 - Cómo se generan las imágenes y su prompt (1:50 - 3:00) | A

**En pantalla:** tabla de la gramática visual del informe (sección 4.5); luego una imagen generada con su prompt (del reporte HTML) y, al lado, el gráfico real del mismo activo.

> Lo más interesante es cómo controlamos al difusor. Primero convertimos las métricas en categorías: tendencia, volatilidad, caída máxima y un nivel de riesgo de 1 a 5. Cada categoría tiene un descriptor visual fijo, lo que llamamos la gramática visual: alta volatilidad son velas grandes con mechas largas, una caída severa es un desplome profundo y el riesgo se ve en el color de fondo, de verde azulado a rojo carmesí.
> Con eso armamos una ficha, y un LLM de Groq redacta automáticamente el prompt en inglés, con un ejemplo resuelto y prohibiciones: sin texto, sin números y sin el nombre del activo. Después, el código revisa el prompt y FLUX.1 schnell genera la imagen.
> Luego Gemini analiza la imagen a ciegas, sin saber qué activo es. Si su lectura no coincide con los datos, el agente decide regenerar la imagen con retroalimentación. Así la imagen no es decorativa: es una huella de riesgo que podemos medir.

## Escena 4 - Demostración funcional (3:00 - 4:20) | D (voz) con la grabación de pantalla; J y A pueden señalar en cámara

**En pantalla:** la consola de `python main.py --demo`.

> Esta es una ejecución real. El usuario tiene NVIDIA, JP Morgan, oro y bonos del Tesoro, perfil moderado y doce meses de horizonte.
> Aquí el agente llama a obtener_datos_mercado. Fíjense en las líneas "Decisión": el agente explica por qué llama cada herramienta. Ahora lanza en paralelo las cinco imágenes, una por activo y una de la cartera; después las analiza y las valida. *[Si hubo regeneración:]* Aquí la consistencia de una imagen quedó por debajo del umbral y el agente la regeneró por su cuenta.
> Con todo validado, llama a resolver_problema: el LLM clasifica el riesgo, dice si la cartera es compatible con el perfil y propone nuevos pesos. Y el sistema no le cree a ciegas: recalcula con los datos la volatilidad y la caída máxima de la cartera sugerida.
> *[Mostrar el reporte HTML y la carpeta de imágenes.]* Al final genera el reporte con las imágenes, los prompts, los análisis y la traza completa.
> *[Escribir una pregunta de seguimiento, por ejemplo "¿por qué reducir NVDA?".]* Y como tiene memoria, responde preguntas de seguimiento sin repetir el análisis.

## Escena 5 - Resultados y cierre (4:20 - 5:00) | J y A en cámara

**En pantalla:** sección "Análisis de resultados" del PDF.

> **J:** En nuestro caso de estudio *[completar con las cifras reales del PDF: riesgo de la cartera, compatibilidad y cambio de la volatilidad de X % a Y %]*.
> **A:** Aprendimos que un difusor se puede usar con rigor si se controla con una gramática visual y se valida con otro modelo, y que un agente con roles claros para cada LLM y verificación numérica es más confiable que una sola respuesta de un modelo.
> **D:** QuantAI es un proyecto académico, no una asesoría financiera. Gracias por su atención.

---

**Lista de verificación antes de entregar (cierre: 10 de diciembre, 9:50 a. m.)**

- [ ] Video de 5 minutos o menos, con los tres integrantes en cámara, subido a YouTube.
- [ ] `python generar_entrega.py --grupo N --equipo M --video URL --imagenes URL` ejecutado después de la corrida real.
- [ ] El PDF muestra "Yahoo Finance" como fuente de datos (no "SIMULACIÓN").
- [ ] Carpeta con las 5 imágenes subida a Drive y su enlace en el PDF.
- [ ] ZIP `practica3-grupo-N-equipo-M.zip` subido a Classroom; el código del ZIP es el mismo del video.
