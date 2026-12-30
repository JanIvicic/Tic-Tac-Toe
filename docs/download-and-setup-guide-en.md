# Download and setup guide

Follow these steps to install and launch Tic-Tac-Toe.

## 1. Download the project

Choose one of these options:

- **Git:** run these commands in a terminal:

  ```bash
  git clone https://github.com/JanIvicic/Tic-Tac-Toe.git
  cd Tic-Tac-Toe
  ```

- **ZIP:** open the [project on GitHub](https://github.com/JanIvicic/Tic-Tac-Toe), select **Code → Download ZIP**, and extract the archive.

If you downloaded the ZIP, open a terminal in the extracted project folder.

## 2. Install Python

Download Python 3 from [python.org/downloads](https://www.python.org/downloads/). On Windows, select **Add Python to PATH** during installation.

Verify the installation:

```bash
python --version
```

On Windows, you can also use `py --version`; on macOS or Linux, the command may be `python3 --version`.

## 3. Install Pygame

Run the command for your operating system:

```bash
# Windows
py -m pip install pygame

# macOS or Linux
python3 -m pip install pygame
```

If `python` points to Python 3 on your system, you can also run `python -m pip install pygame`.

## 4. Launch the game

Make sure your terminal is in the project folder, then run:

```bash
# Windows
py main.py

# macOS or Linux
python3 main.py
```

If `python` points to Python 3 on your system, `python main.py` works too.

## Troubleshooting

- **Python command not found:** check your Python installation and, on Windows, the **Add Python to PATH** option.
- **`pygame` module not found:** install it with `py -m pip install pygame` or `python3 -m pip install pygame`.
- **`main.py` not found:** change your terminal's working directory to the project folder first.
