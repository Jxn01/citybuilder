<div align="center">

<img src="src/main/resources/textures/city.png" alt="City Builder" width="420" />

# City Builder

**A real-time, tycoon-style city-building simulator built from scratch in Java.**

Design the zones, lay the roads, balance the budget, keep your citizens happy —
and survive the occasional disaster as a mayor with sweeping powers.

[![Build](https://github.com/jxn01/citybuilder/actions/workflows/ci.yml/badge.svg)](https://github.com/jxn01/citybuilder/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-8.14-02303A?logo=gradle&logoColor=white)
![Tests](https://img.shields.io/badge/tests-86%20passing-success)
![License](https://img.shields.io/badge/license-MIT-blue)

</div>

---

## Overview

City Builder is a single-player, [SimCity](https://en.wikipedia.org/wiki/SimCity)-inspired
simulation game. You are handed a square plot of land and a starting budget, and your job
is to grow it into a thriving city. Citizens move in and build on the zones you designate,
you connect everything with roads and service buildings, and you fund it all through local
taxes. Time flows in real time (much faster than reality) and can be paused or accelerated
through three speeds.

The project was built by **Team CodeMonkeys** as a group assignment for the *Software
Technology* course at **ELTE Eötvös Loránd University** (Spring 2023). It is a desktop
application written in pure Java with a hand-built Swing rendering layer — no game engine.

> **Note:** the in-game UI is in Hungarian, as the project was developed for a Hungarian
> university course.

## Screenshots

| Main menu | In-game |
| :---: | :---: |
| ![Main menu](docs/screenshots/main-menu.png) | ![Gameplay](docs/screenshots/gameplay.png) |

## Features

- **Three zone types** — residential, service (commercial), and industrial. Citizens
  automatically construct and populate buildings on the zones you place.
- **Road network & pathfinding** — buildings must be connected by roads; the simulation
  finds shortest paths and detects disconnected parts of the map.
- **Service buildings** — police stations, fire departments, stadiums, and forests, each
  with a range of influence that affects nearby citizens' satisfaction and safety.
- **Citizens with moods** — every resident reacts to dozens of positive and negative
  effects (nearby parks, unemployment, long commutes, industrial pollution, fires, a poor
  city budget) that combine into an overall satisfaction score.
- **Economy & taxation** — earn revenue through adjustable tax rates, pay maintenance
  costs, and manage a budget that can go bankrupt if mismanaged.
- **Pension system** — citizens age, retire, and draw a pension funded by the city.
- **Building upgrades** — grow settlements from *Town* to *City* to *Metropolis*.
- **Disasters** — survive a financial crisis, a COVID outbreak, or a firestorm. Fires
  spread between flammable buildings and must be extinguished before they ruin the city.
- **Time control** — pause and three simulation speeds, with an in-game clock (year /
  month / day).
- **Save & load** — full game state is serialized to and from JSON.

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Java 17 |
| Build tool | Gradle (wrapper included, 8.14) |
| UI / rendering | Java Swing (custom-drawn) |
| Serialization | Jackson (JSON) |
| Utilities | Google Guava, Java Faker |
| Testing | JUnit 5 |
| Coverage | JaCoCo |

## Architecture

The codebase follows a clean **Model–View–Controller** separation:

```
src/main/java
├── Main.java                 # entry point
├── model/                    # game state: buildings, fields, people, enums
│   ├── buildings/            # building hierarchy (generated vs. player-built)
│   ├── field/                # the grid of map tiles
│   └── enums/                # Zone, Effect, UpgradeLevel, …
├── view/                     # Swing GUI: menus, in-game HUD, custom widgets
│   ├── components/           # window, panel, custom controls
│   └── gui/                  # main menu and in-game screens
├── controller/              # game loop, simulation, catastrophes, save/load
└── util/                    # serializers, resource loading, logging
```

The class diagrams below show the building/model hierarchy and the controller layer
(simulation, catastrophes, and the save/speed managers):

| Model | Controller |
| :---: | :---: |
| [![Model class diagram](docs/model-class-diagram.png)](docs/model-class-diagram.png) | [![Controller class diagram](docs/controller-class-diagram.png)](docs/controller-class-diagram.png) |

## Getting started

### Prerequisites

- JDK 17 or newer
- No separate Gradle install needed — the project ships with the Gradle wrapper

### Build and run

```bash
# clone the repository
git clone https://github.com/jxn01/citybuilder.git
cd citybuilder

# run the game
./gradlew run          # on Windows: gradlew.bat run
```

To produce a distributable package:

```bash
./gradlew installDist          # build/install/citybuilder/bin/citybuilder
# or a zip/tar archive:
./gradlew distZip
```

### Tests

```bash
./gradlew test                 # runs the JUnit 5 suite (86 tests)
./gradlew jacocoTestReport     # coverage report -> build/jacocoHtml/index.html
```

## Project status

This is a completed university project, preserved here as a portfolio piece. It is not
under active development, but the build, tests, and game are fully functional.

## Team

Built by **Team CodeMonkeys**:

| Member | Role |
| --- | --- |
| [**Oláh Norbert**](https://github.com/jxn01) | Project lead — game model, building system, GUI, catastrophes |
| **Bora Miklós Bence** | Controller interfaces, catastrophe & simulation logic |
| **Zsákai Bálint** | GUI screens and in-game menus |
| **Laposa Péter János** | GUI and gameplay features |

With thanks to **Szendrei Rudolf** for supervising the course.

## License

Released under the [MIT License](LICENSE).
