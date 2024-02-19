# Data Saving

Simulation data is saved in two ways:
1. __Diagnostics:__ tables of individual parameters vs. time
2. __Snapshots:__ full-simulation reports at specified times

## Diagnostics

Diagnostics come in two classes:
1. Those collected at locations corresponding to probes specified in the file _ssc_diagnostics.dat_
2. Those related to global system parameters

and are saved in files where the first row is time in nano-seconds and the second column is the indicated parameter. If probes are requested, a list of the actual probe locations is given in the file _\_probelocs.dat_.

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

Snapshots save data in two ways:
1. Spatial data written into a _\_####\_all_vsx.dat_ file. Spatial data is saved at each plasma node, or cell boundary
2. Distribution functions over velocity or energy

All snapshot data is saved in files with a naming convention _\_####\_<data_type>.dat_ where _####_ is the snapshot number (ranging from 1 to 9999) and _<data_type>_ is the file name. The actual snapshot times are printed to the file _\_snapmoments.dat_.

A complete list of all parameters saved in snapshots and the file it is outputted in (as well as the column contents in the first and ensuing columns, if necessary), is:
1. In the `_####_all_vsx.dat` file:
   - col 1: __X-coordinate__ of the plasma node [m]
   - col 2: Instantaneous __electrostatic potential__ [V]
   - col 3: Instantaneous __X-electric field__ [V]
   - col 4: Instantaneous __electron number density__ [m^-3]
   - col 5: Instantaneous __ion number density__ [m^-3]
   - col 6: __X-electric current density__ averaged over the diagnostic step [A/m^2]
   - col 7: __Y-electric current density__ averaged over diagnostic collection [A/m^2]
   - col 8: __Z-electric current density__ averaged over diagnostic collection [A/m^2]
   - col 9: __X-velocity of electrons__ averaged over diagnostic collection [m/s]
   - col 10: __Y-velocity of electrons__ averaged over diagnostic collection [m/s]
   - col 11: __Z-velocity of electrons__ averaged over diagnostic collection [m/s]
   - col 12: __X-energy of electrons__ averaged over diagnostic collection [eV]
   - col 13: __Y-energy of electrons__ averaged over diagnostic collection [eV]
   - col 14: __Z-energy of electrons__ averaged over diagnostic collection [eV]
   - col 15: __X-velocity of ions__ averaged over diagnostic collection [m/s]
   - col 16: __Y-velocity of ions__ averaged over diagnostic collection [m/s]
   - col 17: __Z-velocity of ions__ averaged over diagnostic collection [m/s]
   - col 18: __X-energy of ions__ averaged over diagnostic collection [eV]
   - col 19: __Y-energy of ions__ averaged over diagnostic collection [eV]
   - col 20: __Z-energy of ions__ averaged over diagnostic collection [eV]
   - col 21: Instantaneous __BX-magnetic field__ [Gauss]
   - col 22: Instantaneous __BY-magnetic field__ [Gauss]
   - col 23: __Volume ionization rate__ averaged over the diagnostic step
   - col 24: __Integral of volume ionization rate__ averaged over the diagnostic step
   - col 25: __Ion flux__ averaged over the diagnostic step
   - col 26: __Electron flux__ averaged over the diagnostic step
   - col 27: __Gas heating rate due to elastic collisions w. electrons__ averaged over the diagnostic step [W/cm3]
   - col 28: __Gas heating rate due to collisions w. ions__ averaged over the diagnostic step [W/cm3]
   - col 29: __Charge density at the left wall__ (x = 0) [Normalized Units]
   - col 30: __Displacement current__ [A/m^2]
2. Distribution Functions
   - Energy distribution functions [eV]
     - Instantaneous __electron distribution in energy__: `_####_eedf.dat` _(midpoint of energy bin, number of elec)_
     - Instantaneous __ion distribution in energy__: `_####_iedf.dat` _(midpoint of energy bin, number of ion)_
     - Distribution of __ions impacting the left wall__ since the prior snapshot (or simulation start time): `_####_ilwedf.dat` _(midpoint of energy bin, number of ion)_
     - Distribution of __ions impacting the right wall__ since the prior snapshot (or simulation start time): `_####_irwedf.dat` _(midpoint of energy bin, number of ion)_
   - Velocity distribution functions [V_th_e]
     - Instantaneous __electron distribution in X-velocity__: `_####_evxdf.dat` _(midpoint of velocity bin, number of elec, number of elec from the left wall, number of elec from the right wall)_
     - Instantaneous __ion distribution in X-velocity__: `_####_ivxdf.dat` _(midpoint of velocity bin, number of ion)_
     - Instantaneous __electron distribution in Y-velocity__: `_####_eyxdf.dat` _(midpoint of velocity bin, number of elec, number of elec from the left wall, number of elec from the right wall)_
     - Instantaneous __electron distribution in Z-velocity__: `_####_evzdf.dat` _(midpoint of velocity bin, number of elec, number of elec from the left wall, number of elec from the right wall)_