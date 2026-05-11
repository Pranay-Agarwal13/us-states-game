# 🗺️ U.S. States Game

An interactive geography quiz game built with Python where you test your knowledge of all 50 U.S. states by typing their names onto a blank map!

## 🎮 How to Play

1. Run `main.py` to start the game.
2. A blank map of the United States will appear on screen.
3. A prompt will ask: **"What's another state's name?"**
4. Type the name of any U.S. state and press **Enter**.
5. If correct, the state name will appear at its location on the map.
6. Keep guessing until you name all **50 states** — or type **"Exit"** to quit early.

> **Tip:** Typing `Exit` will save all the states you missed into a `states_to_learn.csv` file so you can review and improve next time!

## 📁 Project Structure

```
us-states-game/
├── main.py               # Main game logic
├── 50_states.csv         # Dataset with state names and map coordinates
├── blank_states_img.gif  # Blank U.S. map image used as the game background
└── states_to_learn.csv   # Auto-generated file of states you haven't guessed yet
```

## 🛠️ Requirements

- Python 3.x
- [Turtle](https://docs.python.org/3/library/turtle.html) (built-in)
- [Pandas](https://pandas.pydata.org/)

Install dependencies with:

```bash
pip install pandas
```

## ▶️ Running the Game

```bash
python main.py
```

## 📚 What I Learned

This project was built as part of the **100 Days of Code: The Complete Python Pro Bootcamp**. Key concepts practiced:

- Working with the `turtle` module for GUI and user input
- Reading and filtering CSV data with `pandas`
- List comprehensions
- Writing DataFrames back to CSV files

## 📄 License

This project is shared for learning and personal use.
