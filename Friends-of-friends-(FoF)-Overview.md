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
