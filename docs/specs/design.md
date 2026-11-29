# Design Specification — Archkit v2.0 (TUI)

## 1. Design Artifacts in `docs/mockups/` & `docs/specs/`

- **Interactive Mockup Shell (`docs/mockups/`)**: [`../mockups/index.html`](../mockups/index.html) *(100% offline, `file://`-safe, viewports `Terminal` y `Fluid` activos; temas `Light` y `Dark OLED #000000` independientes para `App` y `Visor`)*
- **Design Tokens**: [`../mockups/tokens.css`](../mockups/tokens.css) *(paleta semántica extraída de `internal/ui/theme.go`)*
- **Mockup Shell Styles & Controller**: [`../mockups/mockup-shell.css`](../mockups/mockup-shell.css) · [`../mockups/mockup-shell.js`](../mockups/mockup-shell.js)
- **Architecture Reference**: [`architecture.md`](architecture.md)

### Screen & Platform Inventory

| Screen | File | Viewports | Contextual Sub-States (`data-state-view`) |
| :--- | :--- | :--- | :--- |
| `01 · Menú Principal` | [`../mockups/screens/01-main-menu.html`](../mockups/screens/01-main-menu.html) | Terminal, Fluid | `default` (`1. Menú Principal`), `focus-norm` (`2. Selección (Normalizar)`), `exit` (`3. Salida (Hasta pronto)`) |
| `02 · Cambiar Extensiones` | [`../mockups/screens/02-ext-changer.html`](../mockups/screens/02-ext-changer.html) | Terminal, Fluid | `default` (`1. Formulario inicial`), `filled` (`2. Parámetros listos`), `validation-error` (`3. Validación inline`), `same-ext-error` (`4. Error (Misma extensión)`) |
| `03 · Numerar en Serie` | [`../mockups/screens/03-numbering.html`](../mockups/screens/03-numbering.html) | Terminal, Fluid | `default` (`1. Copia a subcarpeta (Default)`), `inplace-keep` (`2. In-place + Prefijo`), `validation-error` (`3. Error (Número inválido)`) |
| `04 · Buscar y Reemplazar` | [`../mockups/screens/04-renamer.html`](../mockups/screens/04-renamer.html) | Terminal, Fluid | `default` (`1. Formulario inicial`), `filled` (`2. Reemplazo + Prefijo/Sufijo`), `validation-error` (`3. Error (Carpeta vacía)`) |
| `05 · Normalizar Nombres` | [`../mockups/screens/05-normalizer.html`](../mockups/screens/05-normalizer.html) | Terminal, Fluid | `default` (`1. Estilo kebab-case`), `select-snake` (`2. Selección snake_case + Recursivo`), `validation-error` (`3. Error (Carpeta inexistente)`) |
| `06 · Vista Previa y Ejecución` | [`../mockups/screens/06-preview-exec.html`](../mockups/screens/06-preview-exec.html) | Terminal, Fluid | `diff-ready` (`1. Diff limpio (Confirmar)`), `diff-truncated` (`2. Lista larga (>20 archivos)`), `collision` (`3. Colisión (Bloqueado)`), `empty` (`4. Sin cambios`), `exec-success` (`5. Ejecución exitosa`), `exec-partial` (`6. Parcial (Con errores)`), `exec-error` (`7. Error de ejecución`) |

---

## 2. Experience & Interface Breakdown

### 2.1 TUI Design System & Color Tokens (`internal/ui/theme.go`)

Archkit utiliza **Charmbracelet `huh` + `lipgloss`** con `lipgloss.AdaptiveColor` para adaptarse automáticamente a terminales claras y oscuras. Los valores exactos de `internal/ui/theme.go` se reflejan en [`../mockups/tokens.css`](../mockups/tokens.css):

| Token Go (`theme.go`) | Variable CSS (`tokens.css`) | Light Hex | Dark OLED Hex | Uso Real en la TUI |
| :--- | :--- | :--- | :--- | :--- |
| Fondo de terminal | `--tui-bg` / `--bg-canvas` | `#FFFFFF` / `#F8FAFC` | `#000000` | Fondo de consola (Dark OLED Black) |
| `colorPrimary` | `--accent-primary` / `--tui-primary` | `#4F46E5` | `#818CF8` | Marca `Archkit v2.0`, títulos enfocados, botones Confirm activos, teclas en `FooterNote` |
| `colorAccent` | `--accent-cyan` / `--tui-accent` | `#0284C7` | `#38BDF8` | Prompt de texto (`>`), flecha de diff (`old ➜ new`) |
| `colorSuccess` | `--status-success` / `--tui-success` | `#16A34A` | `#4ADE80` | Opción seleccionada en `Select`, nombre nuevo en Diff, mensaje de éxito |
| `colorWarning` | `--status-warning` / `--tui-warning` | `#EA580C` | `#FB923C` | Lista detallada de colisiones, ejecución parcial con errores |
| `colorError` | `--status-error` / `--tui-error` | `#DC2626` | `#F87171` | Encabezado de colisiones, errores fatales (`showError`), errores de validación inline |
| `colorText` | `--text-primary` / `--tui-text` | `#1E293B` | `#F1F5F9` | Sección activa en header, texto ingresado, opciones no seleccionadas |
| `colorDim` | `--tui-dim` | `#94A3B8` | `#64748B` | Subtítulos, placeholders, separadores, nombre original en Diff, etiquetas desenfocadas (`--text-muted` en Light usa `#64748B` para legibilidad del visor) |
| `FocusedButton.Foreground` | `--text-on-accent` / `--tui-btn-fg` | `#FFFFFF` | `#FFFFFF` | Texto en contraste sobre el botón Confirm activo (`colorPrimary`) |

