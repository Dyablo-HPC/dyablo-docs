Full cosmological volume simulation
===================================

Preamble
--------

.. note :: This tutorial is loosely adapted from the `RAMSES tutorials <https://ramses-tutorials.readthedocs.io/en/latest/Cosmological-Volume/tutorial.html>`_ written by Jérémy Blaizot and Clément Stahl. This version reproduces the main steps of the tutorial.

In this tutorial we will see how to create initial conditions for a full cosmological volume simulation, and how to run this simulation with Dyablo. This tutorial assume that you have already compiled and run Dyablo before. If not, please refer to the :doc:`/getting_started` section.

The objective of this tutorial is to run a full cosmological box with only dark matter. We will see how to generate initial conditions using Music2, how to run the cosmological run with Dyablo and finally how to analyze the results using ``yt``.

.. danger :: Dyablo is a code initially developed for fluid dynamics. As such it is clearly not the best suited option for pure Nbody simulations. This is only an example so that the tutorial can be run quickly on a laptop with a medium GPU.

Installing the dependencies
---------------------------

MUSIC2
^^^^^^

This tutorial will be using the `MUSIC2 <https://github.com/cosmo-sims/MUSIC2>`_ code to generate initial conditions. Start by cloning the code in a folder of your choice, and build it:

.. code-block:: bash

  git clone https://github.com/cosmo-sims/MUSIC2
  mkdir MUSIC2/build
  cd MUSIC2/build
  cmake --fresh ..
  make -j 4
  export MUSICPATH=`pwd`

If MUSIC is already built somewhere, export the path to the correct folder manually.


``yt`` and colossus
^^^^^^^^^^^^^^^^^^^

Most of the analysis will be done using the `yt <https://yt-project.org/>` package. We will also need the colossus package for the dark matter halo mass analysis.

Granted that you have a working python installation, you can use pip (or your preferred package manager) to install the required dependencies for the tutorial:

.. code-block:: bash

  pip install -v git+https://github.com/cphyc/yt_dyablo.git colossus ipykernel f90nml git+https://github.com/cphyc/yt_astro_analysis.git@fix-halo-objects ipykernel

Building the tutorial version of Dyablo
---------------------------------------

This tutorial relies on a specific version of Dyablo with the correct plugins enabled. If you don't already have a version of Dyablo on your computer, start by cloning the git repository on your computer:

.. code-block:: bash

  git clone --recurse-submodules https://github.com/Dyablo-HPC/Dyablo.git

This should create a ``dyablo`` folder. Go in the folder, and switch to the ``cosmo_tutorial`` branch:

.. code-block:: bash

  cd dyablo
  git fetch cosmo_tutorial
  git checkout cosmo_tutorial

Finally build the code. If you want to build for a Nvidia GPU for instance do:

.. code-block:: bash

  mkdir build
  cd build
  cmake -DCMAKE_BUILD_TYPE=Release -DKokkos_ENABLE_CUDA=ON ..
  make -j 4

If you want to build for CPU, the ``cmake`` command will be slightly different:

.. code-block:: bash

  mkdir build
  cd build
  cmake -DCMAKE_BUILD_TYPE=Release ..
  make -j 4

Once the code is built, you should have a ``dyablo`` executable in your ``dyablo/bin`` subfolder (inside ``build``). Go there and create an environment variable for your dyablo executable:

.. code-block:: bash

  cd dyablo/bin
  export DYABLOPATH=`pwd`

Generating initial conditions
-----------------------------

Now that we have a ``dyablo`` and a ``MUSIC`` executable built, the next step is to generate initial conditions for our run. For this, we will be using a pre-made MUSIC configuration file that you can download at :download:`this link <ini_files/music_DM.conf>`.

The important parameters controlling the numerical setup are in section ``[setup]``

.. code-block:: ini

  [setup]
  boxlength = 400   # This is the size of the box, in Mpc/h
  levelmin  = 7     # The minimum grid size in powers of two (2^7 = 128 cells)
  levelmax  = 7     # This should be equal to levelmin for a uniform resolution
  zstart    = 50    # The redshift where the simulation will be initialized

