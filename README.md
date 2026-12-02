# ⚔️ Pokémon Console Game · Java

A turn-based Pokémon-style RPG that runs in the terminal, written in **Java** as a team project during the
1st year of my **DAM** degree.

> **Team project:** built by a team of 3 classmates, all of us working across every part of the game.

## Features

- **Main menu** to move through the adventure: next trainer, gym challenge, backpack, team, shop and saved data
- **Turn-based battles** against trainers, with attacks, experience and rewards
- **Gym challenge** with several gym trainers to beat in a row to win the badge
- **Backpack and shop** to buy and use items with the in-game currency
- **Save and load** the game state to a text file

## What we practised

- **Object-oriented programming**: classes for `Pokemon`, `Ataque`, `Combate`, `Gym`, `EntrenadorGym`, `Mochila`
- Game loop and menus with console input
- **File I/O** with `FileReader` / `FileWriter`
- Project structure with **Maven** (Java 17)

## Run it

```bash
mvn compile
mvn exec:java -Dexec.mainClass="pokemon.proyecto.Main"
```
Or open the project in IntelliJ / NetBeans / VS Code and run `Main.java`.

---

*Fan-made student project for learning purposes. Pokémon is a trademark of Nintendo, Game Freak and The Pokémon Company.*
