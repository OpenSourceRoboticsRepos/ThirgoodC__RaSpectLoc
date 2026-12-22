# CLAUDE.md

## What this is

RaSpectLoc (Thirgood, Mendez, Ling, Storey, Hadfield, IROS 2023, arXiv 2309.08301): Monte-Carlo localisation of a
mobile robot in a floorplan whose cells carry a material, using Raman spectra instead of (or together with) ranges.
It extends SeDAR, which extends ROS AMCL. ROS 1 (Noetic, PCL 1.10), C/C++, no neural networks.

## Layout

- `src/src/cvssp_tools`: messages (`SemanticScan`, `SemanticOccupancyGrid`), `map_server` that turns the coloured
  floorplan (`map/BA00_6.png`) into occupancy + material labels, Kinect utilities.
- `src/src/cvssp_amcl`: the localiser. `src/amcl_node.cpp` (node, `--run-from-bag`), `src/cvssp_amcl/sensors/
  amcl_semantic.cpp` (range / label / spectra likelihood), `raman_lut.cpp` (similarity functions), `map/`, `pf/`.
- `src/src/cvssp_rviz_plugins`: RViz displays (not needed headless).
- `raman_spectra/`: material spectra and plotting scripts. `Groundtruths/`: poses for SeDAR sequences 0-5, map frame.
- `Raman_gazebo_plugin/`: Gazebo sensor plugin and worlds.

## Things to know

- Labels: 1 wall, 8 door, 9 window, 10 painted wood, 11 metal, 12 plastic; index 0-5 selects the spectrum.
- `amcl_semantic.cpp` as published sets the spectral likelihood to `s = 0.00` (the switch over the similarity
  functions is commented out just above) and skips the update when the range and label weights are both 0.
- Spectra are read from `/home/ct00659/Downloads/raman_alt_1` (hard-coded).
- The authors' bags were SeDAR bags plus `/raman/semantic/scan`, simulated by casting rays from the ground-truth
  poses into the material map (commented-out `runFromBag` in `amcl_node.cpp`).

## Docker (replication)

- `Dockerfile`: Noetic, two workspaces: `/ws` (with `docker/spectral_term.patch`) and `/ws_upstream` (unpatched).
- `docker/fetch_data.sh <data> [seq ...]`: SeDAR sequences. `docker/raspect_tools`: rebuilds the materials bag.
- `docker/run_demo.py`: runs `cvssp_amcl.launch` per method and seed; `docker/evaluate.py`: ATE/RPE.

```
docker build -t osrr/thirgoodc__raspectloc:demo .
docker/fetch_data.sh <data> 0
docker run --rm --cpus=3 -v <data>:/data:ro osrr/thirgoodc__raspectloc:demo
```