The relevant cosmology parameters are in the section ``[cosmology]``. Here, we use parameters
consistent with a Planck 2018 cosmology.

The next section, ``[random]`` controls the seeds used for each levels. Changing the seed
will yield another new uncorrelated field.

The ``[output]`` section controls the output format. Here, we use the grafic format that
Dyablo (partially) supports. The final section, ``[poisson]`` controls how the Poisson
equation is solved to generate the initial displacements and velocities from the density
field. These parameters would matter for precision cosmology.

Create a new folder where the simulations of this tutorial will be run. Download and copy the ``music.conf`` file there, then start MUSIC to generate the initial conditions set:

.. code-block:: bash

  $MUSICPATH/MUSIC music.conf

The MUSIC run should last for a few seconds to a minute and generate three new files and a folder: ``input_powerspec.txt``, ``level_007``, ``music_conf.log`` and ``wnoise_0007.bin``.

Only the folder ``level_007`` will be relevant for our simulation. The rest of the files will not be used by Dyablo.

Running the simulation
----------------------

Now that the initial conditions are ready, we can run the simulation with Dyablo. For that, we need an initial conditions file. You can use the one provided :download:`here <ini_files/cosmo_DM.ini>`.

Let's first take a peek at this file. Open it with a text/code editor. If you are not familiar with ``.ini`` files in Dyablo, we refer you to the :doc:`/getting_started` section.

Download and copy this file to the folder where your ``music.conf`` file lives. Make a copy of the ``dyablo`` binary there as well. Finally run the simulation:

.. code-block:: bash

  $DYABLOPATH/dyablo cosmo_DM.ini

The code should take a few minutes to run on GPU and a lot longer on CPU. At the end, you should get a report on the timers. If everything went correctly, you should have spent most of your time in the multigrid solver which solves the Poisson equation for the gravitational potential.

The run should have generated a few pairs of ``.h5/.xmf`` files. First you have the fields on the grid, stored in the ``cosmo_iterXXXXXXX.h5/.xmf`` files. Then, you have the particles stored in the ``cosmo_particles_particles_iterXXXXXXX.h5/.xmf`` files. You have three iterations stored corresponding to the expansion factors we filled in the ``.ini`` file with expansion factors of 0, 0.5 and 1.0.

Analyzing the results
---------------------

We will now switch to Python for the analysis. The bulk of the analysis will be using the ``yt`` python package.

Loading and exploring the data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

We start by importing yt, numpy and matplotlib and load the last snapshot in yt:

.. code-block:: python

  import yt_dyablo   # this is not strictly required, but makes it explicit that we want the Dyablo handler
  import yt
  from yt_astro_analysis.halo_analysis import HaloCatalog
  import matplotlib.pyplot as plt
  import numpy as np
  import os

  filename = "cosmo_iter0000964.h5"
  ds = yt.load(
    filename,
    units_override=dict(time_unit=(1, "Gyr"),
                        length_unit=(1, "Mpc"),
                        mass_unit=(1, "mp/m**3 * Mpc**3")),
  )

Make sure to replace the value of ``filename`` by the last iteration you have in your run. ``yt`` should print a few messages about the information stored in the snapshot:

.. code-block::

  yt : [INFO     ] 2026-11-26 15:26:56,880 Inferred block size: [4 4 4], number of blocks: [32 32 32]
  yt : [WARNING  ] 2026-11-26 15:26:56,881 Overriding code units: Use this option only if you know that the dataset doesn't define the units correctly or at all.
  yt : [INFO     ] 2026-11-26 15:26:56,881 Overriding length_unit: 1 Mpc.
  yt : [INFO     ] 2026-11-26 15:26:56,881 Overriding time_unit: 1 Gyr.
  yt : [INFO     ] 2026-11-26 15:26:56,881 Overriding mass_unit: 1 Mpc**3*mp/m**3.
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: current_time              = -1.2691390419141899e-06
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: domain_dimensions         = [128 128 128]
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: domain_left_edge          = [0. 0. 0.]
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: domain_right_edge         = [591.19122314 591.19122314 591.19122314]
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: cosmological_simulation   = True
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: current_redshift          = -1.000000082740371e-10
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: omega_lambda              = 0.6889
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: omega_matter              = 0.3111
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: omega_radiation           = 0.0
  yt : [INFO     ] 2026-11-26 15:26:56,919 Parameters: hubble_constant           = 0.6766

