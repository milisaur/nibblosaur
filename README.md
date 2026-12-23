# Nibblosaur

**A tiny dinosaur with big feelings.**

Nibblosaur is an open-source virtual pet and time-tracking project written in Java.

Meet Heinrich, your very own little dinosaur. Feed him, play with him, help him rest, and discover how his mood changes throughout the day.

Nibblosaur aims to combine everyday activities and time tracking with a gentle, rewarding virtual pet experience.

## Features

- Interactive terminal-based gameplay
- Experimental JavaFX desktop interface
- Animated dinosaur sprites
- Feed, play, and sleep actions
- Three needs: satiety, happiness, and energy
- Dynamic moods based on Heinrich's needs
- Randomized mood reactions
- Experimental ASCII terminal animations

## Project Structure

Nibblosaur uses a Maven multi-module architecture.

| Module               | Responsibility                 |
| -------------------- | ------------------------------ |
| `nibblosaur-core`    | Shared domain logic and models |
| `nibblosaur-cli`     | Command-line interface         |
| `nibblosaur-desktop` | JavaFX desktop interface       |

The core module is independent of any user interface.

## Getting Started

### Requirements

- Java Development Kit (JDK) 25
- Apache Maven
- Native JavaFX runtime dependencies for the desktop interface

### Installation

Clone the repository:

```bash
git clone https://github.com/milisaur/nibblosaur.git
cd nibblosaur
```

### Nix Development Environment

On systems with Nix and flakes enabled, enter the development shell:

```bash
nix develop
```

The development shell provides Java, Maven, and the native libraries required by JavaFX.

### Build

```bash
mvn clean install
```

### Run the CLI

On Linux and macOS:

```bash
java -cp "nibblosaur-cli/target/classes:nibblosaur-core/target/classes" de.milisaur.nibblosaur.cli.Main
```

### Run the Desktop Interface

```bash
mvn -pl nibblosaur-desktop javafx:run
```

On NixOS, run this command inside the development shell.

## Roadmap

- [x] Basic virtual pet mechanics
- [x] Interactive terminal interface
- [x] Experimental desktop interface
- [x] Multi-module architecture
- [ ] Timer and stopwatch
- [ ] Tag-based time tracking
- [ ] Persistent session storage
- [ ] CSV import and export
- [ ] Activity-based rewards
- [ ] Environment customization

## Design Philosophy

Nibblosaur is designed to encourage rather than punish.

Tracking time should feel rewarding without creating unnecessary pressure. Interrupted sessions and missed activities should not result in punishment.

## Development

Nibblosaur is an experimental learning project focused on Java, object-oriented programming, software architecture, and game development.

See the [Game Design Document](docs/GDD.md) for further information.

## Project Status

**Early development — v0.1.0-SNAPSHOT**

The current development focus is the time-tracking foundation. Further desktop and graphical development is temporarily on hold.

## License

MIT License. See [LICENSE](LICENSE).

## Author

Developed by **[milisaur](https://milisaur.dev)**.
