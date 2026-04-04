# Dashboard & Hub UX Patterns
> Patrones validados para dashboards de productividad/investigación.
> Fuentes: ui-patterns.com, lawsofux.com, NNG, análisis de Linear/Notion/GitHub/Vercel.

---

## Principio rector: Un dashboard es un hub de acción, no un museo de métricas

**El error más común:** Mostrar contadores globales sin contexto accionable.
- ❌ "29 papers esta semana" → ¿Y qué hago con eso?
- ✅ "[FeedbackIA] AlGhamdi 2026 — ingresado hace 2h" → puedo ir al proyecto

**Regla de oro (NNG):** Cada elemento del dashboard debe responder a:
1. ¿Qué está pasando? (estado actual)
2. ¿Qué debo hacer ahora? (acción sugerida)
3. ¿Dónde voy para profundizar? (enlace directo)

---

## 1. La jerarquía correcta de un dashboard SaaS

```
[HERO: Búsqueda / Acción principal]     ← Siempre visible, Fitts's Law
[ENTIDADES PROTAGONISTAS (proyectos)]   ← Lo que el usuario gestiona
[ACTIVIDAD RECIENTE con contexto]       ← Activity Stream pattern
[ESTADO GLOBAL si aporta valor]         ← Solo si es accionable
```

**Hick's Law aplicado:**
- Máx 3 CTAs visibles en el hero
- Proyectos: máx 6 cards antes de "Ver todos"
- Actividad reciente: máx 5 items, con link "Ver más"

---

## 2. Project Cards — información útil vs. ruido

**❌ MAL — datos sin contexto:**
```
┌──────────────────┐
│ FeedbackIA       │
│ 4 proyectos      │  ← ¿Qué significa esto aquí?
└──────────────────┘
```

**✅ BIEN — estado accionable:**
```
┌──────────────────────────────────┐
│ FeedbackIA                       │
│ 12 papers  •  Borrador: 4/6 ✓   │  ← Progreso real
│ Último cambio: hace 2 horas      │  ← Recencia (temporal anchoring)
│ [Continuar →]                    │  ← CTA contextual
└──────────────────────────────────┘
```

**Campos que aportan valor:**
- Nº papers ingresados en el proyecto
- Estado del borrador (sin borrador / en progreso X/Y secciones / completo)
- Tiempo desde último cambio (recencia)
- CTA según estado: "Empezar borrador" / "Continuar" / "Exportar"

---

## 3. Activity Stream — patrón ui-patterns.com

**Problema:** El usuario quiere un overview de actividad reciente relevante para él.
**Solución:** Feed agregado con contexto mínimo suficiente.

```tsx
// Estructura de cada item de actividad
interface ActivityItem {
  type: "paper_added" | "draft_saved" | "section_generated" | "export";
  projectName: string;  // SIEMPRE incluir el proyecto
  projectId: string;
  entityTitle: string;  // Título del paper o nombre de la sección
  timestamp: Date;
  action: string;       // "ingresado", "borrador guardado", "exportado"
}

// Render
<div className="flex items-start gap-3 py-2.5 border-b border-border/30">
  <div className="w-1.5 h-1.5 rounded-full bg-accent mt-1.5 flex-shrink-0" />
  <div className="flex-1 min-w-0">
    <p className="text-xs text-text-secondary">
      <Link href={`/projects/${item.projectId}`}
            className="text-text-primary font-medium hover:text-accent">
        {item.projectName}
      </Link>
      {" · "}
      {item.entityTitle}
    </p>
    <p className="text-[11px] text-text-secondary/50 mt-0.5">
      {item.action} · {relativeTime(item.timestamp)}
    </p>
  </div>
</div>
```

