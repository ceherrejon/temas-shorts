# temas-shorts

Skill para [Claude Code](https://claude.com/claude-code) que genera **lotes de temas para Shorts, Reels o TikTok de datos curiosos**, listos para escribir el guion:

- parte de **tendencias reales** (Google Trends por RSS y, si hay navegador, búsquedas en YouTube y los Shorts más vistos del mes);
- filtra cada idea: que quepa en una frase, se cuente en 30-45 s, se pueda mostrar en el fotograma 0, esté **verificada en 2 fuentes** y no repita algo que ya hiciste;
- la puntúa por sorpresa, demanda (con evidencia), fuerza visual y repetición;
- escribe **3 ganchos del primer segundo** por tema (visual, hablado y texto en pantalla) con 5 fórmulas probadas, y elige el que pasa más pruebas de retención;
- entrega un `temas-nuevos-AAAA-MM-DD.md` con tabla resumen, una ficha por tema y los descartados con su motivo.

No produce videos ni publica nada.

## Instalación

Clona el repo y copia la skill (y, si quieres, el agente) a tu carpeta de Claude Code:

```powershell
git clone https://github.com/ceherrejon/temas-shorts.git
Copy-Item -Recurse temas-shorts\skills\temas-shorts "$HOME\.claude\skills\"
Copy-Item temas-shorts\agents\ideador-shorts.md "$HOME\.claude\agents\"
```

```bash
git clone https://github.com/ceherrejon/temas-shorts.git
cp -r temas-shorts/skills/temas-shorts ~/.claude/skills/
cp temas-shorts/agents/ideador-shorts.md ~/.claude/agents/
```

También puedes ponerlas en `.claude/skills/` y `.claude/agents/` de un solo proyecto.

El agente `ideador-shorts` es opcional: hace el trabajo pesado en un subagente más barato (Sonnet) para no llenar el contexto de la sesión. Sin él, la sesión principal sigue el mismo procedimiento.

## Configuración

Copia `skills/temas-shorts/canal.example.md` a la raíz de tu proyecto como **`canal-shorts.md`** y edítalo: nombre e idioma del canal, categorías y su reparto, duración, estilo visual, región de tendencias, lo que tu canal no hace, dónde están los temas que ya hiciste y, si lo tienes, tu mejor gancho medido. Si no existe, la skill lo crea con los valores de ejemplo.

## Uso

En Claude Code, dentro de tu proyecto:

```
/temas-shorts            # 40 temas, todas las categorías
/temas-shorts 20 historia
```

O en lenguaje natural: "dame temas nuevos para Shorts".

## Complementos opcionales

Si están instaladas, la skill aprovecha:

- `claude-youtube` (su método de ideación);
- `viral-hooks` (arquetipos y antipatrones de ganchos);
- un navegador (Claude in Chrome o el navegador integrado de la app de escritorio) para las tendencias de YouTube.

Sin ellas funciona igual, con el procedimiento incluido y los feeds RSS de Google Trends.

## Licencia

[MIT](LICENSE)
