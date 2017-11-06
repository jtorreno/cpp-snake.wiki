An implementation attempted and some lessons learned. Namely:

- PRNG is hard. Assuming `std::random_device` is poorly implemented on the target platform is a safe bet.
- `switch` case [fallthrough](http://eel.is/c++draft/stmt.select#stmt.switch-6) is a thing.
- a loop. Order matters in

![glitch](https://user-images.githubusercontent.com/26806922/32431217-9a0bfd38-c2a0-11e7-8eba-7099f81e0d9e.gif)

