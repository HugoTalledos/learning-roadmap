---
title: "El evaluador: Cómo piensa Mercurio"  
date: 2026-12-20  
project: "mercurio"  
category: ""  
tags: ["agentes-ia","arquitectura","langgraph","side-project"]  
draft: false

---

Ha pasado bastante desde la última publicación. En la entrada anterior dejamos al motor de búsqueda guardando ofertas en la base de datos y avisándole al evaluador con un webhook. En esta vamos a continuar con la parte "inteligente" del bot.

## Mercurio

El segundo componente de Mercurio es el evaluador. Este es el encargado de valorar las ofertas almacenadas en la base de datos y notificarme las que superen el umbral de aceptación. Además, cuenta con algunas capacidades extra, como modificar mi perfil profesional o adaptar mi hoja de vida a la oferta a la que quiero aplicar.

![Arquitectura de Mercurio: el buscador local guarda las ofertas en Firestore y avisa por webhook al agente en Cloud Run, que las evalúa y las envía por Telegram; ambos comparten la librería job_contracts](../../../assets/mercurio/arquitectura.png)

### ¡Evaluemos una oferta!
Esta es la parte "inteligente" del proceso, que cuenta con 5 pasos: punto de entrada, obtención de contexto, enriquecimiento de la oferta, puntuación de la oferta y notificación.

![Flujo de evaluación: la entrada HTTP carga el perfil y las ofertas pendientes; cada oferta se enriquece, se puntúa con JEV y, si llega a 70, se notifica por Telegram, guardando cada avance en Firestore](../../../assets/mercurio/evaluacion-de-ofertas.png)

#### 1. Punto de entrada
En este caso, el agente no es proactivo, y es una decisión intencional: esto es un experimento y no quiero terminar el mes con una factura enorme. Por eso, el agente tiene una capa de entrada: una aplicación FastAPI que expone el endpoint `/webhooks/inference`. De esta manera, cuando el buscador termina, le notifica al agente para que inicie el proceso.

Como el buscador no hace nada con la respuesta del evaluador, no tiene mucho sentido dejarlo esperando. Para una única oferta, el tiempo de espera sería insignificante; sin embargo, la evaluación de 20 ofertas podría tardar varios minutos. Es por esto que lo único que hace el endpoint es disparar la evaluación como una tarea en segundo plano y responderle inmediatamente al buscador con un código `200`.

#### 2. ¿Quién soy?
Recibir notificaciones de ofertas que otro sistema buscó previamente, con palabras clave que yo configuré, no es muy diferente de usar un buscador. Por esto era fundamental que Mercurio me conociera. Así que, en este punto, Mercurio va a una base de datos NoSQL que contiene mi perfil profesional. De este modo me aseguro de que tenga un punto de comparación y de recibir notificaciones que valga la pena revisar. Este perfil no se crea durante la evaluación, solo se consulta.

Para armar el perfil tomo en cuenta un par de cosas:

**1. Hoja de vida**: el agente tiene acceso a una versión en `.md` de mi hoja de vida. De esta forma puede leerla y revisar con qué tecnologías he trabajado, cuánto tiempo llevo usándolas y qué problemas he resuelto. Básicamente, evaluar mi experiencia.

**2. Repositorios**: como me gusta experimentar con algunas tecnologías y tengo proyectos que no se reflejan en mi hoja de vida, el agente tiene acceso a mi perfil de GitHub. De este modo, lee mis repositorios y extrae un resumen de ellos, para así ampliar mi perfil a tecnologías con las que quizá no he trabajado de manera profesional, pero de las cuales tengo una noción.

Con estas dos cosas, el agente puede inferir mi perfil. Ahora, si bien soy una persona a la que le gusta aprender algo nuevo seguido, mi perfil no cambia tan rápido como para que valga la pena reconstruirlo en cada corrida. Por eso, solo se actualiza en dos casos: cuando cambia mi hoja de vida o, si lo que cambió fueron mis repositorios, como mucho una vez cada 30 días. Y si no quiero esperar, también puedo pedirlo bajo demanda desde Telegram.

Una vez que el agente tiene una primera inferencia, me notifica con un borrador, y yo puedo pedirle que lo corrija, por si extrajo información que quizá no es del todo cierta.

![Construcción del perfil profesional: el agente lee la hoja de vida, resume los repositorios, infiere el perfil con un LLM, aplica las correcciones confirmadas, lo guarda en Firestore e informa por Telegram](../../../assets/mercurio/perfil-profesional.png)

#### 3. Enriquecimiento de la oferta

En la notificación me interesa ver dos datos para saber rápidamente si descarto la oferta o no: el idioma obligatorio y el rango salarial. Pero pedirle al modelo "extrae el salario" tiene un riesgo evidente: que se lo invente o que "asuma" algo que la oferta nunca dijo.

La solución fue dividir el trabajo:

1. **El código busca candidatos.** Con expresiones regulares, encuentra los fragmentos de la descripción que mencionan un idioma (`English`, `inglés`, `portugués`...) o algo con forma de rango salarial (`$3.000 - $4.000`, `USD 50 to 70`...). Como máximo, ocho candidatos por campo.
2. **El modelo elige.** Le pregunto "¿cuál de estos fragmentos expresa el rango salarial ofrecido?" y le doy como opciones `candidate_0`, `candidate_1`... y `none`.
3. **El código verifica.** La opción elegida tiene que existir en la lista y el fragmento tiene que aparecer literalmente en la descripción. Si la confianza es menor a 0,8, el dato simplemente no se muestra.

