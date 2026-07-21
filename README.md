# Simple Password Generator

A beginner-friendly desktop application built with Python and Tkinter that generates secure, random passwords based on customizable criteria.

## Description

This project provides a simple graphical user interface (GUI) for generating passwords. Users can specify the desired password length and choose whether to include numbers and special characters. Generated passwords can be copied to the clipboard with a single click.

## Features

- 🖥️ Simple, intuitive Tkinter GUI
- 🔢 Adjustable password length (via spinbox)
- 🔤 Option to include numbers
- 🔣 Option to include special characters
- 📋 One-click "Copy to Clipboard" functionality
- ⚠️ Input validation with user-friendly error messages
- 🐍 Uses Python's built-in `random` and `string` modules

## Screenshot

*(Add a screenshot of the running application here once available)*

## Requirements

- Python 3.7+
- `pyperclip` (for clipboard support — see `requirements.txt`)

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/simple-password-generator.git
   cd simple-password-generator
   ```

2. (Optional but recommended) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate    # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the application:
   ```bash
   python main.py
   ```

> **Note:** If `pyperclip` is not installed, the app will automatically fall back to Tkinter's built-in clipboard support, so it will still work.

## Project Structure

```
simple-password-generator/
├── main.py
├── README.md
├── .gitignore
└── requirements.txt
```

## How to Contribute

Contributions are welcome! To contribute:

1. Fork this repository.
2. Create a new branch for your feature or fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Make your changes and commit them:
   ```bash
   git commit -m "Add: description of your change"
   ```
4. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
5. Open a Pull Request describing your changes.

### Ideas for Contributions
- Add a password strength indicator
- Add option to exclude ambiguous characters (e.g., `0`, `O`, `l`, `1`)
- Add dark mode / theming
- Add password history log
- Add unit tests

## License

This project is open source and available under the MIT License.
