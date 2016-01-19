# Simulation & Numerics & Performance

* Initialization of probe-particle at begining of each scan line sis strange; see especially in interactive mode `appRelaxTipOne`
* There is just one optimization step per frame. This is probably inefficient ... probably put there inner loop
* `Surface` and `Tip` object are dynamical (referenced by pointer) in PhysicalSystem, while it could be easily made static ... is this considerable performance hit?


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

