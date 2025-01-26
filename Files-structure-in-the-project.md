# MainActivity.kt
## Information
This is the activity loaded at the start of the application. It doesn't display anything in itself and is more like a state machine between pages than a page itself.

## Responsibility
- Manage the navigation between the windows.

---

# Color.kt
## Information
This is just something you call to get your color right in different pages

## Responsibility
- Contain the color values of the color used in the app.

---

# Theme.kt
## Information
This apply the colors based on the theme chose (dark and light) it also check the android theme and chose the right theme base on it

## Responsibility
- Apply the right colors as primary secondary and tertiary in the app everywhere

---

# Type.kt
## Information
Similar to theme. Apply the right typography based on the user configuration to give some accessibility to the app

## Responsibility
- Apply the right typography everywhere in the app
