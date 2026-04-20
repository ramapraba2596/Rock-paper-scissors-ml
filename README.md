🤖 Rock Paper Scissors AI (Machine Learning Project)

📌 Overview

This project is part of a Machine Learning certification challenge where the goal is to build an intelligent agent that plays the classic Rock-Paper-Scissors game against multiple automated opponents (bots).

Unlike a random strategy (which wins ~50% of the time), this AI is designed to analyze patterns in opponent behavior and consistently achieve a win rate above 60%.

---

🎯 Problem Statement

Create a function:

def player(prev_play):

Where:

- "prev_play" → opponent’s last move ("R", "P", or "S")
- The function must return your next move ("R", "P", or "S")

⚠️ Constraints:

- First call will have an empty string ("""")
- Must adapt dynamically to different bots
- Must win ≥ 60% against all opponents

---

🧠 Approach & Strategy

This project uses a pattern recognition–based strategy inspired by basic machine learning concepts.

🔍 Key Ideas:

- Track opponent move history
- Identify repeating patterns
- Predict future moves
- Play the optimal counter move

---

⚙️ Algorithm Explanation

1. 📥 Data Collection

- Store all opponent moves in a list ("opponent_history")

2. 🎲 Initial Phase

- For the first few rounds (less than 3 moves), play randomly
  (insufficient data for prediction)

3. 🔗 Pattern Recognition

- Observe sequences of last 3 moves
  Example: ""RPS"", ""PPR"", ""SSR""

- Maintain a dictionary:

patterns = {
    "RPS": 4,
    "PPR": 2
}

---

4. 🔮 Prediction Logic

- Take last 2 moves of opponent
- Find matching patterns starting with those 2 moves
- Choose the most frequent continuation

Example:

Opponent history: R → P → S → R → P

Last 2 moves: "RP"

Possible patterns:
"RPS" → occurs 4 times

Prediction: "S"

---

5. 🥊 Counter Strategy

Opponent Move| Our Move
Rock (R)| Paper (P)
Paper (P)| Scissors (S)
Scissors (S)| Rock (R)

---

📊 Performance Analysis

Opponent Bot| Win Rate
Quincy| ✅ > 60%
Abbey| ✅ > 60%
Kris| ✅ > 60%
Mrugesh| ✅ > 60%

📈 Typical Results:

- Average win rate: 65% – 75%
- Significantly better than random strategy

---

🧪 Testing

Use the "play" function:

play(player, quincy, 1000)
play(player, abbey, 1000)
play(player, kris, 1000)
play(player, mrugesh, 1000)

Optional verbose mode:

play(player, quincy, 1000, verbose=True)

---

📁 Project Structure

rock-paper-scissors-ai/
│
├── RPS.py              # Main AI logic
├── RPS_game.py         # Game engine (do not modify)
├── main.py             # Testing file
├── test_module.py      # Unit tests
└── README.md           # Documentation

---

▶️ How to Run

1. Clone Repository

git clone https://github.com/your-username/rock-paper-scissors-ai.git

2. Navigate

cd rock-paper-scissors-ai

3. Run Program

python main.py

---

🚀 Future Improvements

- Implement Markov Chains (higher order)
- Use Reinforcement Learning
- Detect opponent strategy switching
- Add neural network-based prediction

---

💡 Key Learning Outcomes

- State management in functions
- Pattern recognition
- Predictive modeling basics
- Strategy optimization
- Writing adaptive algorithms

---

📌 Conclusion

This project demonstrates how even simple machine learning-inspired techniques like pattern tracking and prediction can significantly outperform random strategies in competitive environments.

---

👤 Author

Name: Ramapraba kumaran
Project: Machine Learning 

---

⭐ If you like this project

Give it a star on GitHub!
