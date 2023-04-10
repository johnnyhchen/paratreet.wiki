# Compilation
Uncomment the `-DFOF` flag in `paratreet/src/Makefile`
Recompile Paratreet and files in `paratreet/examples` directory, or optionally just compile FoF with `make FoFApp`

# Usage

`./FoFApp +ppn 8 -f ./example_input_file -ll <linking length number i.e. 0.00389> -v ./output_file_prefix -c <min particle per component, default 8>`

# Functions Called from UnionFindLib (in Chronological Order)
Called in Driver.h
* `unionFindInit` (creates libProxy)
* `initializeLibVertices` (called via partition.h)

Called in FoFVisitor.h
* `union_request`

Called in FoF.C::postTraversalFn
* `find_components` (broadcast to libProxy)
* `prune_components` (broadcast to libProxy)
* `getConnectedComponents` (labeling function in Partition.h, does not call a unionFindLib function)
* `outputParticleAccelerations` (a Writer.C function we have tweaked to also output FoF group numbers, does not call unionFindLib)

See code for documentation on each function's API

# Change log
