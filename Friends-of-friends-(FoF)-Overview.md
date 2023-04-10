# Compilation
Ensure unionfind lib and prefix lib (included with unionfind) are compiled

Uncomment the `-DFOF` option in both `paratreet/src/Makefile` and `paratreet/examples/Makefile`
After uncommenting the FOF option, recompile `paratreet/src`. Compile FoF using `make FoFApp` in the `paratreet/examples` directory. Note that `make` (using the make all rule) will not compile FoF by default and FoF needs to be compiled separately using `make FoFApp`.

Note that attempting to compile FoF without the `FOF` option enabled will result in failure.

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
