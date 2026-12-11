# Projects

A summary of some of the Neuroinformatics Unit projects. Information about the usage of these tools can be found 
at our [Open Source Software Dashboard](https://dashboard.neuroinformatics.dev).

If you use any of these tools, or collaborate with us, please read our guidelines on 
[crediting the Neuroinformatics Unit](target-crediting).

(projects-neuroanatomy)=
## Neuroanatomy
::::{grid} 1 1 1 1

:::{grid-item-card} {fas}`brain;sd-text-primary` BrainGlobe
:link: https://brainglobe.info/

The BrainGlobe Initiative exists to facilitate the development of interoperable Python-based tools for computational 
neuroanatomy with three core aims:

* Develop specialist software for specific analysis and visualisation needs
* Develop core tools to help others to build interoperable tools in Python
* Build a community of neuroscientists and developers to share knowledge, build software and engage with the scientific, 
and open-source community (e.g., by organising hackathons).
:::
::::

(projects-behaviour)=
## Behaviour
::::{grid} 1 1 1 1

:::{grid-item-card} {fas}`video;sd-text-primary` movement
:link: https://movement.neuroinformatics.dev/latest/

Pose estimation tools (such as DeepLabCut and SLEAP) are now commonplace when processing video data of animal 
behaviour. There is not yet a standardised, easy to use way to process the pose tracks from these software packages.

movement aims to provide a consistent modular interface to analyse pose tracks, allowing steps such as data cleaning, 
visualisation and motion quantification. We aim to support a range of pose estimation packages, along with 2D or 3D 
tracking of single or multiple animals. 
:::
::::

::::{grid} 1 1 1 1
:::{grid-item-card} {fas}`otter;sd-text-primary` ethology
:link: https://ethology.neuroinformatics.dev/latest

ethology is a Python package which aims to facilitate the application of a wide range of computer vision tasks to animal behaviour research, by providing a unified data analysis interface. We plan to support both classic computer vision tasks and deep learning based ones, such as background subtraction, object detection, ID tracking, segmentation, any-point tracking, and any useful combinations between them. 
:::
::::

::::{grid} 1 1 1 1
:::{grid-item-card} {fas}`diagram-project;sd-text-primary` PoseInterface
:link: https://poseinterface.neuroinformatics.dev
PoseInterface exists to advance pose estimation and point tracking applications in animal behaviour videos. 
The project aims to provide benchmark datasets, baseline models trained on those datasets, 
as well as tools for running and comparing pose estimation and tracking methods. 
Development is currently led by the Neuroinformatics Unit, the Allen Institute for Neural Dynamics and the International Brain Laboratory.
:::
::::

(projects-electrophysiology)=
## Electrophysiology
::::{grid} 1 1 1 1
:::{grid-item-card} {fas}`bolt;sd-text-primary` SpikeWrap
:link: https://spikewrap.neuroinformatics.dev
Spikewrap simplifies the execution and visualisation of extracellular electrophysiology pre-processing and 
spike-sorting pipelines. Taking input organised to our NeuroBlueprint standard, it provides an easy and flexible way to 
process extracellular electrophysiology data from multiple subjects and sessions. 

SpikeWrap is built upon SpikeInterface, abstracting away the implementation details to allow researchers to easily 
test different pipeline configurations.

:::
::::

::::{grid} 1 1 1 1
:::{grid-item-card} {fas}`wave-square;sd-text-primary` driftplots
:link: https://driftplots.neuroinformatics.dev

driftplots is a Python package for plotting interactive and customisable drift maps from Kilosort output 
or SpikeInterface's `SortingAnalyzer`. It is particularly useful for checking probe alignment
across recording sessions, before unit matching or after data concatenation.

:::
::::


(projects-optophysiology)=
## Optophysiology
::::{grid} 1 1 1 1
:::{grid-item-card} {fas}`sun;sd-text-primary` photon-mosaic
:link: https://photon-mosaic.org
`photon-mosaic` is a collaborative project that aims to standardise multiphoton image analysis in neuroscience. Development is currently led by the Neuroinformatics Unit, the Allen Institute for Neural Dynamics and the International Brain Laboratory.
:::
::::

::::{grid} 1 1 1 1
:::{grid-item-card} {fas}`stroopwafel;sd-text-primary` derotation
:link: https://derotation.neuroinformatics.dev
A python library to solve sample-rotation artifacts in multiphoton imaging data acquired with a line scanning microscope.
:::
::::



(projects-data-management)=
## Data Management
::::{grid} 1 1 1 1
:gutter: 3

:::{grid-item-card} {fas}`database;sd-text-primary` NeuroBlueprint
:link: https://neuroblueprint.neuroinformatics.dev
NeuroBlueprint is a project folder structure specification designed for systems neuroscience in animal models.
It is inspired by, and based on the BIDS specification, widely used in human neuroimaging.

The NeuroBlueprint specification provides a set of rules and guidelines for project folder organisation, ensuring 
consistent data management within and between labs.
This standardisation makes data-sharing and collaboration much simpler, and allows sharing of analysis tools that 
can operate on predictable folder structures.
:::

:::{grid-item-card} {fas}`right-left;sd-text-primary` DataShuttle
:link: https://datashuttle.neuroinformatics.dev
DataShuttle is a tool for automated generation of project folders formatted to the NeuroBlueprint specification. 
It also allows these folders to be easily synchronised between computers.
:::
::::

(projects-developer-tools)=
## Developer Tools
::::{grid} 1 1 1 1
:gutter: 3

:::{grid-item-card} {fas}`code;sd-text-primary` Python Cookiecutter
:link: https://python-cookiecutter.neuroinformatics.dev
The Python Cookiecutter template allows quick and easy setup of new Python projects.
Projects built using this template contain pre-set configurations for code quality checks, formatting,
automated testing (pytest, both locally and through GitHub Actions), versioning and release on PyPI.
:::

:::{grid-item-card} {fas}`robot;sd-text-primary` Actions
:link: https://github.com/neuroinformatics-unit/actions
The actions repository hosts reliable, maintained and versioned GitHub Actions
workflows for common tasks such as linting, testing, and releasing Python projects to PyPI.
:::
::::

(projects-collaborations)=
## Collaborative projects
We also contribute to a number of other software projects led by others.
::::{grid} 1 1 1 1
:gutter: 3

:::{grid-item-card} {fas}`clock;sd-text-primary` Aeon
:link: https://aeon.swc.ucl.ac.uk/
We build data analysis tools for long term physiology and behavioural recordings as part of the Aeon project.
:::

:::{grid-item-card} {fas}`table-tennis-paddle-ball;sd-text-primary` NeuralPlayground
:link: https://github.com/SainsburyWellcomeCentre/NeuralPlayground
We have helped productionise NeuralPlayground, a framework for comparing hippocampal and entorhinal cortex models.
:::
:::{grid-item-card} {fas}`bolt-lightning;sd-text-primary` SpikeInterface
:link: https://spikeinterface.readthedocs.io/en/latest/
As part of our work building pipelines for extracellular electrophysiology data, we contribute to SpikeInterface.
:::
::::



