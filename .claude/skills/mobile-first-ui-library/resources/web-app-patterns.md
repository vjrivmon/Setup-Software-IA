# Web App UX Patterns — Estándares de la industria
> Patrones validados de Notion, Linear, GitHub, Vercel Dashboard, Raycast.
> Para web apps de gestión/productividad con Tailwind + Next.js.

---

## 1. Headers de página — regla de oro

**❌ MAL (lo que NO hacer):**
```
← Proyectos    [Botón largo texto]  [Otro botón largo]
```

**✅ BIEN — Desktop: botones visibles | Mobile: menú ⋮**
```tsx
{/* Desktop */}
<div className="hidden sm:flex gap-2">
  <Button variant="ghost">Acción 1</Button>
  <Button variant="ghost">Acción 2</Button>
</div>

{/* Mobile */}
<div className="sm:hidden relative">
  <button onClick={() => setMenuOpen(v => !v)}>
    <MoreVertical size={16} />
  </button>
  {menuOpen && (
    <div className="absolute right-0 top-9 z-50 bg-surface border border-border 
                    rounded-xl shadow-xl min-w-[180px] py-1">
      <button className="flex items-center gap-2.5 w-full px-4 py-2.5 text-sm ...">
        <Icon size={14} /> Acción 1
      </button>
    </div>
  )}
</div>
```

**Regla:** Si en mobile hay más de 1 acción secundaria → colapsar en ⋮.
El back/breadcrumb siempre visible. Las acciones siempre a la derecha.

---

## 2. Dropdowns y selectors — señales visuales obligatorias

Un selector sin señal visual clara no existe para el usuario.

**❌ MAL:**
```tsx
<button className="text-xs text-text-secondary">
  Plantilla: LNCS ▾   {/* pequeño, gris, invisible */}
</button>
```

**✅ BIEN:**
```tsx
<button className="flex items-center gap-2 w-full px-4 py-2.5 
                   border-2 border-accent/40 rounded-xl hover:border-accent/70">
  <span className="flex-1 text-left font-medium">{selected.label}</span>
  <span className="text-xs text-text-secondary/60">{selected.hint}</span>
  <ChevronDown size={15} className={`text-accent transition-transform 
    ${open ? "rotate-180" : ""}`} />
</button>
```

**Checklist dropdown:**
- [ ] Borde visible (no solo texto)
- [ ] ChevronDown que rota 180° al abrir
- [ ] Ancho completo en mobile (no `w-auto`)
- [ ] `z-50` en el panel desplegable
- [ ] Cierra al hacer click fuera (`onBlur` con timeout o click overlay)
- [ ] Item activo con color accent, no solo bold

---

## 3. Secciones colapsables — patrón Linear/Notion

**Estado expandido:** Título + indicador de estado + acciones + chevron ∧
**Estado colapsado:** Título + indicador mínimo + chevron ∨ (SIN acciones)

```tsx
// Header
<div className="flex items-center justify-between px-4 py-2.5 cursor-pointer"
     onClick={() => setCollapsed(v => !v)}>
  <div className="flex items-center gap-2">
    {isDone 
      ? <Check size={13} className="text-accent" />
      : <span className="w-1.5 h-1.5 rounded-full bg-border" />
    }
    <span className="text-xs font-medium">{title}</span>
    {/* SIN texto "completada" — el check lo dice todo */}
  </div>
  
  <div className="flex items-center gap-1">
    {/* Acciones SOLO cuando está expandido */}
    {!collapsed && <ActionButtons />}
    <ChevronDown size={13} className={collapsed ? "" : "rotate-180"} />
  </div>
</div>
```

**Regla:** Cuando está colapsado → 0 acciones visibles. La información mínima es suficiente.

---

## 4. Botones destructivos — doble confirmación

**❌ MAL:** `window.confirm("¿Seguro?")` — bloquea el hilo, look nativo feo

**✅ BIEN — 3 estados en el mismo botón:**
```tsx
const [step, setStep] = useState(0);

<button
  onClick={() => step < 2 ? setStep(s => s + 1) : (onDelete(), setStep(0))}
  onBlur={() => setTimeout(() => setStep(0), 300)}
  className={cn(
    "flex items-center gap-1.5 px-3 py-2 rounded-lg text-xs transition-colors",
    step === 0 && "text-text-secondary/40 hover:text-red-400 border border-transparent",
    step === 1 && "text-red-400 border border-red-400/40 bg-red-400/5",
    step === 2 && "text-red-500 border border-red-500/60 bg-red-500/10 font-medium",
  )}
>
  <Trash2 size={12} />
  {step === 0 ? "Borrar" : step === 1 ? "¿Seguro?" : "Confirmar"}
</button>
```

