# Advent of Code 2019

This repository consolidates solutions for [Advent of Code 2019](https://adventofcode.com/2019) challenges, implemented in Rust.

## Project Structure

Each day's challenge is organized in its own subdirectory:

- `day_01/` - Day 1: The Tyranny of the Rocket Equation
- `day_02/` - Day 2: 1202 Program Alarm
- `day_03/` - Day 3: Crossed Wires
- `day_04/` - Day 4: Secure Container
- `day_05/` - Day 5: Sunny with a Chance of Asteroids

## Building and Running

This project uses a Cargo workspace to manage all solutions.

### Build all solutions

```bash
cargo build --release
```

### Build a specific day

```bash
cargo build --release -p advent_2019_day_01
```

### Run a specific day

```bash
cd day_01
cargo run --release
```

Or from the root:

```bash
cargo run --release -p advent_2019_day_01
```

## Requirements

- Rust 1.31.0 or later (2018 edition)