# coding-stuff

Small coding projects for practice.

## Projects

### Calculator (`calc 1.4.html`)

A basic calculator in a single HTML file, with its styles and JavaScript inside. It needs no build step and no server: open the file in a browser.

**Supported operations:** addition, subtraction, multiplication and division, with decimal numbers. Chained operations are calculated left to right, and a result can be used as the start of the next calculation.

**Buttons:** digits `0`–`9`, `00`, `.`, the four operators, `=`, `C` (clear all), and `⌫` (delete the last digit).

**Keyboard shortcuts:**

| Key | Action |
|-----|--------|
| `0`–`9`, `.` | Enter a digit or decimal point |
| `+`, `-`, `*`, `/` | Choose an operator |
| `Enter` or `=` | Calculate |
| `Backspace` | Delete the last digit |
| `Escape`, `C` | Clear all |

**Errors:** division by zero and invalid input show a message in the display for 2 seconds.

#### Known limitations

- Results are calculated with JavaScript floating-point numbers, so some decimal results may show rounding errors (for example `0.1 + 0.2` shows `0.30000000000000004`).
- Pressing `=` after a single number without an operator shows an error.
