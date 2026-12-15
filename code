years = [2020, 2035, 2045]
clues = ["The artifact was still in its locked case.",
         "The cameras worked normally. Sami's repair ended at 6:00 PM.",
         "The access record shows Noor entered at 9:14 PM."]
suspects = ["layla", "sami", "noor"]
statements = ["I was abroad that night.",
              "I fixed the cameras and went home at 6:00 PM.",
              "I finished my round and left before 9:00 PM."]


def read_number(prompt):
    text = input(prompt).strip()
    if text.isdigit():
        return int(text)
    return 0


def show_menu(energy):
    print("\n--- TIME MACHINE --- Energy:", energy)
    for i in range(len(years)):
        print(f"{i + 1} - Travel to {years[i]}")
    print("4 - Interrogate a suspect")
    print("5 - View case file")
    print("6 - Make final accusation")


def interrogate():
    name = input("Suspect (layla / sami / noor): ").strip().lower()
    if name in suspects:
        print(name.upper(), "says:", statements[suspects.index(name)])
        return 1
    print("Unknown suspect.")
    return 0


def calculate_score(collected, energy, correct):
    score = len(collected) * 10 + energy * 2
    if correct:
        score += 30
    return score


def main():
    collected = []
    energy = 5
    running = True
    while running:
        show_menu(energy)
        choice = read_number("Choose an option: ")
        if choice >= 1 and choice <= 3 and energy > 0:
            clue = clues[choice - 1]
            print(f"\n[{years[choice - 1]}] {clue}")
            if clue in collected:
                print("Already in your case file.")
            else:
                collected.append(clue)
                energy -= 1
        elif choice == 4 and energy > 0:
            energy -= interrogate()
        elif choice == 5:
            print("\nCASE FILE:", len(collected), "clue(s)")
            for clue in collected:
                print("-", clue)
        elif choice == 6:
            accused = input("Who did it? ").strip().lower()
            if accused in suspects:
                correct = accused == "noor"
                if correct:
                    print("Correct! Noor is the culprit.")
                else:
                    print("Wrong accusation. The culprit was Noor.")
                print("Final score:", calculate_score(collected, energy, correct))
                running = False
            else:
                print("Unknown suspect.")
        else:
            print("Invalid option or no energy left.")


main()
