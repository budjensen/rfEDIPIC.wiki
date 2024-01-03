# Data Saving

Simulation data is saved in two ways:
1. __Diagnostics:__ tables of individual parameters vs. time
2. __Snapshots:__ full-simulation reports at specified times

## Diagnostics

Diagnostics come in two classes:
1. Those collected at locations corresponding to probes specified in the file _ssc_diagnostics.dat_
2. Those related to global system parameters

and are saved in files where the first row is time in nano-seconds and the second column is the parameter.

A complete list of each diagnostic parameter and the file it is outputted in (as well as the column contents in the second and ensuing columns, if necessary), is:
1. Probe parameters
   - Electron/ion density: `dim_Ne_vst.dat`/`dim_Ni_vst.dat`
   - Plasma potential: `dim_F_vst.dat`
   - Electric field: `dim_Ex_vst.dat`
2. Global parameters
   - Energies
     - Total energy in particles: `dim_fullenergy_vst.dat` (potential + kinetic)
     - Potential energy of particles: `dim_potenergy_vst.dat` (both species / electrons / ions)
     - Kinetic energy of particles: `dim_kinenergy_vst.dat` (both species / electrons / ions)
     - Average kinetic energy of an electron: `dim_energy_1e_vst.dat` (total energy / x-directed / y-directed / z-directed)
     - Average kinetic energy of an ion: `dim_energy_1i_vst.dat` (total energy / x-directed / y-directed / z-directed)
     - Total kinetic energy of particles that struck the walls since the last diagnostic output: `dim_energy_wall_vst.dat` (both species / electrons / ions)
     - Total kinetic energy of particles that were emitted or reflected from the walls since the last diagnostic output: `dim_energy_emit_vst.dat` (both species / electrons / ions)
     - Total kinetic energy of particles lost due to collisions with neutrals since the last diagnostic output: `dim_energy_coll_vst.dat` (both species / electrons / ions)
     - Energy into plasma particles due to ~~Joule heating~~: `dim_energy_heat_vst.dat` (both species / electrons / ions)
     - ~~Violation of energy conservation~~: `dim_energy_cons_violat_vst.dat` ((Total Energy) - (Wall Losses + ~~Wall Emission~~ + Collisional Losses + ~~Joule Heating~~) - (~~Total Energy at prior time step~~)) / (Total Energy)
   - Energy Rates (aka. Power)
     - Average rate of change in total energy of particles over diagnostic collection: `dim_rate_fullenergy_vst.dat`
     - Average rate of change in potential energy of particles over diagnostic collection: `dim_potenergy_vst.dat` (both species / electrons / ions)
     - Average rate of change in kinetic energy of particles over diagnostic collection: `dim_kinenergy_vst.dat` (both species / electrons / ions)
     - Average rate of change of total kinetic energy of particles that struck the walls over the last diagnostic collection: `dim_energy_wall_vst.dat` (both species / electrons / ions)
     - Average rate of change of total kinetic energy of particles that were emitted or reflected from the walls over the last diagnostic collection: `dim_energy_emit_vst.dat` (both species / electrons / ions)
     - Average rate of change of total kinetic energy of particles lost due to collisions with neutrals over the last diagnostic collection: `dim_energy_coll_vst.dat` (both species / electrons / ions)
     - Average rate of change of energy into plasma particles due to ~~Joule heating~~ over the last diagnostic collection: `dim_energy_heat_vst.dat` (both species / electrons / ions)

## Snapshots