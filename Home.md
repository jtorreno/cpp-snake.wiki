An implementation attempted and some lessons learned. Namely:

- PRNG is hard. Assuming `std::random_device` is poorly implemented on the target platform is a safe bet.
- `switch` case [fallthrough](http://eel.is/c++draft/stmt.select#stmt.switch-6) is a thing.
- a loop. Order matters in

![glitch](https://cdn.discordapp.com/attachments/376820775862403073/376932045324288001/lol.gif)

