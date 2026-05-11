## Brief overview
This rule captures the preferred approach for building React components, emphasizing reusability and separation of concerns.

## Component reusability
- Before creating a new component, always check if an existing reusable component can be used or extended.
- Favor small, focused components that can be composed together rather than large, monolithic components.
- Common UI primitives like buttons, modals, inputs, cards, and loaders should be built as reusable components in a dedicated `src/components/ui/` directory.
- Each reusable component should accept props for customization (e.g., variants, sizes, labels) rather than being hardcoded for a single use case.
- Business logic should live in custom hooks or service files, not inside reusable UI components.