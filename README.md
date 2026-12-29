
import random

CHOICES = ("rock", "paper", "scissors")
WIN_RULES = {
    "rock": "scissors",
    "paper": "rock",
    "scissors": "paper",
}

def play_round(player_choice):
    computer_choice = random.choice(CHOICES)
    if player_choice == computer_choice:
        return computer_choice, "tie"
    if WIN_RULES[player_choice] == computer_choice:
        return computer_choice, "win"
    return computer_choice, "lose"

def main():
    wins = losses = ties = 0
    print("Rock, Paper, Scissors! (type 'r', 'p', 's' or the full word; 'q' to quit)")
    aliases = {"r": "rock", "p": "paper", "s": "scissors"}

    while True:
        raw = input("\nYour move: ").strip().lower()
        if raw in {"q", "quit", "exit"}:
            break

        player = aliases.get(raw, raw)
        if player not in CHOICES:
            print("Invalid choice. Enter rock, paper, scissors (or r/p/s).")
            continue

        computer, result = play_round(player)
        print(f"You chose {player} | Computer chose {computer}")

        if result == "win":
            wins += 1
            print("You win!")
        elif result == "lose":
            losses += 1
            print("You lose!")
        else:
            ties += 1
            print("It's a tie!")

        print(f"Score -> Wins: {wins} | Losses: {losses} | Ties: {ties}")

    print(f"\nFinal Score -> Wins: {wins} | Losses: {losses} | Ties: {ties}")

if __name__ == "__main__":
    main()