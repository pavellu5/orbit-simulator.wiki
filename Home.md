## About
Orbit simulator allow you to simulate orbits and positions of space objects in solar system at specific time.
Positions of all objects are cumputed from orbital elements. Simulator loads data from external txt file which allows to add new objects (object must be orbiting the Sun).
Orbit simulator is written in matlab.
### Running simulation
![simulation gif](https://github.com/pavellu5/orbit-simulator/blob/master/simulation.gif)

## Adding new object
To add a new object just insert six orbital elements, orbit period and some aditional settings (like color and style of orbit line) to file _objectsinfo.txt_.

**Format of data in file:**  
* name
* orbital elements (all 6 on 1 line - separeted with space)
 * a(semi-major axis[AU])
 * e(excentricity[deg])
 * i(inclination[deg])
 * omega(Longitude of ascending node [deg])
 * linedOmg(Longitude of perihelion[deg])
 * l(Mean Longitude[deg])
* orbital period
* show planet on startup (1-yes;0-no)
* color of orbit line (in matlab RGB)
* style of orbit line (- or -- or : or -.)
* %%% (data of one objects endings)

**Example - Earth**  
`Earth`  
`1.00000011  0.01671022  0.00005  -11.26064  102.94719  100.46435`  
`365.2`  
`1`  
`0 0 1`  
`-`  
`%%%`  



