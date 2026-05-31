# sdd-demo-registro

Experimento controlado de **Spec-Driven Development (SDD)** desde la mirada de un QA Senior.

Acompaña a las guías de [Calidad sin Humo](https://calidadsinhumo.com):

- [Spec-Driven Development en la práctica](https://calidadsinhumo.com/guias/spec-driven-development-en-la-practica) — cómo hacés tu primer ciclo SDD, sola, con GitHub Spec Kit.
- [El primer ciclo SDD con tu equipo](https://calidadsinhumo.com/guias/primer-ciclo-sdd-multi-rol) — el playbook multi-rol. Este repo es la prueba que sostiene su sección de apertura.

## La pregunta que responde

Cuando un spec generado con SDD sale flojo, **¿es culpa de quién lo escribe o de la plantilla con la que lo escribe?**

Si fuera del autor, la solución sería contratar gente más senior. Si es de la plantilla, la solución es arreglar la plantilla — algo que cualquier equipo puede hacer en una tarde.

## El método

Se especifica **el mismo feature dos veces** — `POST /api/users/register` (registro con email, username, password y edad) — manteniendo TODO idéntico entre las dos corridas excepto una sola variable:

| Constante | Las dos corridas comparten |
| --- | --- |
| Feature | El mismo endpoint y los mismos campos |
| Clarificaciones | Las mismas respuestas a las preguntas de Spec Kit |
| Constitución | La misma (`.specify/memory/constitution.md`, 5 principios no-negociables) |
| Checklist de medición | El mismo, 36 ítems |
| **Template del spec** | **❌ LA ÚNICA VARIABLE** — genérico vs. alineado |

Misma persona, mismo día, misma cabeza. Solo cambia la plantilla.

## El resultado

Midiendo con el mismo checklist de 36 ítems cuánto respetaba cada spec las reglas de la constitución:

| Corrida | Template | Conformidad | Ítems en gap |
| --- | --- | --- | --- |
| `001-user-registration` | Genérico (de fábrica) | **42 %** | 14 |
| `002-user-registration` | Alineado a la constitución | **97 %** | 1 |

Trece ítems que el primer spec dejaba sin cumplir, el segundo los cumplía. No por más inteligencia del autor — por **más estructura**: el template alineado pedía explícitamente tablas de partición de equivalencia, valores límite, tabla de decisión, catálogo de errores y máquina de estados. El genérico no las pedía. Si el template no las pide, el autor las olvida.

> El template ES la constitución, operacionalmente. Una constitución que la plantilla no obliga a cumplir vive en un `.md` y se ignora. Auditoría sin enforcement es decoración.

## Cómo reproducirlo

Cada corrida vive en su propia rama de Git:

```bash
git clone https://github.com/adrianagit87/sdd-demo-registro.git
cd sdd-demo-registro

# El spec del 42% (template genérico)
git checkout 001-user-registration
cat specs/001-user-registration/spec.md
cat specs/001-user-registration/checklists/constitution.md   # 15 ✅ / 7 ⚠️ / 14 ❌

# El spec del 97% (template alineado)
git checkout 002-user-registration
cat specs/002-user-registration/spec.md
cat specs/002-user-registration/checklists/constitution.md   # 35 ✅ / 0 ⚠️ / 1 ❌
```

Para ver **qué le agregué al template** para subir del 42% al 97%, compará la plantilla entre las dos ramas:

```bash
git diff 001-user-registration 002-user-registration -- .specify/templates/spec-template.md
```

## Estructura

```
.specify/memory/constitution.md      # 5 principios no-negociables (ISTQB-first, etc.)
.specify/templates/spec-template.md  # la plantilla — cambia entre ramas (128 → 259 líneas)
specs/00X-user-registration/
  ├── spec.md                        # el spec generado
  └── checklists/
      ├── requirements.md            # checklist funcional
      └── constitution.md            # los 36 ítems medidos contra la constitución
```

## Los 5 principios de la constitución

1. **ISTQB-First** — toda spec trae sus técnicas de diseño de prueba explícitas.
2. **Zero Happy-Path-Only** — no se acepta cubrir solo el camino feliz.
3. **States Must Be Explicit** — la máquina de estados y sus transiciones, escritas.
4. **Error Leakage Forbidden** — los errores no filtran información sensible.
5. **Gatekeeping Before Code** — ningún spec pasa al código sin checklist aprobado.

---

Demo pedagógica. El código de producción no es el punto — el punto es **el spec y su calidad**. Hecho por [Adriana Troche](https://calidadsinhumo.com) para la serie SDD de Calidad sin Humo.
