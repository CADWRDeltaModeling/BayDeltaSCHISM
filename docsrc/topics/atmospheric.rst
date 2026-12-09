

###############################
Atmospheric setup (sflux_*.nc)
###############################

Basic introduction and requirements
-----------------------------------
SCHISM requires air-sea heat flux input to calculate the water temperature. Downward short-wave radiation, long-wave radiation, relative humidity, wind, air temperature and precipitation input are obtained through HRRR (High-Resolution Rapid Refresh) model by NOAA. 



Where are the data?
-------------------

For external users, the data are provided on the CNRA portal page for `SCHISM atmospheric data <https://data.cnra.ca.gov/dataset/bay-delta-schism-atmospheric-collection-v2-0>`_ . Internal DWR users should use shared copies.


Creating the sflux links with create_sflux_links
------------------------------------------------

SCHISM expects files named ``sflux_air_1.N.nc``, ``sflux_rad_1.N.nc`` and ``sflux_prc_1.N.nc`` in the ``sflux``
directory of the study. The ``bdschism`` command ``create_sflux_links`` (also ``bds create_sflux_links``) creates
these as links, one per day, that point to the shared atmospheric files with their more informative names.

The source locations are described in a yaml file. Most sites keep one central copy describing where their atmospheric
archive lives, and the bdschism setting ``sflux_config`` can point to it. A template is in
``templates/bay_delta/sflux_links_config.yaml``. For each variable type (``air``, ``rad``, ``prc``) it lists one or more
sources with a ``directory``, a ``rel_path`` formatted with ``{year}``, ``{month}`` and ``{day}``, and a ``use_after`` date.
For each day, the source with the latest ``use_after`` on or before that day is used.

.. code-block:: console

   mkdir sflux
   create_sflux_links --config sflux_links_config.yaml --dest ./sflux --sdate 2016-04-27 --edate 2016-09-02

Points to keep in mind:

* Make ``--edate`` at least one day after the end of the run. Files are in UTC and the model is shifted by ``utc_start``,
  so data are needed past the last model day.
* SCHISM numbers the files from 1 without padding (``sflux_air_1.1.nc``, ``sflux_air_1.2.nc``, ...), which is what
  ``create_sflux_links`` writes. The ``--pad`` flag writes four-digit names (``sflux_air_1.0001.nc``) for older SCHISM builds.
* SCHISM checks that every file in a stack (for instance all ``sflux_air_1.*.nc``) has the same grid size, whether or not
  the file falls inside the run. The products before and after 2020 (DMS air with NARR radiation and precipitation, then
  HRRR) have different grids, so the change between them is not a smooth transition. Clear old links from ``sflux``
  before re-running, and either:

  * move the ``use_after`` dates so the whole run uses one product, if that is feasible;
  * otherwise stop the run at the change, adjust ``use_after``, rebuild the links and restart from a hotstart; or
  * set up two sources: HRRR extended backwards over the whole run as source 1 (the encompassing grid) and DMS/NARR as
    source 2. ``create_sflux_links`` does not create source 2 links. See the
    `SCHISM sflux documentation <https://schism-dev.github.io/schism/stable/input-output/sflux.html>`_ for how two
    sources are combined.
* ``sflux_inputs.txt`` must also be in the ``sflux`` directory. It is copied from the template by ``prepare_schism``.

The pre-run checks in ``test_suite/test_sflux.py`` test grid consistency and file dates and are worth running before launch.

Forecasts
---------

A run that continues into a forecast adds a forecast entry for each of ``air``, ``rad`` and ``prc`` with a ``use_after``
date at the transition. Days before that date are linked to the archived product and days after it to the forecast.
An example is in ``examples/create_sflux_links/sflux_hpc5_forecast.yaml``; the forecast location there is an
``env`` substitution (``sflux_forecast``) that must be set to the actual forecast name and location.

* The forecast must be full: it has to supply ``air``, ``rad`` and ``prc`` files for every day from its ``use_after`` date
  through the end of the run plus one day. HRRR or another main product may not cover that period, so nothing after the
  transition can come from the archive.
* This works only when the forecast files have the same grid size (``nx_grid``, ``ny_grid``) as the archived product.
  If they differ, SCHISM needs the forecast and the main product as two separate sources (``sflux_*_1`` and ``sflux_*_2``),
  and ``create_sflux_links`` does not create the second set of links.