We can query the ``ds`` structure to get more information on the snapshot. For instance, the metadata stored in the snapshot:

.. code-block:: python

  ds.parameters

.. code-block::

  {'aexp': np.float64(1.0000000001),
  'dt': np.float64(0.004709000191861687),
  'iter': np.int32(964),
  'time': np.float64(-1.2691390419141899e-06),
  'time_physical': np.float64(1.4461455853703462e-09),
  'name': 'cosmo'}


You can see here a list of metadata, including the current expansion factor (``aexp``), the current iteration (``iter``), or the name of the run.

We can also get the raw data in the fields and play with them. In this run, the fields only hold the level of each cell and the initial density (that is not updated since we are not solving for hydrodynamics). Let's plot an histogram of the levels in the simulation:

.. code-block:: python

  max_level = int(ds.r["level"].max())
  min_level = int(ds.r["level"].min())
  edges = np.arange(min_level-0.5, max_level+0.5001, 1.0)
  plt.hist(ds.r["level"]-0.5, bins=edges, color="skyblue", edgecolor="black")
  plt.yscale("log")
  plt.title("Distribution of the cell levels in the grid")
  plt.xlabel("Level of refinement")
  plt.ylabel("Number of cells")
  plt.savefig("refinement_level.png")

This should write a ``refinement_level.png`` image on your disk, that should look akin to the following distribution:

.. figure :: ../figs/tuto_cosmo_refinement_levels.png
  :align: center

Maps of the simulation data
^^^^^^^^^^^^^^^^^^^^^^^^^^^

We can use ``yt`` to calculate and display projections or slices of our data. Let's start by projecting the dark matter particle mass on a plane:

.. code-block:: python

  p = yt.ParticlePlot(ds,'particle_position_x','particle_position_y','particle_mass',density=True)
  p.set_figure_size((5,5))
  p.set_buff_size(512)
  p.set_unit('particle_mass', "Msun/kpc**2")
  p.save()

In this example, we project the particle masses on the xy-plane to make a density map.  For this we use the `ParticlePlot <https://yt-project.org/doc/visualizing/plots.html#particle-plots>`_ method. This creates a plot on the disk ``cosmo_iterXXXXXXX.h5_Particle_z_particle_mass.png`` that should resemble this:

.. figure :: ../figs/tuto_cosmo_dm_proj.png
  :align: center

Dark matter halos
^^^^^^^^^^^^^^^^^

Computing, storing and plotting halos
#####################################

We can use ``yt`` to compute dark matter halos. For this, we will use the `halo finding <https://yt-astro-analysis.readthedocs.io/en/latest/halo_finding.html>`_ methods in the ``yt-astro-analysis`` package and more specifically, we will apply the `Friends of Friends <https://yt-astro-analysis.readthedocs.io/en/latest/halo_finding.html#fof-finding>`_ algorithm. Halo finding generally requires particles to be identified with an integer id. Dyablo does not store this information (yet), thus we need to add the field manually into our dataset:

.. code-block:: python

  def _ind(data):
    return np.arange(len(data["nbody", "particle_ones"]))

  ds.add_field(("all", "particle_index"), function=_ind, units="", sampling_type="particle")

We can then build a catalogue bu running FoF on the dataset:

.. code-block:: python

  hc = HaloCatalog(data_ds=ds, finder_method='fof', output_dir='./')
  hc.create()

This operation will take one or two minutes to run. It will build the catalogue of haloes and will save it to your disk in the file ``./cosmo_iterXXXXXXX/cosmo_iterXXXXXXX.0.h5.``. We can then proceed to plot these halos on top of the projected density:

.. code-block:: python

  p = yt.ParticlePlot(ds,"particle_position_x","particle_position_y","particle_mass")
  p.set_unit("particle_mass", "Msun")
  p.annotate_halos(hc)
  p.save("halos_annotation.png")

