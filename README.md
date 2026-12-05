# Best-Fit Circle using C++

## Project Overview

This project implements a best-fit circle calculation using selected points on a 20 × 20 grid.

The user can select or deselect grid points using the left mouse button. After selecting the points, pressing the `G` key calculates and displays a circle that best fits the selected points using an algebraic least-squares method.

The application uses Gaussian elimination with partial pivoting to solve the resulting system of equations.

## Features

- Displays a 20 × 20 grid.
- Allows users to select and deselect grid points using mouse clicks.
- Highlights selected points in blue and unselected points in gray.
- Calculates a best-fit circle using the selected points.
- Checks for insufficient and collinear input points.
- Displays the fitted circle in red.
- Supports keyboard controls to generate and reset the result.

## Algorithm

1. Display the 20 × 20 grid.
2. When the user clicks near a grid point, identify the nearest point and toggle its selection state.
3. When the `G` key is pressed, collect the coordinates of all selected points.
4. Check whether at least three points are selected.
5. Perform a collinearity check to reject points that lie approximately along a straight line.
6. Form the normal equations for algebraic least-squares circle fitting.
7. Solve the resulting 3 × 3 linear system using Gaussian elimination with partial pivoting.
8. Calculate the circle centre and radius from the solved coefficients.
9. Display the fitted circle if the calculation is successful.

## Mathematical Approach

The circle equation is represented as:

```text
x² + y² = Ax + By + C
```

The least-squares method is used to estimate the coefficients `A`, `B`, and `C`.

The centre and radius are calculated as:

```text
Centre X = A / 2

Centre Y = B / 2

Radius = √(C + (A² + B²) / 4)
```

## Technologies Used

- C++
- OpenGL
- GLUT
- Visual Studio

## Project Structure

```text
Best-Fit-Circle/
│
├── Assignment.slnx
├── Assignment.vcxproj
├── Assignment.vcxproj.filters
├── main.cpp
├── Canvas.cpp
├── Canvas.h
├── MyCanvas.cpp
├── MyCanvas.h
├── glut.h
├── glut32.lib
├── glut32.dll
└── README.md
```

## Build and Execution

1. Install Visual Studio with the C++ Desktop Development workload.
2. Open `Assignment.slnx` in Visual Studio.
3. Select the Win32 platform and Debug or Release configuration.
4. Build the project using **Build Solution**.
5. Run the application using **Start Without Debugging**.

The supplied GLUT runtime library (`glut32.dll`) must be accessible when running the application.

## Controls

| Input | Operation |
|---|---|
| Left mouse button | Select or deselect the nearest grid point |
| G / g | Calculate and display the best-fit circle |
| C / c | Clear all selected points and the fitted circle |
| ESC | Exit the application |

## Limitations

- Nearly collinear points may produce a circle with a very large radius, resulting in an unsuitable visual representation.
- The algebraic least-squares method minimizes algebraic error rather than actual radial distance.
- Numerical accuracy may be affected by poorly distributed or nearly collinear input points.
- Optional ellipse-fitting functionality has not been implemented.

## Author

**Akash K**

C++ Software Engineering Assignment – Articulus Surgical
