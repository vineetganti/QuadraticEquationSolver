# Quadratic Equation Solver — Android App

An Android application that solves quadratic equations of the form **ax² + bx + c = 0** using the discriminant method. Built with Android Data Binding to keep UI and logic cleanly separated.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Concepts](#key-concepts)
- [Project Structure](#project-structure)
- [Code Walkthrough](#code-walkthrough)
    - [activity_main.xml](#activity_mainxml)
    - [MyEquation.java](#myequationjava)
    - [MainActivity.java](#mainactivityjava)
- [How It Works — The Math](#how-it-works--the-math)

---

## Project Overview

The app takes three numeric inputs (`a`, `b`, `c`) from the user and calculates the roots of the quadratic equation using the discriminant formula. Results are displayed directly on screen without navigating away.

---

## Key Concepts

### Android Data Binding

Data Binding is an Android Jetpack library that lets you bind UI components in your XML layouts directly to data sources in your app — eliminating most `findViewById()` calls and manual UI updates.

In this project, Data Binding connects the `EditText` fields in `activity_main.xml` directly to fields in the `MyEquation` class, so user input is automatically reflected in the model.

**Two-Way Binding (`@={}`)** is used here. The `@=` syntax (as opposed to one-way `@{}`) means changes flow in both directions: from model to UI, and from UI back to model. This is what allows the `EditText` values to update the `a`, `b`, `c` fields in `MyEquation` automatically as the user types.

```xml
<!-- One-way binding: model → UI only -->
android:text="@{myequation.a}"

<!-- Two-way binding: model ↔ UI -->
android:text="@={myequation.a}"
```

### BaseObservable

`MyEquation` extends `BaseObservable`, which is provided by the Data Binding library. This gives the class a `notifyPropertyChanged()` method, allowing it to signal to the binding library that a specific field has changed and the UI should update.

Fields marked with `@Bindable` on their getters tell the Data Binding compiler to generate the necessary observation code for that property.

### String → Numeric Conversion

The input fields are defined as `String` in `MyEquation`. This is intentional — `EditText` always gives you a `String`, and keeping the model fields as `String` makes the two-way binding straightforward. When it's time to calculate, they are converted to `int` locally:

```java
int a = Integer.parseInt(getA());
```

---

## Project Structure

```
app/
├── java/com/example/quadraticequationsolver/
│   ├── MainActivity.java       # Entry point, sets up Data Binding
│   └── MyEquation.java         # Data model + equation logic
└── res/layout/
    └── activity_main.xml       # UI layout with binding declarations
```

---

## Code Walkthrough

### `activity_main.xml`

This is the UI layout file. Wrapping the root element in `<layout>` is required to enable Data Binding for this file.

**Data Declaration**

```xml
<data>
    <variable
        name="myequation"
        type="com.example.quadraticequationsolver.MyEquation" />
</data>
```

The `<data>` block declares the data sources available to this layout. Here, a variable named `myequation` of type `MyEquation` is declared. This is what allows binding expressions like `@={myequation.a}` to work throughout the file.

**Input Fields (Two-Way Binding)**

Three `EditText` views are defined for coefficients `a`, `b`, and `c`. Each uses two-way binding to stay in sync with the model:

```xml
<EditText
    android:text="@={myequation.a}"
    android:id="@+id/edit1"
    android:hint="Enter a"
    android:textColor="@color/white"
    android:textColorHint="@color/white"
    ... />

<EditText
    android:text="@={myequation.b}"
    android:id="@+id/edit2"
    android:hint="Enter b"
    ... />

<EditText
    android:text="@={myequation.c}"
    android:id="@+id/edit3"
    android:hint="Enter c"
    ... />
```

Each field is constrained vertically using `ConstraintLayout`, stacking one below the other (`constraintTop_toBottomOf`).

**Solve Button**

```xml
<Button
    android:onClick="@{myequation::solveEquation}"
    android:text="Solve!"
    ... />
```

The `android:onClick` attribute is bound directly to the `solveEquation` method on the `myequation` object using a method reference (`::` syntax). Pressing the button calls this method automatically — no `setOnClickListener` needed in Java.

**Result Display**

```xml
<TextView
    android:textSize="32sp"
    android:id="@+id/textView"
    android:textColor="@color/white"
    ... />
```

A `TextView` at the bottom of the screen displays the solution. It has no binding expression — it is updated programmatically inside `solveEquation()` via the binding reference.

---

### `MyEquation.java`

This class is the data model and contains all the equation-solving logic.

**Class Declaration**

```java
public class MyEquation extends BaseObservable {
    String a;
    String b;
    String c;
    ActivityMainBinding binding;
    ...
}
```

It extends `BaseObservable` to participate in the Data Binding observation system. It also holds a reference to `ActivityMainBinding` so it can update the `TextView` result directly.

**Constructor**

```java
public MyEquation(ActivityMainBinding binding) {
    this.binding = binding;
}
```

The binding reference is passed in from `MainActivity` so that `solveEquation()` can update the result `TextView`.

**Getters and Setters with `@Bindable`**

```java
@Bindable
public String getA() {
    return a;
}

public void setA(String a) {
    this.a = a;
}
```

The `@Bindable` annotation on each getter tells the Data Binding compiler to generate a `BR.a` constant (in the auto-generated `BR` class), which can be passed to `notifyPropertyChanged(BR.a)` to signal a change. This is the mechanism that makes the two-way binding reactive.

**`solveEquation()` — Core Logic**

```java
public void solveEquation(View view) {
    int a = Integer.parseInt(getA());
    int b = Integer.parseInt(getB());
    int c = Integer.parseInt(getC());

    double discriminant = b * b - 4 * a * c;

    double x1, x2;
    if (discriminant > 0) {
        x1 = (-b + Math.sqrt(discriminant)) / (2 * a);
        x2 = (-b - Math.sqrt(discriminant)) / (2 * a);
        binding.textView.setText("x1 = " + x1 + "\nx2 = " + x2);
    } else if (discriminant < 0) {
        binding.textView.setText("No real roots");
    } else {
        x1 = -b / (2 * a);
        binding.textView.setText("x1 = x2 = " + x1);
    }
}
```

The method signature takes a `View` parameter, which is required for any method used with `android:onClick` in XML. The three string fields are converted to integers locally, the discriminant is calculated, and the result is written to the `TextView` using `binding.textView.setText(...)`.

---

### `MainActivity.java`

This is the app's entry point. Its role is minimal — just wiring up Data Binding.

```java
public class MainActivity extends AppCompatActivity {

    ActivityMainBinding mainBinding;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        mainBinding = DataBindingUtil.setContentView(this, R.layout.activity_main);
        MyEquation equation = new MyEquation(mainBinding);
        mainBinding.setMyequation(equation);
    }
}
```

**Step by step:**

`DataBindingUtil.setContentView(this, R.layout.activity_main)` replaces the standard `setContentView()` call. It inflates the layout and returns the auto-generated binding class (`ActivityMainBinding`), which provides typed access to all views that have an `android:id`.

`new MyEquation(mainBinding)` creates the model and passes the binding object into it so `solveEquation()` can later update the `TextView`.

`mainBinding.setMyequation(equation)` links the `MyEquation` instance to the `myequation` variable declared in the XML `<data>` block. After this call, all binding expressions in the layout — `@={myequation.a}`, `@{myequation::solveEquation}`, etc. — are live and functional.

---

## How It Works — The Math

For a quadratic equation **ax² + bx + c = 0**, the discriminant **D = b² - 4ac** determines the nature of the roots:

| Condition | Roots |
|-----------|-------|
| D > 0 | Two distinct real roots: `x = (−b ± √D) / 2a` |
| D = 0 | One repeated real root: `x = −b / 2a` |
| D < 0 | No real roots (complex roots) |

The app covers all three cases and displays the appropriate result in the `TextView`.