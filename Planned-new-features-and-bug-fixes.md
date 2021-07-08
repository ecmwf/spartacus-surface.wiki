* Allow for layers without buildings. In the current code version it is not possible to have layers without buildings. This would be necessary to deal with vegetation higher than the buildings.

* Merge CALC_MONOCHROMATIC_EMISSION and CALC_SIMPLE_SPECTRUM_LW. Two routine calls are needed for the calculation of the Planck functions in the current version.

* Include scattering and absorption by the air in the canopy. Scattering and absorption by the air in the canopy should be included, especially for the terrestrial infrared calculations, or situations with urban fog or very high air pollution.

* Support for implicit solvers. Currently, the radiative exchanges can only be calculated based on the skin surface temperatures at the beginning of the time step. It might be possible to include an option for implicit solvers, thus re-calculating the radiative exchanges at the end of the time step.

* Fix simulation for solar zenith angle of 0 (and check 90 degrees), and with all albedos being 1.0.

* Fix urban solar solver for case when vegetation region has zero area and extinction of that region is zero - currently this leads to trying to solve matrix with a zero on the diagonal. Currently the empty-layer test case specifies missing value for veg extinction, whereas the problem arises when it is exactly zero.

* Add and verify test case for trees filling non-building area, to match TEB assumption (Ltree = Lwall, Dtree = 4*frac_tree / Ltree = 4*frac_tree / Lwall)

* Fix calculation of vegetation fraction in case when vegetation fills the street

* Wall absorption far too low in case of vegetation filling street, diffuse-only incoming, even when vegetation extinction is very small

## Completed

* Solve numerical precision issue that leads to the crashes with the message ‘the building fraction must not increase with height’.
At the moment the building fraction needs to be decreased by the machine epsilon per higher layer to avoid these crashes. *Arbitrary building overhangs are permitted, in which case the overlap rules are adjusted to ensure that no energy passes into the base of the overhanging layer.*

* Add a diagnostic for radiation incident on a vertical surface taking into account the full angular distribution of radiation (i.e. all the SPARTACUS-Surface streams) projected on the upright human body. The solar and terrestrial radiation incident on a vertical surface is useful for impact analysis, e.g. the calculation of the mean radiant temperature or building energy simulations. Ideally, a vertical profile on the Spartacus-Surface layers could be provided, the highest priority is the ground level for mean radiant temperature. *This is now provided at the ground in ground_flux_vertical_...; the profile ought to be possible to be computed from wall_flux_in_... divided by wall area in each layer.*

* Diagnostic of shaded fraction of surfaces. Add a diagnostic of the fraction of shaded ground, walls, roofs. *Now reported in the _shaded_fraction variables, including for vegetation*