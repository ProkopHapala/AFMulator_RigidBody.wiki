

# Main reorganization

### Minor
* All `class` types should start with capital letter

### AppMode 
* AppMode defines 1) user interface (`UI`, screens, input handling ) and 2) simulation process
* rename abstractAppMode to AppMode and define basic behaviour here
* move graphInterface functionality to AppMode with `virtual` `inputHandling()`. `inputHandling` should be different for different AppModes.
* move all from `settingProcedures.h` and `scanningProcedures.h` to specific AppMode ( e.g. scanning to `AppModeRaster` ) 
* move all `UI` procedures from `PhysicalSystem` to `AppMode`. Or make it independent ( to some MolManipulation utils )

### DataWarper
* make it as template for different types 

