# Návod na stiahnutie a spustenie

Tento návod opisuje, ako pripraviť a spustiť hru Tic-Tac-Toe.

## 1. Stiahnite si projekt

Vyberte si jeden zo spôsobov:

- **Git:** v termináli spustite:

  ```bash
  git clone https://github.com/JanIvicic/Tic-Tac-Toe.git
  cd Tic-Tac-Toe
  ```

- **ZIP:** na stránke [projektu na GitHube](https://github.com/JanIvicic/Tic-Tac-Toe) kliknite na **Code → Download ZIP** a archív rozbaľte.

Ak ste použili ZIP, otvorte terminál v rozbalenom priečinku projektu.

## 2. Nainštalujte Python

Stiahnite si Python 3 z [python.org/downloads](https://www.python.org/downloads/). Vo Windows počas inštalácie zaškrtnite **Add Python to PATH**.

Overte inštaláciu:

```bash
python --version
```

Vo Windows môžete použiť aj `py --version`; v macOS alebo Linuxe môže byť príkaz `python3 --version`.

## 3. Nainštalujte Pygame

Spustite príkaz vhodný pre váš systém:

```bash
# Windows
py -m pip install pygame

# macOS alebo Linux
python3 -m pip install pygame
```

Ak už príkaz `python` vo vašom systéme odkazuje na Python 3, môžete použiť `python -m pip install pygame`.

## 4. Spustite hru

Uistite sa, že terminál je otvorený v priečinku projektu, a spustite:

```bash
# Windows
py main.py

# macOS alebo Linux
python3 main.py
```

Ak váš systém používa príkaz `python` pre Python 3, funguje aj `python main.py`.

## Riešenie problémov

- **Príkaz Python sa nenašiel:** skontrolujte inštaláciu Pythonu a vo Windows možnosť **Add Python to PATH**.
- **Chýba modul `pygame`:** nainštalujte ho príkazom `py -m pip install pygame` alebo `python3 -m pip install pygame`.
- **Súbor `main.py` sa nenašiel:** v termináli sa najprv presuňte do priečinka, v ktorom sa nachádza projekt.
