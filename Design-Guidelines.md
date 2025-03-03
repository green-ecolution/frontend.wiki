## Style Guidelines

The design of the application was created using [Figma](https://www.figma.com), a software for UX/UI design and prototyping. This section outlines the key design guidelines to ensure a consistent development process. By following these guidelines, new components can be seamlessly integrated into the existing design, maintaining a unified and cohesive look throughout the user interface.

### Fonts
The design uses two different fonts:
1. [Lato](https://fonts.google.com/specimen/Lato) for headlines
2. [Nunito Sans](https://fonts.google.com/specimen/Nunito+Sans) for the text body

### Colors
The design of the application uses four main colors. Additional colors can be used as long as they are based on this palette, for example, by lightening or darkening them with black or white. The background color is always the light gray tone, while the body text is consistently in black. This ensures a cohesive and visually harmonious appearance.

- light green: `#ACB63B`
- dark green: `#4C7741`
- light grey: `#FCFCFC`
- dark grey: `#171717`

All other used colors can be found in the `tailwind.config.ts`.

![colors](https://github.com/user-attachments/assets/7baad253-8187-459e-9623-cb442b8d5dd3)

For accessibility reasons, not all color combinations should be used. To ensure sufficient contrast and readability, refer to the following graphic, which was created using [ EightShapes Contrast Grid](https://contrast-grid.eightshapes.com). This helps maintain an inclusive design that is accessible to all users.

![contrast](https://github.com/user-attachments/assets/f938c860-e1ce-4524-b977-8706edae7c37)

## Components
The application is built using a component-based architecture, which promotes reusability, maintainability, and scalability. UI elements are developed as independent, modular components that can be easily combined to form complex user interfaces. This approach ensures that the application remains flexible, easy to extend, and consistent in design and functionality across different parts of the platform.

## Responsive Web Design & Mobile-First Approach
The development follows a mobile-first approach, meaning the application is initially optimized for smaller screens and then scaled up for larger devices. This ensures that mobile users, who represent a significant portion of web traffic, have a seamless and efficient experience.
