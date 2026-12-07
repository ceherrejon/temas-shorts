# Procedimiento: temas nuevos → ganchos → fichas de producción

Las rutas son relativas a la raíz del proyecto. Todo se escribe en el idioma del canal.

## Paso 0. Contexto (lee con Grep y Read por partes, no completo)

1. `canal-shorts.md`: nicho, categorías y reparto, duración, estilo visual, región, exclusiones, rutas de temas ya hechos y gancho de referencia. Si no existe, usa `canal.example.md` (junto a este archivo).
2. Si el proyecto tiene una guía o "biblia" del canal y `canal-shorts.md` la menciona, lee solo las secciones de formato, estilo visual, verificación y exclusiones.
3. **Temas que ya existen y no se repiten:** revisa las rutas de "Temas ya hechos" de `canal-shorts.md` y todo archivo `temas-nuevos-*.md` anterior. Haz una lista corta de sujetos ya usados (por ejemplo, "pulpo, búho, Cleopatra…").

## Paso 0.5. Tendencias (qué está pegando ahora)

Junta las señales de tendencia **antes** de idear. Todo es de solo lectura.

1. **Archivo de tendencias del navegador.** Si existe `tendencias-AAAA-MM-DD.md` con la fecha de hoy, léelo. Si no, sigue sin él y dilo en el resumen.
2. **Google Trends (búsquedas en alza).** Con WebFetch, en un mismo turno, lee el feed RSS público de la región principal y de cada región adicional de `canal-shorts.md`: `https://trends.google.com/trending/rss?geo=<REGION>`. Anota términos y tráfico aproximado. Si un feed falla, no reintentes.
3. **Convierte una tendencia en tema, nunca en noticia.** El dato tiene que seguir siendo cierto en seis meses. La tendencia sirve como **puente** hacia un dato atemporal y verificable de una de las categorías. Ejemplo: si es tendencia una película sobre Napoleón, el tema es un dato histórico verificado de Napoleón, no la película. Descarta lo que esté en "Lo que el canal NO hace".
4. Arma una lista de **puentes**: tendencia → sujeto → posible dato.

## Paso 1. Ideación

Si está instalada la skill `claude-youtube`, lee su `sub-skills/ideate.md` y usa su método adaptado a Shorts. Si no, sigue este paso tal cual.

Usa los puentes del paso 0.5 más entre 6 y 10 búsquedas con WebSearch, todas en un mismo turno. Al menos **el 30 % de los candidatos** sale de un puente de tendencia. Ejemplos de búsquedas:
- la consulta del canal con cada categoría y el año en curso;
- lo que es tendencia en la región del canal;
- efemérides de las próximas 4-6 semanas;
- noticias recientes de ciencia y de animales (como puente, no como tema).

Genera **1.5 veces la cantidad pedida** en candidatos y quédate con los mejores según estos filtros. Si un candidato falla un filtro, se descarta:

| Filtro | Regla |
|---|---|
| Nicho | Una de las categorías de `canal-shorts.md`, con su reparto. Si se pidió una categoría, solo esa. |
| El dato cabe en una frase | Se dice en **10 palabras o menos** y la palabra sorprendente va entre las 5 primeras. |
| Duración | Se cuenta completo en la duración objetivo, sin partirlo en dos. |
| Se puede mostrar | Se entiende en el fotograma 0 con el estilo visual del canal. Si depende de un clip o una foto que no puedes usar, se descarta. |
| Verificable | Lo respaldan al menos 2 fuentes fiables. Si solo hay una, el tema queda marcado **"verificación pendiente"**. Los mitos se corrigen con el dato real. |
| No repetido | El sujeto no está en la lista del paso 0. |
| No es lo que el canal no hace | Respeta las exclusiones de `canal-shorts.md`. |

Califica cada tema del 1 al 5 en cuatro criterios y suma (4 a 20):
- **Sorpresa:** ¿rompe una creencia?
- **Demanda**, con evidencia del paso 0.5:
  - 5 = el sujeto está en Google Trends esta semana, o hay un Short del mismo sujeto con más de 1 M de vistas en el último mes;
  - 4 = hay un Short del sujeto con más de 100 mil vistas en el último mes, o una tendencia relacionada;
  - 3 = tema clásico que se busca todo el año, sin tendencia actual;
  - 1-2 = sin evidencia de interés.

  Anota en la ficha **de dónde salió la nota** (término de Trends, hashtag o Short con sus vistas).
