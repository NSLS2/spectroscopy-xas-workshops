.. linkam-ophyd documentation master file, created by
   sphinx-quickstart on Fri Sep  3 08:25:47 2021.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

XAFS Training Courses at NSLS-II
================================

This page collects information and education materials from a series
of XAFS training course hosted at the `National Synchrotron Light
Source II <https://www.bnl.gov/nsls2/>`__

These workshops are run by the staff of the hard X-ray spectroscopy
beamlines:

+ `QAS <https://www.bnl.gov/nsls2/beamlines/beamline.php?r=7-BM>`__:
  Quick x-ray Absorption and Scattering, 7-BM
+ `BMM <https://www.bnl.gov/nsls2/beamlines/beamline.php?r=6-BM>`__:
  Beamline for Materials Measurement, 6-BM
+ `ISS <https://www.bnl.gov/nsls2/beamlines/beamline.php?r=8-ID>`__:
  Inner-Shell Spectroscopy. 8-ID
+ `TES <https://www.bnl.gov/nsls2/beamlines/beamline.php?r=8-BM>`__:
  Tender Energy Spectroscopy. 8-BM

We are grateful for financial support from the `National Synchrotron
Light Source II <https://www.bnl.gov/nsls2/>`__ and the `NSLS-II
Users' Executive Committee <http://nslsuec.org/>`__.

All of this happens only because of logistical support from the
wonderful folks in the NSLS-II `User Services Office
<https://www.bnl.gov/nsls2/user-services.php>`__.


.. toctree::
   :maxdepth: 1
   :caption: Courses:

   October2023.rst
   March2024.rst
   March2025.rst
   March2026.rst
   March2027.rst


Acknowledgments
---------------

Document theme
~~~~~~~~~~~~~~

This is a `Sphinx <http://www.sphinx-doc.org/>`__ document using the
lovely `{book}theme
<https://sphinx-book-theme.readthedocs.io/en/latest/index.html>`__
from the `The Executable Book Project
<https://ebp.jupyterbook.org/>`__.




Automated workflow at GitHub
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Automated building of this sphinx document is accomplished using a
pixi-based CI workflow contributed by `Kari Barry
<https://www.bnl.gov/staff/kbarry>`__.


Contributing to this effort
---------------------------

Please feel free to fork this from
https://github.com/NSLS-II-BMM/XAS_Workshops, write up your own
content, and submit a pull request to have your content included. 

To get started, install `pixi
<https://pixi.prefix.dev/latest/installation/>`__. Once pixi is
installed, build the documents by doing this:

.. code-block:: bash

   pixi build --locked docs

