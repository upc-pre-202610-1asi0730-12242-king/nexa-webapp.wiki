# UI/UX Guidelines

## Design Goal

The Nexa WebApp interface should feel clear, operational, and trustworthy for B2B users working with cold chain processes. It needs to convey data clarity and system stability above all.

## Interface Principles

- **Prioritize clarity over decoration**: Avoid busy or high-distraction layout designs.
- **Use consistent spacing and alignment**: Build layouts using PrimeFlex responsive grids and standard spacings.
- **Keep actions visible and understandable**: Primary actions should be highlighted, while secondary actions are clearly separated.
- **Use status indicators for operational information**: Standardize color meanings for temperatures, stock statuses, and order steps (e.g., Red for critical warnings, Yellow for alerts, Green for normal operation).
- **Avoid overloaded screens**: Use lazy load tabs, pagination, or collapsible sections when presenting dense data.
- **Design tables and dashboards for fast scanning**: Keep column widths explicit and align text logically.

## Visual Consistency

Always prefer reusing PrimeVue components or existing project templates for the following elements:

- Buttons (standard, outline, text, and icons)
- Cards (for metric summaries and dashboard blocks)
- Tables (with integrated sorting and search filters)
- Forms (aligned input fields with error helper texts)
- Status badges (representing order status, cold chain threshold alarms)
- Navigation elements (sidebar lists, tab bars)
- Empty states (with clear illustrations and call-to-actions)
- Error states (user-friendly instructions to recover)

## Accessibility Basics

- **Contrast ratio**: Ensure all texts meet the minimum WCAG contrast standards.
- **Form labels**: Provide explicit, accessible label text for every input form element.
- **Multi-sensory status**: Never rely solely on color to communicate status (e.g., accompany warning colors with descriptive badges like "ALARM: Exceeded Threshold").
- **Keyboard navigation**: Keep interactive actions reachable and predictable via standard tab focusing.

## Maintenance Rule

When a new reusable UI pattern is introduced or a design token (color palette, custom styling theme) is changed, document it here or update the main landing repository `README.md`.
