# Principal
## MainActivity.kt

### Information
- The initial activity loaded when the application starts.
- Functions as a state machine, handling navigation between pages instead of acting as a displayable page.
- As the `MobileprojectTheme`, so every page is affected by it.

### Responsibility
- Manage navigation between app windows.
- Apply the theme to every pages.

---
## RoutineFormPage.kt

### Information
- TODO

### Responsibility
- TODO

---

## RoutineListPage.kt

### Information
- TODO

### Responsibility
- TODO

---

# Secondary
## Color.kt

### Information
- A utility for retrieving consistent color values across different pages of the app.

### Responsibility
- Define and provide color values used throughout the app.

---

## Theme.kt

### Information
- Applies color themes (dark or light) based on the user's selected theme or the system's Android theme.

### Responsibility
- Set primary, secondary, and tertiary colors globally in the app.

---

## Type.kt

### Information
- Manages typography settings for the app, ensuring accessibility and consistency based on user configuration.

### Responsibility
- Apply appropriate typography across the app.