- **Visual:** ¿qué tan fuerte es la imagen del fotograma 0?
- **Repetición:** ¿el final puede enlazar con el inicio para que el video se repita sin que se note?

## Paso 2. Ganchos

Si está instalada la skill `viral-hooks`, lee su `SKILL.md` y sus referencias `three-layer-hook.md`, `hook-archetypes.md` y `hook-anti-patterns.md`. Si no, usa solo lo que sigue.

Para **cada** tema escribe **3 ganchos**, cada uno con una fórmula distinta:

| Fórmula | Ejemplo | Por qué retiene |
|---|---|---|
| **Imposible literal** | "Este búho no puede mover los ojos." | El espectador no lo cree y se queda a comprobarlo. |
| **Contradicción de escala** | "Cleopatra vivió más cerca de nosotros que de las pirámides." | Rompe una idea que el espectador tenía. |
| **Número absurdo** | "Este animal tiene tres corazones… y los necesita." | El número se ve en pantalla. |
| **Mito atacado** | "El búho NO gira la cabeza 360°." | Pone al espectador a defender lo que creía. |
| **Consecuencia primero** | "Por un error de doblaje, medio continente nunca entendió este chiste." | Da el resultado y deja pendiente el porqué. |

**Prohibido al abrir:** "¿Sabías que…?" hablado, "Hoy te voy a contar", "Un dato curioso", contexto antes del dato, el nombre del canal, o una pregunta que se contesta con "no me importa".

Cada gancho tiene tres capas:
- **Visual (fotograma 0):** qué se ve, en el estilo del canal.
- **Hablado:** 10 palabras o menos.
- **Texto en pantalla:** 5 palabras o menos.

Pasa cada gancho por estas pruebas y marca como **elegido** el que las pase con más fuerza:
1. **Segundo 1:** el fotograma de 1.0 s, sin sonido, ¿ya dice cuál es el dato raro? Si solo muestra un título o un fondo, reprueba.
2. **10 palabras:** el gancho hablado tiene 10 palabras o menos y la palabra sorprendente está en las primeras 5.
3. **"¿Y?":** si alguien puede responder "¿y?", falta tensión. Reescríbelo con contradicción o consecuencia.
4. **Referencia:** si `canal-shorts.md` tiene un gancho de referencia, el nuevo tiene que ser más directo que ese. Si no hay, omite esta prueba.

## Paso 3. Entrega

Escribe `temas-nuevos-AAAA-MM-DD.md` en la raíz. Si ya existe, agrega `-2`, `-3`, etc. Contenido:

0. **Tendencias usadas:** tabla corta de tendencia → fuente (Trends RSS, Trends en YouTube o Shorts) → tema que generó, más las fuentes que fallaron o no estaban disponibles.
1. **Tabla resumen**, ordenada por puntuación: #, sujeto, categoría, dato en una frase, puntuación (4-20), evidencia de demanda, título de 40 caracteres o menos con el sujeto al inicio, y verificación (✅ o "pendiente").
2. **Una ficha por tema**, lista para pegar en la herramienta de producción:
   - el dato completo en 2-3 frases;
   - las fuentes (URL);
   - los 3 ganchos de tres capas, con el elegido marcado y las pruebas que pasó;
   - una idea de cierre que enlace con el inicio;
   - el título y el hashtag del tema.
3. **Descartados:** una línea por candidato, con el filtro que falló.

No inventes datos ni fuentes. Si no puedes verificar algo, márcalo como pendiente.

## Lo que se devuelve a quien lanzó el procedimiento (máximo 15 líneas)

- la ruta del archivo;
- el conteo por categoría y cuántos temas salieron de tendencias;
- las fuentes de tendencias que fallaron;
- los 5 temas mejor puntuados, con su gancho hablado elegido;
- los temas con "verificación pendiente".
