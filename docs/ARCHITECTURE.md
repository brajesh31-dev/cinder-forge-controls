# Architecture

Each component is an independent form-associated custom element with inline CSS and original SVG. A native input or semantic button drives its real state, form value, geometry and accessible feedback. The standalone demo exposes actual FormData and reset; the gallery loads visible controls.

```mermaid
flowchart TD
  A[Pointer, touch or keyboard] --> B[Native input or semantic action]
  B --> C[Validate and update local state]
  C --> D[Update form value and accessible feedback]
  C --> E[Animate the actual mechanism]
  E --> F[Reduced motion retains the same state]
  D --> G[Form submission or reset]
```

No external resource fetches or runtime dependencies. All 53 modules have distinct state contracts documented in [API.md](API.md). The umbrella exports the same independent modules.