**Por qué 3 pasos:** 1 = no viste, 2 = lo viste pero dudas, 3 = quieres hacerlo.
`onBlur + timeout` resetea si el usuario se arrepiente y hace click fuera.

---

## 5. Streaming / generación en tiempo real

Cuando hay un LLM generando contenido, el usuario NUNCA debe ver pantalla vacía.

```tsx
{generating && (
  <div>
    {/* Status message */}
    {status && (
      <div className="flex items-center gap-3 px-4 py-3 border border-accent/20 rounded-xl mb-3">
        <Loader2 size={14} className="animate-spin text-accent" />
        <p className="text-xs text-text-secondary">{status}</p>
      </div>
    )}
    {/* Tokens en tiempo real — monospace, máx altura con scroll */}
    {tokens && (
      <div className="font-mono text-xs text-text-secondary/70 whitespace-pre-wrap 
                      max-h-48 overflow-y-auto bg-surface border border-border rounded-xl p-4">
        {tokens}
        <span className="inline-block w-1.5 h-3 bg-accent ml-0.5 animate-pulse" />
      </div>
    )}
  </div>
)}
```

**Regla:** Status message para la fase de carga inicial. Tokens en vivo para la generación.
El cursor parpadeante (animate-pulse) confirma que está activo.

---

## 6. Acciones por sección — patrón FeedbackIA/Strata

Para contenido generado sección a sección:

```
[Sección vacía]    → botón "Generar" accent + directo (sin modal)
[Sección completa] → botón "Regenerar" ghost + abre instrucciones inline
[Instrucciones]    → input + botón OK en la misma fila
```

```tsx
{isEmpty ? (
  // Genera directamente — sin preguntar instrucciones
  <button onClick={() => generate(section)} className="... text-accent border-accent/40">
    <RefreshCw size={10} /> Generar
  </button>
) : showInstructions ? (
  // Input inline — NO modal, NO nueva pantalla
  <div className="flex gap-2">
    <input placeholder="Instrucciones opcionales..." onKeyDown={e => e.key==="Enter" && regenerate()} />
    <button onClick={regenerate}><Check size={12} /> OK</button>
    <button onClick={() => setShowInstructions(false)}><X size={13} /></button>
  </div>
) : (
  // Abre instrucciones — no regenera directamente
  <button onClick={() => setShowInstructions(true)}>
    <RefreshCw size={10} /> Regenerar
  </button>
)}
```

---

## 7. Guardar — feedback visual inmediato

```tsx
const [state, setState] = useState<"idle"|"saving"|"saved">("idle");

const save = async () => {
  setState("saving");
  await api.save(data);
  setState("saved");
  setTimeout(() => setState("idle"), 2000);
};

<button onClick={save} disabled={state === "saving"}>
  {state === "saving" && <Loader2 size={12} className="animate-spin" />}
  {state === "saved"  && <Check size={12} className="text-accent" />}
  {state === "idle"   && <Save size={12} />}
  {state === "saving" ? "Guardando..." : state === "saved" ? "Guardado" : "Guardar"}
</button>
```

---

## 8. Reglas absolutas (no negociables)

| Regla | Implementación |
|-------|----------------|
| Sin emojis en UI de gestión | Solo iconos Lucide |
| Touch targets mínimo 44px | `py-2.5` o `min-h-[44px]` |
| Mobile First siempre | Estilar sin prefijo primero, `sm:` para desktop |
| Feedback en todo estado | Loading → Streaming → Done/Error |
| Acciones destructivas = doble confirmación | Ver patrón §4 |
| Dropdowns con señal visual clara | Borde + ChevronDown animado |
| Menús contextuales en mobile | ⋮ para >1 acción secundaria |
| Secciones colapsadas = info mínima | Sin acciones cuando colapsado |
| Autosave tras cada acción importante | No esperar al botón Guardar manual |

---

## 9. Checklist pre-deploy mobile

- [ ] ¿Funciona con un pulgar en iPhone SE (375px)?
- [ ] ¿Los touch targets son ≥44px?
- [ ] ¿Las acciones secundarias están en ⋮ en mobile?
- [ ] ¿Los dropdowns tienen borde visible + ChevronDown?
- [ ] ¿El streaming muestra tokens en vivo?
- [ ] ¿Las acciones destructivas tienen doble confirmación?
- [ ] ¿El estado de guardado tiene feedback visual?
- [ ] ¿Las secciones colapsadas no muestran acciones?
- [ ] ¿Hay scroll en todas las listas largas?
- [ ] ¿Los modales/sheets se pueden cerrar con tap fuera?
