# Shape-List-App
A Java Swing desktop app for building a list of shapes and calculating their areas. There is an existing application that show a list of shape objects. A shape object could be a square, triangle, circle, or rectangle. The application already works under the assumption of 1 interface (Shape) which groups other 4 classes (Circle, Square, Triangle, and Rectangle).

## Features

- Add a shape with the buttons at the bottom of the window
- View all added shapes and their dimensions in a scrollable list
- Click **Show Area** on any row to see its area to two decimal places
- Canceled or non-numeric input is ignored without crashing the app

## Getting Started

Requires JDK 8 or later. From the repository root:

```bash
javac -d out edu/txst/assignment2/*.java
java -cp out edu.txst.assignment2.ShapeManager
```

## Project Structure

All source files are in `edu/txst/assignment2/`.

| File | Purpose |
|---|---|
| `Shape.java` | Interface declaring `getArea()` and `getClassName()` |
| `Circle.java` | Circle defined by radius |
| `Square.java` | Square defined by side length |
| `Rectangle.java` | Rectangle defined by width and length |
| `Triangle.java` | Triangle defined by base and height |
| `ShapeManager.java` | Window, buttons, input dialogs, shape list and `main` |

## Equations

| Shape | Area | Variables |
|---|---|---|
| Circle | $A = \pi r^2$ | *r* = radius |
| Square | $A = s^2$ | *s* = side |
| Rectangle | $A = w \times l$ | *w* = width, *l* = length (entered as "Height") |
| Triangle | $A = \frac{1}{2}bh$ | *b* = base, *h* = height |

## Concepts Learned

- **Interfaces:** `Shape` defines what every shape must be able to do
- **Polymorphism:** the list code works with any `Shape`, and each class supplies its own area calculation
- **Encapsulation:** dimensions are stored in private fields
- **Method overriding:** `getArea()`, `getClassName()` and `toString()`
- **GUI programming:** `JFrame`, `JPanel`, `JScrollPane` and dialogs
- **Layout managers:** `BorderLayout`, `BoxLayout` and `GridLayout`
- **Event handling:** button listeners written as lambda expressions
- **Exception handling:** catching errors from canceled or invalid input
- **Event Dispatch Thread:** starting the UI with `SwingUtilities.invokeLater`
- **Packages:** organizing classes under `edu.txst.assignment2`

## Known Limitations and Future Improvements

- Zero and negative dimensions are accepted. Input should be validated.
- Invalid input fails silently. An error message would help the user.
- Shapes cannot be edited or removed.
- The list is not saved when the app closes.
- Adding a new shape type requires changes to `ShapeManager` as well as a new class.