You should end-up with a ``halos_annotation.png`` image with the previous density map plotted with halos on top as white circles:

.. figure :: ../figs/tuto_cosmo_dm_halos_annotation.png
  :align: center

Note that once computed, the halos can be read again from disk to avoid the time of recomputing them:

.. code-block:: python

  catalogue_path = os.path.join(filename[:-3], filename[:-3]+".0.h5")
  hds = yt.load(catalogue_path)
  hc = HaloCatalog(data_ds=ds,halos_ds=hds)


Zooming and streamlines
#######################

Next we can extract the most massive halo and make a zoom of the density map around it:

.. code-block:: python

  ## Extracting the most massive halo
  ad    = hds.all_data()
  haloM = ad["halos", "particle_mass"].to("Msun")
  maxHaloID = np.where(haloM == haloM.max())[0][0]
  halo = hds.halo("halos", maxHaloID)

  ## Finding the particles in this halo and its virial radius
  center_halo = ad["halos", "particle_position"][maxHaloID]
  rvir = 4 * ad["halos","virial_radius"][maxHaloID]

  ## Plotting the density
  p = yt.ParticlePlot(ds,'particle_position_x','particle_position_z','particle_mass',
                        center=center_halo,width=rvir,depth=rvir,axes_unit='Mpc',density=True)
  p.set_unit('particle_mass', "Msun/kpc**2")
  p.set_buff_size(64)
  p.set_figure_size((5,5))
  p.save("most_massive_halo.png")

You should end up with a density map around the most massive halo as the following:

.. figure :: ../figs/tuto_cosmo_most_massive_halo.png
  :align: center

We can also use the density map to overplot velocity streamlines and understand the dynamics:

.. code-block:: python

  ## We create a sphere around the halo and set its bulk velocity everywhere
  sphere = ds.sphere(center_halo,rvir)
  sphere.set_field_parameter("bulk_velocity", ad["halos", "particle_velocity"][maxHaloID])

  ## We create a new field which is the deposition of the velocity of each particles on the grid
  ds.add_deposited_particle_field(("nbody", "relative_particle_velocity_x"),method="cic")
  ds.add_deposited_particle_field(("nbody", "relative_particle_velocity_y"),method="cic")
  ds.add_deposited_particle_field(("nbody", "relative_particle_velocity_z"),method="cic")

  ## Finally, we plot the projected density of this halo
  slc = yt.ProjectionPlot(ds, "z", ('deposit', 'nbody_cic'),
                          center=center_halo, data_source=sphere)

  ## And add the velocity streamlines calculated earlier
  slc.annotate_streamlines(('deposit', 'nbody_cic_relative_velocity_x'),
                           ('deposit', 'nbody_cic_relative_velocity_y'))
  slc.zoom(12)
  slc.set_unit(('deposit', 'nbody_cic'), "Msun/kpc**2")
  slc.save("most_massive_halo_streamlines.png")

You should see a zoom on the density map, and on top, streamlines indicating the velocity of the particles:

.. figure :: ../figs/tuto_cosmo_halo_streamlines.png
  :align: center


Halo mass function
##################

One last thing we can do with this run is to plot the halo mass function for our snapshot and compare it to theoretical expectations. For this we use the `Colossus <https://bdiemer.bitbucket.io/colossus/>`_ python package. This operation is a bit longer, so let's go step by step. First, let's implement a function that plots the halo mass function for our halo catalogue ``hc`` and our dataset ``ds``:

