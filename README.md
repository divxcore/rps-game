# rps-game
import random
user_wins = 0
computer_wins = 0
list = [ "rock" , "paper" , "scissor" ]
while True:
    user_input = input("type Rock, paper, scissors or press Q to quit\n").lower()
    if user_input == "q" :
        break
    if user_input not in list :
        continue
    random_number = random.randint(0,2)
    computer_choice = list[random_number]
    print("Computer chose " , computer_choice + ".")
  # 0 = rock, 1 = paper, 2 = scissor
    if user_input == "rock"  and computer_choice == "scissor" :
      user_wins += 1
    elif user_input == "paper" and computer_choice == "rock" :
      user_wins += 1
    elif user_input == "scissor" and computer_choice == "paper" :
      user_wins += 1
    else:
      print("you lost!")
      computer_wins += 1
print("you win " , user_wins , "times")
print("computer win " , computer_wins , "times")
print("GOODBYE!")