Si ninguna expresión regular encontró nada, ni siquiera se llama al modelo.

El resultado: el modelo nunca escribe texto que termine en mi notificación. Solo señala un fragmento que ya estaba ahí. En el peor caso, se equivoca de fragmento o dice `none`, pero no puede inventarse un salario.

Este patrón lo resumo así: **el código acota el espacio de respuestas y el modelo solo decide dentro de él**. Es mi forma de tener el criterio de un modelo con la menor incertidumbre posible.

En este punto noté algo interesante. Un LLM tradicional predice cuál es el token que sigue después del anterior. Aun con las limitantes que puse, el modelo podía descartar opciones válidas en su cadena de pensamiento. Así que quizá esta no es una tarea para un LLM.

Por eso opté por JEV, un modelo de inteligencia artificial diseñado para tomar decisiones. JEV recibe un bloque de estado y preguntas tipadas, y responde con probabilidades y una confianza calibrada. No redacta ni conversa, y eso es justo lo que necesito en este punto. El patrón es el mismo, solo cambia quién elige.

#### 4. Puntuación de la oferta

Esta es, para mí, la parte más interesante de todo el componente.

Mi primera versión del evaluador le pasaba al modelo el perfil y la oferta, y le pedía un análisis completo: puntaje de 0 a 100, veredicto, motivos, brechas, nivel de inglés y salario. Funcionaba, pero tenía el problema que mencioné unos puntos atras: la incertidumbre. El número que devolvía no estaba atado a nada concreto. ¿72 de qué?

Así que cambié el enfoque: en lugar de pedirle al modelo que *escriba* una evaluación, le hago **preguntas cerradas y tipadas**.

**Puntuar con una rúbrica**

Para la puntuación, el modelo no inventa un número de 0 a 100. Debe responder una sola pregunta, "¿qué tan bien cumple el perfil los requisitos esenciales de esta oferta?", con una calificación de 0 a 4, y cada nivel tiene un criterio escrito:

| Nivel | Criterio |
|---|---|
| 0 | Cargo ajeno al perfil o requisito indispensable incumplido. |
| 1 | Pocos requisitos coincidentes y varias brechas esenciales. |
| 2 | Encaje con el cargo y algunos requisitos, pero con una brecha importante. |
| 3 | Mayoría de requisitos esenciales cumplidos y solo brechas menores. |
| 4 | Requisitos esenciales prácticamente completos con evidencia sólida en el perfil. |

La respuesta se valida con Pydantic en modo estricto (que sea un número, que esté entre 0 y 4, que la confianza esté entre 0 y 1) y luego el código la normaliza a 0–100 multiplicando por 25. El umbral para notificarme está en `config.yaml` y por defecto es 70, que en la práctica es poco menos que un "3" de la rúbrica: requisitos esenciales cumplidos, solo brechas menores.

Ahora un puntaje tiene significado. Si me llega una oferta con 75, sé exactamente qué piensa el modelo de ella.
Nuevamente se repite el patron, no necesito conversar, no necesito que el modelo justifique su respuesta con una redacción, necesito decisiones y en eso JEV es experto. Así que reutilice la conexión al modelo anterior,


#### 5. Notificaciones
Las notificaciones las pongo de ultimo, no poque sea lo ultimo que haga el modelo, sino porque es un proceso transversal durante toda la evaluación de una oferta.
Inicialmente, toda la evaluación ocurría en segundo plano y yo solo me enteraba si habia ofertas que se ajustaran a mi. Pero rapidamente me di cuenta que caminaba a ciegas, no sabía si el sistema había fallado o si era que el agente no encontro afinidad, asi que decidi que cada paso representara una notificación por Telegram: "Inicié la evaluación", "Evaluación terminada: 12 ofertas evaluadas, 2 notificadas". Y si no me notificó nada, me explica por qué: cuántas ya se habían notificado antes, cuántas se excluyeron por mis preferencias o cuántas no alcanzaron el puntaje mínimo.

Si la oferta pasa el umbral, me llega a Telegram algo así:

```
🎯 Backend Engineer — Empresa X
📍 Remoto (LATAM)
⭐ Afinidad: 75/100
🗣 Idioma requerido: Advanced English required
💰 Salario: USD 4,000 - 5,500
🔗 Ver publicación
```

Debajo del mensaje hay un botón: **📄 Ajustar CV**. El evaluador guarda la relación entre el ID del mensaje de Telegram y la oferta, así que cuando lo presiono sabe exactamente de qué oferta le estoy hablando.

Y aquí sí entra el análisis pesado: requisitos uno por uno con su evidencia, brechas y una hoja de vida ajustada a esa oferta. Pero solo ocurre cuando yo lo pido, para una oferta que ya pasó el filtro. Todo eso da para su propia entrada.


### Lo que cuesta este diseño

Igual que en la primera entrada, nada es gratis.

**Las expresiones regulares tienen límites.** Si una oferta escribe el salario de una forma que mis expresiones no reconocen ("entre cuatro y cinco millones"), el modelo nunca lo ve y el dato no aparece. Aunque seamos honestos, esta información pocas veces aparece.

**Menos riqueza en la evaluación inicial.** La rubrica que sigue el modelo es menos expresiva que un análisis libre. Nunca me termino de enterar *por qué* una oferta sacó 50, solo que tiene "una brecha importante".

