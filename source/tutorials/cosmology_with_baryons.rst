Cosmology with baryons
======================

Preamble
--------

This tutorial follows the :doc:`/tutorials/cosmology_simulation` tutorial. If you have not done it yet, start there !

Initial conditions and hydro run
--------------------------------

In this tutorial, we will continue where we left off with the DM-only cosmological run and add baryons. First, let's re-generate our initial conditions, this time with baryons.

The MUSIC configuration file (:download:`music_hydro.conf <ini_files/music_hydro.conf>`) is the same as the previous one, except now we have :math:`\Omega_\mathrm{b}=0.049`.

.. code-block:: bash

  $MUSICPATH/MUSIC music_hydro.conf

We also need to adapt Dyablo's configuration file to solve for hydrodynamics, see the file :download:`cosmo_hydro.ini <ini_files/cosmo_hydro.ini>` for the full configuration. The main changes are the following:

.. code-block:: ini

  [run]
  …
  tend =0.5   ; We stop the run at a=0.5 to limit runtime, but there's no hard limit!

  [cosmology]
  …
  ; Use smaller steps in expansion factor to prevent
  ; violent adiabiatic cooling in voids
  da = 1.01

  [dt]
  …
  ; The timestep is now controlled by the hydro CFL condition as well
  dt_kernel=Compute_dt_hydro,Compute_dt_particle_velocity,Compute_dt_cosmology

  [hydro]
  gamma0=1.666               ; Adiabatic index (5/3)
  update=HydroUpdate_RK2     ; We use a 2nd order in time and space solver for the hydrodynamics
  use_dual_energy=true       ; Because of the high kinetic energy, we use a dual energy formalism to avoid having negative pressures
  dual_energy_threshold=0.5  ; We put a high threshold on the switch to entropy to make sure we don't have problems

  [output]
  …
  ; We write relevant hydrodynamical variables (density, momenta, energy and entropy)
  write_variables      = rho,rho_S,rho_vx,rho_vy,rho_vz,e_tot,level

Once you have your initial conditions and a correct ``.ini`` file, start the simulation as for the DM-only run.

First inspection
----------------

First, let's load our new dataset into `yt`.

.. code-block:: python

  filename = "cosmo_iter0000613.h5"
  ds = yt.load(
    filename,
    units_override=dict(time_unit=(1, "Gyr"), length_unit=(1, "Mpc"), mass_unit=(1, "mp/m**3 * Mpc**3")),
  )

Density, entropy, momenta are automatically detected and should inherit the right unit, allowing us
to visualize the density field and the grid structure around it

.. code-block:: python

  p = yt.SlicePlot(ds, "x", ("gas", "density"), center="max", width=(20, "Mpc"))
  p.annotate_cell_edges(line_width=1e-5)
  p.save("hydro_density_around_max.png")

.. figure :: ../figs/hydro_density_around_max.png
  :align: center

Let's run a halo finder to locate the largest object

.. code-block:: python

  def _ind(data):
    return np.arange(len(data["nbody", "particle_ones"]))

  ds.add_field(("all", "particle_index"), function=_ind, units="", sampling_type="particle")

  hc = HaloCatalog(data_ds=ds, finder_method='fof', output_dir='./')
  hc.create()

  catalogue_path = os.path.join(filename[:-3], filename[:-3]+".0.h5")
  hds = yt.load(catalogue_path)
  hc = HaloCatalog(data_ds=ds,halos_ds=hds)

  # This is slightly confusing, but here a "particle" is one halo
  ind = hds.r["halos", "particle_mass"].argmax()
  Mvir = hds.r["halos", "particle_mass"][ind]
  hpos = hds.r["halos", "particle_position"][ind]
  Rvir = hds.r["halos", "virial_radius"][ind]

  print(f"{Mvir.to('Msun')=}")
  print(f"{Rvir.to('kpc')=}")

.. code-block::

  Mvir.to('Msun')=unyt_quantity(6.53371686e+14, 'Msun')
  Rvir.to('kpc')=unyt_quantity(2953.96689232, 'kpc')

Now we can have a look at our cluster in density and temperature

.. code-block:: python

  sp = ds.sphere(hpos, 4 * Rvir)
  p = yt.SlicePlot(
    ds,
    "x",
    [("gas", "density"), ("gas", "temperature_over_mu")],
    center=sp.center,
    width=(4, Rvir),
    data_source=sp
  )
  p.set_unit(("gas", "temperature_over_mu"), "K")
  p.set_zlim(("gas", "temperature_over_mu"), 1e2, 1e8)
  p.save()

.. figure :: ../figs/tuto_cosmo_hydro_density.png
  :align: center

.. figure :: ../figs/tuto_cosmo_hydro_temperature.png
  :align: center

Thermal Sunyaev-Zeldovich effect and X-ray emission
---------------------------------------------------

Finally, let's have a look at the Sunyaev-Zeldovich effect and the X-ray emission from the cluster.
Here, we don't aim for top-notch modeling but instead to showcase the capabilities of Dyablo.
For the sake of simplicity, we'll assume that the electron pressure is equal to the gas pressure of to
ratio of the mean molecular weight to the mean molecular weight per electron,
and we'll assume the mean molecular weight to be :math:`\mu = 0.58` and the mean molecular weight per electron to be :math:`\mu_\mathrm{e} = 1.17`. This is a reasonable approximation for a fully ionized plasma with primordial composition.

