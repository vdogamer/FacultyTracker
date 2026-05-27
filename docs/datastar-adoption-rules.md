# Datastar Adoption Rules

Datastar will be used as a progressive enhancement layer for FacultyTracker.

## Purpose

Datastar should improve selected MVC screens without replacing the ASP.NET Core MVC foundation.

## Rules

1. Build the standard MVC version first.
2. Add Datastar only after the feature works without it.
3. Keep business logic on the server.
4. Use Razor partials or server-generated HTML for updates.
5. Avoid unnecessary custom JavaScript.
6. Preserve accessibility and keyboard behavior.
7. Do not hide validation or error handling behind dynamic behavior.
8. Every Datastar feature must have a documented non-Datastar baseline.

## First Datastar Use Cases

- Live faculty search
- Active/inactive status toggle
- Inline validation feedback
- Refreshable report cards
- Success/error message patches
