# Slidev Minimal Reproduction: KaTeX Error Fallback Crashes Vue Compiler & Swallows Warnings

Minimal reproduction for a bug in Slidev's KaTeX markdown-it plugin (`packages/slidev/node/syntax/katex.ts`, `katexInline` and `katexBlock`).

## What the Issue Is

When KaTeX fails to parse a math expression (for example, a typo in a macro name like `\fracc`, an incomplete formula while live-editing, or an extension command like `\ce{...}` before `mhchem` is loaded), `katexInline` and `katexBlock` catch the error and return the raw, unescaped `latex` string directly into the generated Vue SFC template:

```ts
const katexInline = function (latex: string) {
  options.displayMode = false
  try {
    return escapeVueInCode(katex.renderToString(latex, options))
  }
  catch (error) {
    if (options.throwOnError)
      console.warn(error)
    return latex
  }
}
```

This causes three problems in the same block (both `katexInline` and `katexBlock`):

1. **Unescaped fallback breaks the Vue template compiler:** The `try` branch escapes Vue delimiters via `escapeVueInCode(...)` and KaTeX escapes HTML entities, but the `catch` branch returns raw `latex` without HTML-escaping (`<`, `>`) or Vue-escaping (`{{`). Any `<` without a space (very common in math, e.g. `a<b`, `i<n`) or `{{` (e.g. `\fracc{{1+}}{2}`) is parsed as raw HTML or a Vue mustache expression.
2. **KaTeX errors are silently swallowed by default:** `setupKatex()` defaults to `{ strict: false }`, leaving `options.throwOnError` as `undefined`. KaTeX treats `undefined` as `throwOnError: true` and throws, but `if (options.throwOnError)` evaluates to `false` — so **no warning is ever printed** to explain why KaTeX failed.
3. **Shared `options` object is mutated in place:** `options.displayMode = false` / `options.displayMode = true` mutates the shared `utils.katexOptions` object across renders.

## What Happens to a Project if This Issue Still Exists

- **Broken production builds (`slidev build`):** A single typo in a LaTeX expression containing `<` or `{{` fails the entire build with a cryptic Vue/Rolldown template error (`Illegal '/' in tags.`, `Element is missing end tag.`, or `Error parsing JavaScript expression`) instead of gracefully falling back to displaying the raw formula text.
- **Disrupted live editing (`slidev dev`):** While typing or editing formulas containing `<` or `{{`, any temporary invalid LaTeX triggers a full Vite/Vue compile error overlay instead of a graceful fallback.
- **Confusing debugging experience:** Because `console.warn(error)` is never called under default options, users see a Vue HTML/JS syntax error with zero indication that the real root cause is a KaTeX parse error.

## Steps to Reproduce

```bash
pnpm install
```

### Reproduce via `slidev build`

```bash
pnpm build
```

**Actual result:** Build fails with Vue template compiler errors and prints **no** KaTeX warning:
- Slide 2 (`$\fracc{a<b}{c}$`): `RolldownError: Illegal '/' in tags.` / `Element is missing end tag.`
- Slide 3 (`$\fracc{{1+}}{2}$`): `RolldownError: Error parsing JavaScript expression: Unexpected token`

### Reproduce via `slidev dev`

```bash
pnpm dev
```

1. **Slide 1 (Control):** Renders both valid formulas (`$\frac{a<b}{c}$` and `$\frac{{1+1}}{2}$`) normally.
2. **Slide 2 (Case 1):** Crashes with a Vite/Vue template syntax error overlay (`Illegal '/' in tags.` / `Element is missing end tag.`), with no KaTeX warning in the terminal.
3. **Slide 3 (Case 2):** Crashes with a Vite/Vue JS expression syntax error overlay (`Error parsing JavaScript expression`), with no KaTeX warning in the terminal.

## Expected Behavior

- Invalid LaTeX in `katexInline` / `katexBlock` should fall back gracefully by escaping both HTML entities (`md.utils.escapeHtml`) and Vue mustache delimiters (`escapeVueInCode`) so it never breaks Vue SFC compilation.
- KaTeX parse errors should be logged when `options.throwOnError !== false` (matching KaTeX's default `throwOnError: true`).
- `katexInline` / `katexBlock` should pass `{ ...options, displayMode: false | true }` instead of mutating the shared `options` object.
