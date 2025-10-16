# Temperature Converter

## Summary
The Temperature Converter is a simple single-page web application that allows users to input a temperature value in either Celsius or Fahrenheit. As the user types, the application instantly updates the corresponding temperature in the other unit, providing real-time conversion with precision.

## Setup
This application is a static HTML file. To use it:
1. Download or clone the repository containing the `index.html` file.
2. Open `index.html` in any modern web browser (such as Chrome, Firefox, Edge, or Safari).
3. Enter a temperature value in either the Celsius or Fahrenheit input box, and see the conversion update instantly.

## Code Explanation
The application's interface consists of two text fields for Celsius and Fahrenheit temperatures, styled with CSS for a clean look. The core functionality is handled by JavaScript event listeners attached to each input field:
- When the user types in one input, the script validates the input to ensure it's a valid number or a permissible partial number.
- If valid, it computes the equivalent temperature using the respective conversion formula and updates the other input field.
- To prevent recursive updates, it tracks which input was last modified and ignores subsequent events triggered by the other field's programmatic change.
- The conversion outputs are limited to two decimal places for readability.

## License
This project is licensed under the MIT License. See the [`LICENSE`](LICENSE) file for details.