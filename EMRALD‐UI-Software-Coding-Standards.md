## Coding Standards

### Component Structure

* Use functional components with hooks.
* Keep components small and focused, adhering to the single responsibility principle.
* Use container/presentational component patterns to separate logic from UI.
* If a feature has a lot of functionality, consider using a context API for that specific feature.
### State Management

* Use useState for local component state.
* Use context API for global state management (e.g. DiagramContext, ActionContext).
### Styling
[Material-UI Style Guide](https://mui.com/material-ui/customization/how-to-customize/)

* Utilize Material-UI's styling solution (e.g., makeStyles, styled, or sx prop). 
* Follow a consistent naming convention for CSS class names if additional custom styles are needed.
### File Organization

* Group related files into feature-based folders (e.g. EmraldDiagram, ActionForm, and SankeyTimelineDiagram).
* Use index files for barrel exports to simplify import statements where it is needed.
### Code Formatting

* Use Prettier or ESLint for consistent code formatting.
### Naming Conventions

* Use PascalCase for component and folder names.
* Use camelCase for variable and function names.
* Use UPPER_SNAKE_CASE for constants.
### JSX Specifics

* Always use self-closing tags if a component has no children.
* Use meaningful and descriptive names for props.
* Types dealing with the EMRALD model must be in the schema.

### Material-UI Specifics

* Use Material-UI components wherever possible to maintain a consistent look and feel.
* Leverage Material-UI's theme customization to adhere to the design system.
* Avoid inline styles; prefer using Material-UI's styling solutions (View the link in the Style section above).

### Commentary Standards
* Inline comments and documentation will be used to explain complex logic and algorithms within the code.
