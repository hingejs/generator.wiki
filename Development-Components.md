The idea of a component is to create a large widget that might use multiple elements and/or have dependencies on services.

### Good Practices
- Follow custom element best practices
- It's ok to have dependencies, keep logic in services
- Focus on the view and user interaction

### Bad Practices
- Creating components that have many grand child components that make it harder to track
- Components should not directly manipulate outer components
