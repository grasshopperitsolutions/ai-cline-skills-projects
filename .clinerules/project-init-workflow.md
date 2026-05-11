## Brief overview
This rule captures the preferred workflow when starting a new project, ensuring the user is consulted on key design decisions before any code is written.

## Project initialization process
- When beginning a new project, **always ask the user to describe the desired color scheme and overall theme** (e.g., warm/cool tones, brand colors, primary accent color, general aesthetic direction).
- Wait for the user's input before creating any theme-related code or selecting color tokens.
- Do not invent or assume color values, brand colors, or theme preferences — these must be provided by the user.
- Once the user responds, translate their description into a concrete set of CSS custom property values for both light and dark themes.

## Other design decisions to clarify upfront
- Ask the user about any known content or pages the project should include (e.g., Home, About, Contact) to plan the navigation structure for the header and footer.
- If the project needs specific images, logos, or branding assets, ask the user if they have files to provide or if placeholder content should be used initially.