The tSZ effect then reads, with :math:`\sigma_\mathrm{T}` the Thomson cross-section, :math:`P` is the hydrodynamic pressure, :math:`m_\mathrm{e}` is the electron mass and :math:`c` is the speed of light:

.. math::

  y = \frac{\sigma_\mathrm{T} P_\mathrm{e}}{m_\mathrm{e} c^2} \approx \frac{\sigma_\mathrm{T} P\mu/\mu_\mathrm{e}}{m_\mathrm{e} c^2}

Second, let's model X-ray emission coming solely from free-free (Bremsstrahlung) emission. The emissivity is given by

.. math::

  \epsilon_\mathrm{ff} = 1.4 \times 10^{-27} T^{1/2} n_\mathrm{e} n_\mathrm{H},

where :math:`n_\mathrm{e}` is the electron density and :math:`n_\mathrm{H}` is the hydrogen density.
We can create those as new derived fields in our dataset

.. code-block:: python

  kB = ds.units.kb
  sigma_T = ds.units.sigma_thompson
  mec2 = ds.quan(1, "me * c**2")  # electron energy

  X = 0.76
  mu = 0.59
  mu_e = 1.17

  def electron_pressure(field, data):
      P = data["gas", "pressure"].to("erg/cm**3").d
      return data.ds.arr((mu / mu_e) * P, "erg/cm**3")

  def y_integrand(field, data):
      # Integrand of the Compton-y LOS integral
      Pe = data["gas", "electron_pressure"]
      return sigma_T / mec2 * Pe

  def xray_emissivity(field, data):
      # Fully ionized primordial gas
      P = data["gas", "pressure"].to("erg/cm**3")
      T = data["gas", "temperature_over_mu"].to("K") * mu  # this is approximate!!

      # Avoid unphysical temperatures
      T[T < 1e4] = 1e4

      n_tot = (P / (kB * T)).to("cm**-3").d
      ne = (mu / mu_e) * n_tot
      nH = X * mu * n_tot

      # Approximate bolometric free-free cooling function
      Lambda = 1.4e-27 * np.sqrt(T.d) # erg cm^3 / s

      emissivity = ne * nH * Lambda
      return data.ds.arr(emissivity, "erg/s/cm**3")

  def y_volume_contribution(field, data):
      return data["gas", "y_integrand"] * data["index", "cell_volume"]

  def xray_cell_luminosity(field, data):
      return data["gas", "xray_emissivity"] * data["index", "cell_volume"]

  ds.add_field(
      ("gas", "electron_pressure"),
      function=electron_pressure,
      sampling_type="cell",
      units="erg/cm**3",
  )

  ds.add_field(
      ("gas", "y_integrand"),
      function=y_integrand,
      sampling_type="cell",
      units="1/cm",
  )

  ds.add_field(
      ("gas", "xray_emissivity"),
      function=xray_emissivity,
      sampling_type="cell",
      units="erg/s/cm**3",
  )

  ds.add_field(
      ("gas", "y_volume_contribution"),
      function=y_volume_contribution,
      sampling_type="cell",
      units="cm**2",
  )

  ds.add_field(
      ("gas", "xray_cell_luminosity"),
      function=xray_cell_luminosity,
      sampling_type="cell",
      units="erg/s",
  )

Finally, we can make a projected map of both the tSZ effect and the X-ray emission, shown here
along the angular momentum vector of the cluster.

.. code-block:: python

  # Get angular momentum vector
  AM = sp.quantities.angular_momentum_vector()

  # Thermal SZ: integral of sigma_T Pe / (m_e c^2) along LOS
  p = yt.ProjectionPlot(
      ds,
      AM.value,   # note: this is the projection axis, i.e. along the AM vector
      ("gas", "y_integrand"),
      center=sp.center,
      width=4 * Rvir,
      data_source=sp,
      interpolated=False,
  )

  p.set_log(("gas", "y_integrand"), True)
  p.set_cmap(("gas", "y_integrand"), "inferno")
  p.set_unit(("gas", "y_integrand"), "")
  p.set_colorbar_label(("gas", "y_integrand"), "Thermal SZ")
  p.set_axes_unit("Mpc")
  p.save()

  # X-ray surface brightness: integral of emissivity along LOS
  p = yt.ProjectionPlot(
      ds,
      AM.value,
      ("gas", "xray_emissivity"),
      center=sp.center,
      width=4 * Rvir,
      data_source=sp,
      interpolated=False,
  )
  p.set_log(("gas", "xray_emissivity"), True)
  p.set_cmap(("gas", "xray_emissivity"), "magma")
  p.set_unit(("gas", "xray_emissivity"), "erg/s/cm**2")
  p.set_colorbar_label(("gas", "xray_emissivity"), r"X-ray surface brightness [$\rm erg\,s^{-1}\,cm^{-2}$]")

  p.set_axes_unit("Mpc")
  p.save()

.. figure :: ../figs/tuto_cosmo_hydro_tSZ.png
  :align: center

.. figure :: ../figs/tuto_cosmo_hydro_xray.png
  :align: center
=======
Finally, you can try and play with the random seeds in the ``music.conf`` to see how the stochasticity in the initial conditions impacts the final halo mass function.
>>>>>>> 7889f91 (Separation of DM and baryons tutorials)
