# Gradio Applications – Calculator and Student Marks Calculator

## GitHub Repository

**Repository:** https://github.com/srpriya551/gradio

## About the Project

This repository contains two simple web applications developed using Python and Gradio. These applications demonstrate how to create interactive user interfaces for Python functions using Gradio.

## Applications

### 1. Gradio Calculator (`gradio_calculator.py`)

A simple calculator application that performs basic arithmetic operations on two numbers.

**Features:**
- Addition
- Subtraction
- Multiplication
- Division
- Division-by-zero error handling
- Input validation
- Calculate and Clear buttons

### 2. Gradio Student Marks Calculator (`gradio_total_marks.py`)

An interactive application that calculates the total and average marks of a student across three subjects.

**Features:**
- Accepts marks for three subjects.
- Calculates total marks.
- Calculates average marks.
- Displays results using a Gradio interface.

## Technologies Used

- Python
- Gradio

## Installation

```bash
pip install gradio
```

## How to Run

Clone the repository:https://github.com/srpriya551/gradio

```bash
git clone https://github.com/srpriya551/gradio
```

Navigate to the repository folder:

```bash
cd https://github.com/srpriya551/gradio
```

Run the calculator:

```bash
python gradio_calculator.py
```

Run the student marks calculator:

```bash
python gradio_total_marks.py
```

Open the local URL displayed in the terminal to use the application.

## Repository Structure

```text
Gradio-Applications/
│
├── gradio_calculator.py
├── gradio_total_marks.py
├── requirements.txt
└── README.md
```

## Learning Outcomes

- Creating interfaces using `gr.Blocks()` and `gr.Interface()`.
- Using Gradio components such as Number, Dropdown, Textbox and Button.
- Connecting Python functions to interface components.
- Handling button click events using `.click()`.
- Displaying outputs dynamically.
- Launching applications using `demo.launch()`.

## Conclusion

These applications demonstrate how Python functions can be converted into interactive web applications using Gradio with minimal code.