**Reglas del Activity Stream:**
- Máx 7 items (Miller's Law)
- Siempre con contexto de proyecto (nunca items huérfanos)
- Tiempo relativo ("hace 2h", no "16:34")
- Clickable: lleva al proyecto o al item específico
- Sin íconos por tipo — el texto es suficiente a esta escala

---

## 4. Search en posición hero

**Jakob's Law:** Google, GitHub, Linear, Notion — todos tienen search prominente.

```tsx
// Search hero — justo debajo del header de página
<div className="relative mb-6">
  <Search size={16} className="absolute left-3.5 top-1/2 -translate-y-1/2 
                                text-text-secondary/50 pointer-events-none" />
  <input
    type="text"
    placeholder="Buscar papers, proyectos..."
    className="w-full pl-10 pr-4 py-3 bg-surface border border-border rounded-xl
               text-sm text-text-primary placeholder:text-text-secondary/50
               focus:outline-none focus:border-accent/50 focus:ring-1 focus:ring-accent/20"
  />
</div>
```

**Posición correcta:** Inmediatamente debajo del h1 de la página.
**NO en:** sidebar, footer, header pegado — siempre en el contenido principal.

---

## 5. Estado vacío — onboarding implícito

Cuando no hay proyectos, el estado vacío ES la primera acción:

```tsx
// Empty state con CTA directo — no solo texto
{projects.length === 0 && (
  <div className="flex flex-col items-center justify-center py-16 text-center">
    <div className="w-12 h-12 rounded-2xl bg-accent/10 flex items-center justify-center mb-4">
      <FolderOpen size={22} className="text-accent" />
    </div>
    <h3 className="text-sm font-medium text-text-primary mb-1">
      Empieza tu primera investigación
    </h3>
    <p className="text-xs text-text-secondary mb-5 max-w-xs">
      Crea un proyecto, añade papers y deja que Strata genere el estado del arte.
    </p>
    <button onClick={onCreate}
      className="flex items-center gap-2 px-4 py-2.5 bg-accent text-bg 
                 rounded-xl text-sm font-medium hover:bg-accent/90 transition-colors">
      <Plus size={15} /> Crear primer proyecto
    </button>
  </div>
)}
```

**Goal-Gradient Effect (lawsofux.com):** El CTA del empty state es más efectivo
cuando describe el destino ("tu primera investigación") no la acción ("nuevo proyecto").

---

## 6. Sidebar — navegación mínima viable

**Hick's Law:** Menos items = decisión más rápida.

**Patrón correcto para SaaS con entidad protagonista:**
```
[Logo / Brand]
───────────────
[Inicio / Hub]       ← La entidad protagonista ES el home
───────────────
[+ Nueva entidad]    ← CTA primario siempre visible
───────────────
[Settings]           ← Al pie, nunca en nav principal
```

**Eliminar de la nav:**
- ❌ "Dashboard" como sección separada si el home ya es el hub
- ❌ "Biblioteca" como nav item si es accesible desde proyectos
- ❌ Stats/métricas globales en sidebar

**Mantener:**
- ✅ Búsqueda global (Search)
- ✅ CTA de creación
- ✅ Nav a secciones con contenido propio (no overlapping)

---

## 7. Relative time — implementación estándar

```typescript
function relativeTime(date: Date): string {
  const now = Date.now();
  const diff = now - date.getTime();
  const minutes = Math.floor(diff / 60000);
  const hours = Math.floor(diff / 3600000);
  const days = Math.floor(diff / 86400000);

  if (minutes < 1) return "ahora";
  if (minutes < 60) return `hace ${minutes}m`;
  if (hours < 24) return `hace ${hours}h`;
  if (days < 7) return `hace ${days}d`;
  return date.toLocaleDateString("es-ES", { day: "numeric", month: "short" });
}
```

---

## 8. Checklist de diseño para dashboards

**Antes de implementar cualquier dashboard:**
- [ ] ¿Cada elemento responde a "¿qué debo hacer ahora?"?
- [ ] ¿Los contadores son accionables o solo decorativos?
- [ ] ¿La entidad protagonista tiene el mayor espacio visual?
- [ ] ¿El search está en posición hero, visible sin scroll?
- [ ] ¿El activity feed siempre incluye contexto de proyecto/entidad?
- [ ] ¿El estado vacío tiene un CTA directo y descriptivo?
- [ ] ¿La navegación tiene ≤5 items (Hick's Law)?
- [ ] ¿Los tiempos son relativos, no absolutos?
- [ ] ¿Funciona en mobile sin scroll horizontal?
- [ ] ¿Las project cards muestran estado real, no contadores huérfanos?

---

## 9. Leyes aplicadas a dashboards (resumen)

| Ley | Aplicación en dashboard |
|-----|------------------------|
| **Hick's Law** | Máx 3 CTAs hero, máx 5 nav items, máx 6 project cards |
| **Miller's Law** | Máx 7 items en activity feed, agrupar por proyecto |
| **Fitts's Law** | Search y CTA principal grandes y centrados |
| **Jakob's Law** | Search en hero, proyectos como cards, activity feed vertical |
| **Goal-Gradient** | Empty states con CTAs que describen el destino |
| **Nielsen Minimalist** | Eliminar métricas sin valor accionable |
| **Nielsen Visibility** | Estado del borrador visible en project card |
| **Law of Proximity** | Agrupar actividad reciente por proyecto |
| **Aesthetic-Usability** | Diseño limpio = percepción de mayor fiabilidad |
