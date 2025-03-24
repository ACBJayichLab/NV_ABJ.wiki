# Units
When possible for abstract functions and definitions keep all units in base SI units. This is to enforce a basic expectation where if I switch between devices or systems we know what units to use. This is further emphasized for the use of variables followed by their unit. This just makes sure we know for sure what unit we are working with. This is a little clunky looking at first but it helps iron out issues overall

`variable_unit;frequency_hz;temperature_k;omega_rad_per_s`

- Frequency = Hertz (hz)
- Angular Velocity = radians per second (rad_per_s)
- Distance = Meter (m)
- Time = Seconds (s)
- Mass = Kilograms (kg)
- Temperature = Kelvin (k)
- Current = Amps (a)
- Voltage = Volts (v)
- Luminous Intensity = Candella (cd)
- Chemical Amount = Mole (mol)
- Fluid amount = Liter (l)

# Labeling 
This is so we can be able to tell what we are dealing with immediately and have some expectation on what should happen 
- Classes are labeled with `PascalCase` where the start of a new word is capitalized and there is no space 
- Variables, files, and functions are labeled using `snake_case` where everything is lower case and spaces are denoted by underscores 
