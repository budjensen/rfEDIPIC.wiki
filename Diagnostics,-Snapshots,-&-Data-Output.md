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
   - __Electron/ion density__: `dim_Ne_vst.dat`/`dim_Ni_vst.dat`
   - __Plasma potential__: `dim_F_vst.dat`
   - __Electric field__: `dim_Ex_vst.dat`
2. Global parameters
   - Energies
     - __Total energy__ (potential + kinetic) in particles: `dim_fullenergy_vst.dat`
     - __Potential energy__ of particles: `dim_potenergy_vst.dat` _(both / elec / ion)_
     - __Kinetic energy__ of particles: `dim_kinenergy_vst.dat` _(both / elec / ion)_
     - __Average kinetic energy__ of an electron/ion: `dim_energy_1e_vst.dat`/`dim_energy_1i_vst.dat` _(total / x-directed / y-directed / z-directed)_
     - Total __kinetic energy of particles that struck the walls__ since the last diagnostic output: `dim_energy_wall_vst.dat` _(both / elec / ions)_
     - Total __kinetic energy of particles that were emitted or reflected from the walls__ since the last diagnostic output: `dim_energy_emit_vst.dat` _(both species / elec / ion)_
     - Total __kinetic energy of particles lost due to collisions with neutrals__ since the last diagnostic output: `dim_energy_coll_vst.dat` _(both / elec / ion)_
     - Energy into plasma particles due to __~~Joule heating~~__: `dim_energy_heat_vst.dat` _(both / elec / ion)_
     - ~~Violation of __energy conservation__~~: `dim_energy_cons_violat_vst.dat` _((Total Energy) - (Wall Losses + ~~Wall Emission~~ + Collisional Losses + ~~Joule Heating~~) - (~~Total Energy at prior timestep~~)) / (Total Energy)_
   - Energy Rates (aka. Power)
     - Average __rate of change in total energy__ of particles over diagnostic collection: `dim_rate_fullenergy_vst.dat`
     - Average __rate of change in potential energy__ of particles over diagnostic collection: `dim_rate_potenergy_vst.dat` _(both / elec / ion)_
     - Average __rate of change in kinetic energy__ of particles over diagnostic collection: `dim_rate_kinenergy_vst.dat` _(both / elec / ion)_
     - Average __rate of change of total kinetic energy of particles that struck the walls__ over the last diagnostic collection: `dim_rate_energy_wall_vst.dat` _(both / elec / ion)_
     - Average __rate of change of total kinetic energy of particles that were emitted or reflected from the walls__ over the last diagnostic collection: `dim_rate_energy_emit_vst.dat` _(both / elec / ion)_
     - Average __rate of change of total kinetic energy of particles lost due to collisions with neutrals__ over the last diagnostic collection: `dim_rate_energy_coll_vst.dat` _(both / elec / ion)_
     - Average __rate of change of energy into plasma particles due to ~~Joule heating~~__ over the last diagnostic collection: `dim_rate_energy_heat_vst.dat` _(both species / elec / ion)_
   - Perpendicular flow (average over all particles aka. the full volume)
     - Average __electron flow velocity__ in the y/z direction for the preceding timestep: `dim_vy_e_vst.dat`/`dim_vz_e_vst.dat`
     - Average __current density__ in the y/z direction for the preceding timestep: `dim_jy_vst.dat`/`dim_jy_vst.dat`
   - Collision Frequency (average over the full volume)
     - __Electron-neutral collision frequency__ over the last diagnostic collection: `dim_fen_collisions_vst.dat` _(el / exct-1 / exct-2 / ioniz / turbulence)_
     - __Ion-neutral collision frequency__ over the last diagnostic collection: `dim_fin_collisions_vst.dat` _(el / ch-x / turbulence)_
   - Wall Interactions
     - Number of __particles that interact with the left wall__ over diagnostic collection: `dim_n_leftwall_vst.dat` _(rate elec impact / rate ion impact / rate elec emit / rate ion emit / rate elec emit via iSEE / surface charge / E field at wall / potential at the wall / current in ext circuit from current continuity at left wall / current in external circuit from Ohm's law)_
     - Number of __particles that interact with the right wall__ over diagnostic collection: `dim_n_rightwall_vst.dat` _(rate elec impact / rate ion impact / rate elec emit / rate ion emit / rate elec emit via iSEE / surface charge / E field at wall / potential at the wall / current in ext circuit from current continuity at right wall / current in external circuit from Ohm's law)_
     - __Average energy of particles that impact the left wall__ over diagnostic collection: `dim_avgenergy_leftwall_vst.dat` _(elec / ion)_
     - __Average energy of particles that impact the right wall__ over diagnostic collection: `dim_avgenergy_rightwall_vst.dat` _(elec / ion)_
     - __Average energy of particles that are emitted from the left wall__ over diagnostic collection: `dim_avgenergy_leftemit_vst.dat` _(elec from non-iSEE / ion / elec from iSEE)_
     - __Average energy of particles that are emitted from the right wall__ over diagnostic collection: `dim_avgenergy_rightemit_vst.dat` _(elec from non-iSEE / ion / elec from iSEE)_
     - __Emission coefficient from the left wall__: `dim_gamma_left_vst.dat` _(elec / ion / elec elast reflection / elec inelastic reflection / elec SEE)_
     - __Emission coefficient from the right wall__: `dim_gamma_right_vst.dat` _(elec / ion / elec elast reflection / elec inelastic reflection / elec induced SEE)_
     - __Number of and source of electrons that hit the left wall__: `dim_n_leftwall_comp_vst.dat` _(from right wall, ~~after collision~~, untracked)_ 
     - __Number of and source of electrons that hit the right wall__: `dim_n_rightwall_comp_vst.dat` _(from left wall, ~~after collision~~, untracked)_ 
     - __Average energy of and source of electrons that hit the left wall__: `dim_avgenergy_leftwall_comp_vst.dat` _(from the right, ~~after collision~~, untracked)_
     - __Average energy of and source of electrons that hit the right wall__: `dim_avgenergy_rightwall_comp_vst.dat` _(from the left, ~~after collision~~, untracked)_
     - __Emission coefficient and source of electrons that hit the left wall__: `dim_gamma_left_comp_vst.dat` _(from the right, ~~after collision~~, untracked)_
     - __Emission coefficient and source of electrons that hit the right wall__: `dim_gamma_right_comp_vst.dat` _(from the left, ~~after collision~~, untracked)_

<ins>Important Note</ins>: A ~~strikethrough~~ in the above list indicates that something about this diagnostic may not be properly implemented.

## Snapshots