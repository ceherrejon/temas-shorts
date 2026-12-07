---
name: temas-shorts
description: Genera lotes de temas nuevos para Shorts, Reels o TikTok de datos curiosos, cada uno con 3 ganchos del primer segundo (visual, hablado y texto en pantalla), puntuados con evidencia de tendencias y verificados en dos fuentes. Úsala cuando pidan "temas nuevos", "ideas de videos", "qué Shorts hago", "lote de temas" o "/temas-shorts". Lee la configuración del canal en canal-shorts.md.
argument-hint: "[cantidad de temas, 40 por defecto] [categoría opcional]"
---

# Temas nuevos para Shorts → ganchos → fichas de producción

Flujo de 3 pasos:
1. **Ideación de temas** a partir de tendencias reales, filtrados para que quepan en un Short.
2. **Ganchos del primer segundo**: 3 por tema, con fórmulas probadas y 4 pruebas.
3. **Entrega** en un archivo Markdown con una ficha por tema, lista para guion y producción.

Esta skill **no** produce videos, **no** toca YouTube Studio ni ninguna herramienta de producción y **no** publica nada.

## Configuración del canal

Todo lo propio del canal (nicho, categorías y su reparto, duración, estilo visual, región, idioma, exclusiones y dónde están los temas ya hechos) vive en `canal-shorts.md`, en la raíz del proyecto.

- Si no existe, copia `canal.example.md` (está junto a este archivo) a la raíz como `canal-shorts.md`, úsalo con sus valores por defecto y avisa al usuario de que conviene editarlo.
- No preguntes nada más: con la configuración basta.

## Cómo se ejecuta

1. Lee los argumentos:
   - cantidad de temas: 40 por defecto, máximo 60 por corrida;
   - categoría, si viene (una de las de `canal-shorts.md`).

   Si no vienen, usa los valores por defecto.
2. **Tendencias del navegador (lo haces tú, no el agente: él no tiene navegador).** Si hay un navegador disponible (Claude in Chrome o el navegador integrado), úsalo en modo de solo lectura: no inicias sesión, no aceptas nada, no haces clic en anuncios. Lee con `get_page_text`, sin capturas.
   - **Google Trends, búsquedas en YouTube, últimos 30 días**, con la región y la consulta de `canal-shorts.md`: `https://trends.google.com/trends/explore?date=today%201-m&geo=<REGION>&gprop=youtube&q=<CONSULTA>`. Lee "Consultas relacionadas" y "Temas relacionados" en sus vistas "En aumento" y "Principales". Si aparece un aviso de cookies, rechaza las no esenciales. Si la página no carga o pide sesión, salta este paso.
   - **Shorts más vistos del último mes** para la consulta: abre `https://www.youtube.com/results?search_query=<CONSULTA>`, aplica desde "Filtros" "Este mes" y "Shorts", baja 2 o 3 pantallas para saltar anuncios y espera a que carguen antes de leer. Anota los 15-20 primeros con título, canal y vistas. Máximo 2 intentos.
   - No uses servicios que pidan iniciar sesión (por ejemplo, TikTok Creative Center), salvo que el usuario ya tenga la sesión abierta. Nunca inicias sesión por él.

   Guarda lo anterior en `tendencias-AAAA-MM-DD.md` en la raíz: dos tablas cortas, sin comentarios. Si no hay navegador o una página falla, anótalo en el archivo y sigue: el procedimiento también lee Google Trends por RSS.
3. Lanza **un** agente `ideador-shorts` (Agent tool, `subagent_type: "ideador-shorts"`) con este encargo:
   > Ejecuta `<ruta de esta skill>/procedimiento.md` con: cantidad = N, categoría = C (o "todas"), fecha = AAAA-MM-DD de hoy (y lee `tendencias-AAAA-MM-DD.md` si existe). Devuelve solo la ruta del archivo y el resumen que pide el procedimiento.

   Si el agente no está instalado, ejecuta tú mismo `procedimiento.md`.
4. Cuando termine, comprueba que el archivo existe y tiene la cantidad de temas pedida.
5. Entrega al usuario, en el idioma del canal:
   - la ruta del archivo;
   - cuántos temas hay por categoría;
   - los 5 mejor puntuados, con su gancho elegido;
   - los temas con "verificación pendiente".
