Welcome to the CS690-FinalProject wiki!
# Project Scenario
A Day in the Life of Lily

## Morning

Lily starts her day by opening the fridge. There’s a carton of eggs, a block of cheese, and some leftover veggies. “I think I can make an omelet,” she mutters, mentally crossing breakfast off her list.

As she eats, she realizes she forgot to plan for lunch and dinner. “I’ll figure it out later,” she says, already running behind schedule.

## Late Morning

At work, Lily chats with her colleague Ben, who mentions his weekly meal prep routine. “I plan all my meals on Sunday,” Ben says. “It saves time and helps me stick to my budget.”

Lily nods, thinking it sounds like a good idea, but she knows she doesn’t have the patience to plan an entire week in advance. “I just need something simple for a day or two at a time,” she thinks. 

## Lunch

Lily decides to grab takeout for lunch, even though she promised herself she’d eat more home-cooked meals. “I wish I knew what to cook ahead of time,” she mutters while waiting in line.

## Afternoon

On her way home, Lily stops by the grocery store. Without a list, she grabs a few random items: chicken, pasta, and some canned soup. “This should work for something,” she thinks, but she isn’t sure if it will cover the meals she has in mind.

## Evening

Back home, Lily stares at the random groceries she bought. She flips through a cookbook but doesn’t find anything that matches the ingredients she has on hand. Frustrated, she throws together a basic pasta dish and vows to get more organized someday.


# Business Requirement
Create software to assist in meal prepping and keep track of ingredients in her kitchen, to save time and keep to her plan of eating more home-cooked meals.

# Use Cases
There is one actor in this system, the person planning and cooking meals, Lily.
* UC1: Track ingredients currently in possession
   * [FR1: Persistent storage of ingredients and amounts](https://github.com/georgehyde-dot/CS690-FinalProject/issues/1)
   * [FR2: User can add ingredients and amounts through command line](https://github.com/georgehyde-dot/CS690-FinalProject/issues/2)
   * [FR3: User can remove ingredients](https://github.com/georgehyde-dot/CS690-FinalProject/issues/3)
   * [FR4: User can list ingredients](https://github.com/georgehyde-dot/CS690-FinalProject/issues/4)
   * [FR12: Ingredients can be listed in categories of food](https://github.com/georgehyde-dot/CS690-FinalProject/issues/9)
   * [NFR1: Ingredients and their amounts are easy to read and understand](https://github.com/georgehyde-dot/CS690-FinalProject/issues/14)
* UC2: Track recipes, and required ingredients
   * [FR5: User can list all recipes](https://github.com/georgehyde-dot/CS690-FinalProject/issues/5)
   * [FR6: User can list ingredients in a recipe](https://github.com/georgehyde-dot/CS690-FinalProject/issues/6)
   * [FR7: User can add recipes](https://github.com/georgehyde-dot/CS690-FinalProject/issues/7)
   * [FR13: User can update recipes/add notes](https://github.com/georgehyde-dot/CS690-FinalProject/issues/8)
   * [NFR2: Ingredients for recipes are clearly seen compared to what the user has in their kitchen](https://github.com/georgehyde-dot/CS690-FinalProject/issues/15)
* UC3: Update shopping list from required ingredients
   * [FR8: User can add ingredients and amount to shopping list](https://github.com/georgehyde-dot/CS690-FinalProject/issues/10)
   * [FR9: User can remove ingredients from shopping list](https://github.com/georgehyde-dot/CS690-FinalProject/issues/11)
   * [FR10: User can add all ingredients to shopping list for a given recipe](https://github.com/georgehyde-dot/CS690-FinalProject/issues/12)
   * [FR11: User can remove ingredients](https://github.com/georgehyde-dot/CS690-FinalProject/issues/13)
   * [FR14: User can check off items as they are purchased, moving them to the ingredients in possession list](https://github.com/georgehyde-dot/CS690-FinalProject/issues/18)
   * [NFR3: Shopping list clearly shows what has been purchased](https://github.com/georgehyde-dot/CS690-FinalProject/issues/16)
   * [NFR4: Shopping list is easily reusable week to week](https://github.com/georgehyde-dot/CS690-FinalProject/issues/17)

# Constraints
* Use .NET 8
* Use the console as the user interface