.. code-block:: python

  def plot_HMF(hc, ds, *, ax, show_X_percent_mass: bool = True, **kwa):
    ## Extracts halo masses
    halo_masses = hc.halos_ds.all_data()["particle_mass"].to("Msun")

    ## Computes the simulation volume in comoving Mpc
    SimVolume_proper = ds.domain_width[0].to("Mpc") ** 3
    SimVolume_comov = SimVolume_proper / ds.parameters["aexp"] ** 3

    ## Computes the mass function
    h, _xe = np.histogram(np.log10(halo_masses), bins=mass_bins)

    ## Calculates error bars
    dh = np.sqrt(h)
    dM = mass_bins[1] - mass_bins[0]
    normalisation = 1.0 / SimVolume_comov.value / (mass_bins[1] - mass_bins[0])
    h = h * normalisation  # Number of halos per cMpc^3 per dLogM
    dh = dh * normalisation

    pmass = ds.r["particle_mass"][0].to("Msun").value

    # Plots the HMF with Poisson error bars
    new_kwa = dict(elinewidth=1, capsize=2, ecolor="k", linestyle="none") | kwa
    plt.errorbar(xmid, h, yerr=dh, xerr=0.5 * dM, **new_kwa)

    if show_X_percent_mass:
        # add vertical lines marking 20,100, and 500 times the particle mass in the simulation
        ax.axvline(np.log10(20 * pmass), ls=":", c="k", lw=0.5, label=r"$20\ m_{\rm p}$")
        ax.axvline(np.log10(100 * pmass), ls="--", c="k", lw=0.5, label=r"$100\ {\rm m}_p$")
        ax.axvline(np.log10(300 * pmass), ls="-", c="k", lw=0.5, label=r"$500\ {\rm m}_p$")
        # add a horizontal line marking the density corresponding to 1 halo in the simulation
        ax.axhline(normalisation, color="g", lw=1, ls="--", label=r"${\rm 1\ halo\ per\ box}$")

Then, we can create a figure and plot the HMF for the Dyablo run:

.. code-block:: python

  fig, ax = plt.subplots()

  ## Creating the mass bins and the middle mass of each bin
  mass_bins = np.arange(13, 16, 0.1)
  xmid = 0.5 * (mass_bins[:-1] + mass_bins[1:])

  ## Plotting the results
  plot_HMF(hc, ds, ax=ax, show_X_percent_mass=True, ecolor="tab:red", label="Dyablo")

  ## Misc plotting setup
  ax.set(
      xlabel=r"$ \log({\rm M_h})$ $[{\rm M}_\odot$]",
      ylabel=r"$\dfrac{\partial N}{\partial \log M}$ $[{\rm cMpc}^{-3}$]",
      yscale="log",
      ylim=(1e-9, None),
  )

Finally, we import Colossus, setup the cosmology and plot the theoretical model:

.. code-block:: python

  ## Import + cosmology setup
  from colossus.lss import mass_function
  from colossus.cosmology import cosmology

  cosmology.setCosmology(
      "DM-only",
      params={
          "Om0": ds.omega_matter,
          "Ob0": 1e-6,
          "H0": 100 * ds.hubble_constant,
          "sigma8": 0.8102,
          "ns": 0.9665,
      },
  )

  ## Calculates the theoretical HMF for this cosmology
  HMF_T = mass_function.massFunction(
    10.0**xmid * ds.hubble_constant,
    ds.current_redshift,
    mdef="fof",
    model="warren06",
    q_out="dndlnM"
  )

  ## Plotting and saving
  plt.plot(xmid, HMF_T, label="Warren+06", c="r", alpha=0.5)

  plt.legend()
  plt.savefig("hmf.png")

.. figure :: ../figs/tuto_cosmo_hmf.png
  :align: center

We can see that the simulation roughly fits the theoretical prediction. The dearth of small halos can be explained by a lack of resolution while the very large error bars at high mass can be explained by the small size of the box.

Going further
#############

We can improve on these results by increasing the resolution. If you managed to run on a modern gpu (a100, h100, mi250X), you can try to build a ``music.conf`` file that goes one level deeper. Try and adapt the ``.ini`` file of Dyablo as well and run it. The simulation should take longer (as an order of magnitude, original dark-matter only simulation on one a100 takes ~50s. With one additional level, it should take ~800s). Post-treating this run might be a bit more challenging due to the size of the outputs. Try to see the impact on the halo mass function, and if increasing the resolution improves the problems highlighted previously.

On the other hand, you can try to run a larger box and see the impact on the larger end of the mass spectrum of the halo mass function.

Finally, you can try and play with the random seeds in the ``music.conf`` to see how the stochasticity in the initial conditions impacts the final halo mass function.

Cosmology with baryons
======================

As a next step, we can activate hydrodynamics.
First, let's re-generate our initial conditions, this time with baryons.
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