### 2.2 Persistent Chrome & Layout Primitives

Cada pantalla sigue exactamente el mismo ciclo visual definido en `internal/ui/theme.go`:

1. **Limpieza total (`ClearScreen`)**: Emite `\033[H\033[2J\033[3J` al entrar al menú principal, a cada formulario y a `ShowPreview` para evitar acumulación de cabeceras en el scrollback.
2. **Encabezado unificado (`RenderHeader(section)`)**:
   - En el menú raíz: `Archkit v2.0` + separador horizontal de 54 caracteres (`─`).
   - En subpantallas: `Archkit v2.0 › <Sección>` + separador horizontal de 54 caracteres.
3. **Cuerpo compacto (`CustomTheme`)**:
   - `FieldSeparator = "\n"` (1 salto de línea en vez del doble salto por defecto de `huh`).
   - Sangría izquierda de 2 espacios (`PaddingLeft(2)`) tanto en estado `Focused` como `Blurred`.
   - Campos `Input` y `Confirm` configurados con `.Inline(true)`; botones de confirmación alineados a la izquierda (`WithButtonAlignment(lipgloss.Left)`).
   - Ayuda nativa de `huh` oculta (`WithShowHelp(false)`) en favor del pie unificado.
4. **Pie de atajos unificado (`FooterNote`)**:
   - Separador horizontal de 54 caracteres + barra fija: `↑/↓ Navigate  •  ←/→ Toggle  •  Enter Submit  •  Esc Back`.
5. **Atajos globales (`CustomKeyMap`)**:
   - `Esc` y `Ctrl+C` mapeados a `km.Quit`, cancelando el formulario activo y regresando al menú principal (o cerrando el programa desde el menú principal con `"Hasta pronto."`).

### 2.3 Navigation & Dry-Run State Machine (`internal/ui/app.go`)

```text
[01 · Menú Principal]
  ├─ Salir / Esc / Ctrl+C ──► "Hasta pronto." (exit 0)
  └─ Operación (ext | num | rename | norm)
        │
        ▼  (bucle persistente que recuerda opts previos)
  [02..05 · Formulario de Operación]
        ├─ Esc / Ctrl+C ──► Regresa a [01 · Menú Principal]
        └─ Enter (válido) ──► core.Plan*(opts)
               ├─ Error de planificación ──► showError + pause() ──► vuelve al formulario con opts
               └─ *core.FilePlan ──► [06 · Vista Previa (ShowPreview)]
                      ├─ 0 archivos / 0 modificados ──► "Regresar al menú principal"
                      ├─ Colisiones detectadas (DetectCollisions > 0)
                      │    ├─ "Volver a editar parámetros" ──► vuelve al formulario con opts
                      │    └─ "Cancelar operación" ──► [01 · Menú Principal]
                      └─ Diff limpio (muestra hasta 20 filas; "... y N archivos más.")
                           ├─ "Sí, aplicar cambios" ──► core.Execute(plan, mode)
                           │    ├─ err != nil ──► showError + pause() ──► Menú Principal
                           │    ├─ Errors == 0 ──► showSuccess (verde) + pause() ──► Menú Principal
                           │    └─ Errors > 0  ──► showSuccess (naranja parcial) + pause() ──► Menú Principal
                           ├─ "Volver a editar parámetros" ──► vuelve al formulario preservando opts
                           └─ "Cancelar" ──► [01 · Menú Principal]
```

### 2.4 Operation Forms & Validation Rules (`internal/ui/forms.go`)

