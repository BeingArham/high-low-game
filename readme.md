# 🎮 High Low - Instagram Follower Game

A fun Python terminal game where you guess which social media account has more followers!

---

## 📌 About The Game

**High Low** is a guessing game inspired by the popular "Higher or Lower" game.  
You are shown two social media accounts and must guess which one has more followers.  
Your score increases with every correct answer — but one wrong guess ends the game!

---

## 📁 Project Structure

```
HIGH LOW/
│
├── main.py          # Main game logic and loop
├── game_data.py     # Data file containing account information
└── art.py           # ASCII art for logo and vs. display
```

---

## 🧠 How It Works

1. The game picks **two random accounts** from the data
2. You are shown both accounts with their name, description, and country
3. You type **'A'** or **'B'** to guess who has more followers
4. ✅ Correct → score increases, game continues
5. ❌ Wrong → game ends and your final score is shown

---

## 🗂️ File Descriptions

### `main.py`
- Contains the main game loop using a `while` loop
- Handles user input and score tracking
- Uses `format_data()` to display account info
- Uses `check_answer()` to validate the user's guess

### `game_data.py`
- Contains a list of dictionaries with account data
- Each account has: `name`, `follower_count`, `description`, `country`

### `art.py`
- Contains ASCII art for the game logo
- Contains the `vs` display shown between comparisons

---

## ▶️ How To Run

### Requirements
- Python 3.x

### Steps

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/high-low-game.git

# Navigate into the folder
cd high-low-game

# Run the game
python main.py
```

---

## 🕹️ Example Gameplay

```
    __  ___      __       
   / / / (_)___ _/ /_     
  / /_/ / / __ `/ __ \    
 / __  / / /_/ / / / /    
/_/ /_/_/\__, /_/ /_/     
        /____/            
   __   ____ _      __    
  / /  / __ \ | /| / /    
 / /__/ /_/ / |/ |/ /     
/____/\____/|__/|__/      

Compare A: Instagram, a Social media platform, From United States
 _    __    
| |  / /____
| | / / ___/
| |/ (__  ) 
|___/____(_)

Against B: Cristiano Ronaldo, a Footballer, From Portugal

Who has more followers? Type 'A' or 'B': a
You're Right! Current Score: 1
```

---

## 📊 Sample Accounts in the Game

| Account | Description | Country |
|---------|-------------|---------|
| Instagram | Social media platform | United States |
| Cristiano Ronaldo | Footballer | Portugal |
| Ariana Grande | Musician | United States |
| NBA | Club Basketball Competition | United States |

---

## 🙌 Credits

Built as a Python learning project inspired by **100 Days of Code** by Dr. Angela Yu.

---

## 📄 License

This project is open source and free to use.
