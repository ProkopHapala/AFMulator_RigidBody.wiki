# Sciencetific

### Hysteresis
* **forth-and-back scan** - obtain two force (Energy) curves, jumps between these two curves can be estimated byl Arhenius law later in prosprocessing. Include effects of finite amplitude (somehow) into this prostprocesing.
* **Store total energy** - If there are no-conservative forces the potential energy cannot be estimated from integration of force, therefore consideration about hysteressi curves would would require E-z curves rahter than F-z curves.
* **Finite temperature** - instead of fire relaxation do Free-energy sampling using MD whith thermostat. 

# Simulation & Numerics & Performance

* Put Grid Forcefield inside, currently most of the computational time is spend by computation of pairwise interactions with fixed geometry of the substrate (NaCl).
* Initialization of probe-particle at begining of each scan line sis strange; see especially in interactive mode `appRelaxTipOne`
* There is just one optimization step per frame. This is probably inefficient ... probably put there inner loop
* `Surface` and `Tip` object are dynamical (referenced by pointer) in PhysicalSystem, while it could be easily made static ... is this considerable performance hit?

# User interface

### Scripting
 * make `appModeFileScript` where the scan would be directed by script in a file ... the output would be written as plain text according to this script file
 * the script can has simple proprietary commands like `changePos 1.15 3.01 4.60` but it can also use lightweight  `lua` scripting language, which would be probably even simpler to implement. See `/home/prokop/Dropbox/MyDevSW/Ccko/lua/SDLconsole_lua` in my dropbox
 * this would be setep in way to converting the program into a library ( which would be then called from python )

### Python library interface
 * `appMode` are supposed to run as indepedent applications. So they can be initialized and destroyed from simple `extern C{}` and  `ctypes` from python (including graphics window)
 * it would be good to separate graphics and interactive **GUI** from computational **core**.



# Main reorganization

### Minor
* All `class` types should start with capital letter

### Physical System
* make `PhysicalSystem` and from it inheriate `PhysicalSystemEditor`
* to `PhysicalSystem` put just core functionality
* to `PhysicalSystemEditor` put all manipulation ( like rotate system, UI etc. ) 
* some of utilities which are dependent on `UI` or `AppMode` very much move to `AppMode`

### AppMode 
* AppMode defines 1) user interface (`UI`, screens, input handling ) and 2) simulation process
* rename abstractAppMode to AppMode and define basic behaviour here
* move graphInterface functionality to AppMode with `virtual` `inputHandling()`. `inputHandling` should be different for different AppModes.
* move all from `settingProcedures.h` and `scanningProcedures.h` to specific AppMode ( e.g. scanning to `AppModeRaster` ) 
* move all `UI` procedures from `PhysicalSystem` to `AppMode`. Or make it independent ( to some MolManipulation utils )

### DataWarper
* make it as template for different types 