| Pantalla | Campos Reales en `forms.go` | Defaults | Validaciones Exactas | Modo de Ejecución (`core.Execute`) |
| :--- | :--- | :--- | :--- | :--- |
| **02 · Cambiar Extensiones** | `Carpeta:`, `Extensión actual:`, `Nueva extensión:`, `¿Incluir subcarpetas?` | `.`, `""`, `""`, `No` | `validateDir` (`la carpeta no puede estar vacía` / `la carpeta %q no existe`); `debes indicar la extensión actual`; `debes indicar la nueva extensión`; error de plan si ambas extensiones son iguales (`la extensión actual y la nueva son idénticas (%s)`) | `ModeRename` |
| **03 · Numerar en Serie** | `Carpeta:`, `Filtrar por extensión (opcional):`, `Número inicial:`, `Prefijo (opcional):`, `Sufijo (opcional):`, `¿Conservar nombre original tras número?`, `¿Renombrar in-place (misma carpeta)?`, `Subcarpeta de destino:` | `.`, `""`, `1`, `""`, `""`, `No`, `No`, `temp` | `validateDir`; `big.Int` base 10 (`debe ser un número entero válido`); padding mínimo de 3 dígitos o ancho de `start`/`lastNum`; ordenamiento natural (`NaturalLess`) | `ModeCopy` si `InPlace == false` (hacia `TargetSubdir`); `ModeRename` si `InPlace == true` |
| **04 · Buscar y Reemplazar** | `Carpeta:`, `Filtrar por extensión (opcional):`, `Texto a buscar:`, `Reemplazar por:`, `Prefijo (opcional):`, `Sufijo (opcional):`, `¿Ignorar mayúsculas y minúsculas?`, `¿Incluir subcarpetas?` | `.`, `""`, `""`, `""`, `""`, `""`, `No`, `No` | `validateDir`; si `Reemplazar por:` queda vacío, elimina el texto buscado | `ModeRename` |
| **05 · Normalizar Nombres** | `Carpeta:`, `Filtrar por extensión (opcional):`, `Estilo de normalización:` (6 opciones), `¿Incluir subcarpetas?` | `.`, `""`, `kebab-case`, `No` | `validateDir`; estilos: `kebab-case`, `snake_case`, `camelCase`, `PascalCase`, `lowercase`, `UPPERCASE` | `ModeRename` |

### 2.5 Preview, Collisions & Execution Semantics (`internal/ui/preview.go`, `internal/core/plan.go`, `internal/core/executor.go`)

- **Truncamiento del Diff**: `ShowPreview` imprime como máximo **20 archivos modificados** (`limit := 20`). Cuando `modified > 20`, agrega la línea `... y <N> archivos más.` en `styleSubtitle`.
- **Bloqueo preventivo por colisiones (`DetectCollisions`)**:
  1. *Colisión interna*: dos archivos del plan convergen al mismo destino (comparación insensible a mayúsculas/minúsculas). Mensaje: `Conflicto interno: %q y %q tienen el mismo destino %q`.
  2. *Colisión externa*: el archivo destino ya existe en disco y no es el mismo archivo origen (`!os.SameFile`). Mensaje: `El archivo destino ya existe en disco: %q`.
  - Cuando existe al menos 1 colisión, **se omite la opción `Sí, aplicar cambios`** y el usuario solo puede elegir `Volver a editar parámetros` o `Cancelar operación`. Además, `core.Execute` vuelve a validar `DetectCollisions()` antes de tocar el disco.
- **Resultado de ejecución**:
  - Éxito total (`errorCount == 0`): `¡Listo! <N> archivos procesados con éxito.` + pausa (`Presiona Enter para continuar` / `Continuar`).
  - Éxito parcial (`errorCount > 0`): `Operación finalizada: <P> procesados, <E> errores.` + pausa.
  - Error fatal de plan o ejecución: `Error: <err.Error()>` + pausa.

### 2.6 Notable Implementation Findings (Code vs Docs)

Al auditar `internal/ui/` y `internal/core/` en modo solo lectura se detectó un detalle relevante documentado aquí con fidelidad al código actual:
- `internal/core/ext_changer.go` implementa `ScanExtensions(dir, recursive)` y `README.md` menciona *"Escaneo automático de extensiones"*; sin embargo, `FormExtChange` en `internal/ui/forms.go` actualmente renderiza dos campos de texto libre (`Extensión actual:` y `Nueva extensión:`) y no invoca `ScanExtensions`. Tanto los mockups (`02-ext-changer.html`) como esta especificación reflejan fielmente el comportamiento real actual del código.

### 2.7 CLI / Console Entrypoint

```text
$ go build -o archkit.exe .
$ ./archkit.exe

  Archkit v2.0
  ──────────────────────────────────────────────────────

  ¿Qué deseas hacer hoy?
  > Cambiar extensiones (.jpeg ➜ .jpg)
    Numerar archivos en serie (001, 002...)
    Buscar y reemplazar / Prefijos / Sufijos
    Normalizar formato (kebab, snake, camel)
    Salir

  ──────────────────────────────────────────────────────
  ↑/↓ Navigate  •  ←/→ Toggle  •  Enter Submit  •  Esc Back
```

---

## 3. User Review & Decisions (`Gate 1`)

- **Date**: 2026-11-28
- **Approved by User**: Pending
- **Agreed Adjustments**:
  - Mockups generados en modo Docs Mode (solo `docs/`) reflejando fielmente el código real de `internal/ui/` e `internal/core/`.
