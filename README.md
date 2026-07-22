# Rectangle Class Project

A simple C++ console program that demonstrates class design using a `Rectangle` class with encapsulated length/width data, getter/setter methods, and area calculation.

## Files

| File | Description |
|---|---|
| `Rectangle.h` | Class declaration for `Rectangle` — private data members (`length`, `width`), constructor with default arguments, and public method declarations. |
| `Rectangle.cpp` | Method definitions for `Rectangle` (`SetLength`, `SetWidth`, `GetLength`, `GetWidth`, `GetArea`, `Display`). |
| `main.cpp` | Driver program — creates an array of `Rectangle` objects, takes user input for each, and prints their dimensions and area. |

## Class Overview: `Rectangle`

**Private members**
- `double length`
- `double width`

**Public methods**
- `Rectangle(double l = 0.0, double w = 0.0)` — constructor with default values
- `~Rectangle()` — destructor
- `void SetLength(double l)` — sets the length
- `void SetWidth(double w)` — sets the width
- `double GetLength() const` — returns the length
- `double GetWidth() const` — returns the width
- `double GetArea() const` — returns `length * width`
- `void Display() const` — prints length, width, and area

## Program Flow (`main.cpp`)

1. Creates an array of `Rectangle` objects (`R[size]`), with `size = 3`.
2. `input(Rectangle R[], int size)` — prompts the user for the length and width of each rectangle and stores them via `SetLength` / `SetWidth`.
3. `print(int size, Rectangle R[])` — loops through the array and calls `Display()` on each rectangle.

## How to Build & Run

Using g++:
```bash
g++ main.cpp Rectangle.cpp -o rectangle_program
./rectangle_program
```

Using an IDE (e.g., Visual Studio, Code::Blocks):
1. Create a new C++ console project.
2. Add `Rectangle.h`, `Rectangle.cpp`, and `main.cpp` to the project.
3. Build and run.

## Sample Output

```
Enter input for R:1
Enter length of Rectangle:5
Enter length of Rectangle:3
Enter input for R:2
...
Output for R:1
Length of Rectangle:5
Width of Rectangle:3
Area of Rectangle:15
...
```

## Notes

- The uploaded source files are currently **entirely commented out** (each line starts with `//`). Before building, uncomment the code in all three files so the compiler can see the actual class and program logic.
- `main.cpp` includes `system("pause")`, which is Windows-specific. On Linux/macOS, remove this line or replace it with `std::cin.get()` if you want the console to pause before closing.
- `Rectangle.h` uses `using namespace std;` in the header — generally best practice is to avoid this in header files to prevent polluting the namespace of any file that includes it. Consider moving `using namespace std;` into the `.cpp` files instead, or fully qualifying `std::` names in the header.
