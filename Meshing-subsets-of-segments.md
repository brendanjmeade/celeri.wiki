@jploveless: Need to edit this to update to reference `segmesh.py` instead of notebook

## `celeri-segmesh` concepts and algorithm outline
Segments tagged with `create_ribbon_mesh` > 0 can be meshed into continuous networks of triangular dislocation elements, termed ribbon meshes, using the notebook [`segment_meshing.ipynb`](https://github.com/brendanjmeade/celeri/blob/main/notebooks/segment_meshing.ipynb). This flag can be specified within a segment file, and the meshing takes place after the block closure routine so that the segments can be properly ordered. 

First, the bottom coordinates of each segment are found, reckoning from the endpoints in a direction perpendicular to strike by the horizontal projection of the fault width; this is zero for vertical segments. Along a contiguous subset of segments, the bottom coordinates are averaged so that a closed loop of top and bottom vertices can be constructed. This means that, when adjacent segments differ in dip and/or locking depth, the originally specified segment properties do not strictly propagate into the TDE mesh. Geometric consequences include trapezoidal faults (where adjacent segments have different locking depths) and modification of specified dip. Creating shorter segments, including through repeated splitting to retain consistent properties, can reduce the impact of the bottom coordinate averaging. 

Meshing is carried out using [`Gmsh`](https://gmsh.info), and specifically using several features. First, each segment (with averaged bottom coordinates) is specified as its own quadrilateral surface, but these surfaces are merged to create a compound surface ([`gmsh.model.mesh.setCompound`](https://gmsh.info/doc/texinfo/gmsh.html#index-gmsh_002fmodel_002fmesh_002fsetCompound)). The original surfaces are generated using [`gmsh.model.geo.addSurfaceFilling`](https://gmsh.info/doc/texinfo/gmsh.html#index-gmsh_002fmodel_002fgeo_002faddSurfaceFilling) rather than [`gmsh.model.geo.addPlaneSurface`](https://gmsh.info/doc/texinfo/gmsh.html#index-gmsh_002fmodel_002fgeo_002faddPlaneSurface), which produced nonplanar surfaces in testing. 

Meshing is carried out using geocentric Cartesian coordinates, but the TDE nodes are converted back to longitude, latitude, depth (km) coordinates before being written to a `.msh` file. A unique `.msh` file is written for each set of contiguous segments as `(segment_file_name)_ribbonmesh1.msh`, `(segment_file_name)_ribbonmesh2.msh`, etc. using the same folder as any originally specified meshes. We start with `..._ribbonmesh1.msh` rather than `..._ribbonmesh0.msh` so that the numerical index can correspond to an updated `create_ribbon_mesh` flag in the segment file. 

In addition to generating the meshes, the ribbon meshing routine updates several Dicts and DataFrames, which are written to updated files for use in a subsequent `celeri` run: 
- In `Segment`, `patch_file_name` is set to be a new integer corresponding to the ribbon mesh index (corrected for number of meshes in the original `.mshp` file), and `patch_flag` is set to 1. This allows the locking depth of the segment to be set to zero. `create_ribbon_mesh` is set to zero so that meshes are not recreated. 
- The `.mshp` file is updated with new entries identifying the newly created ribbon meshes. These are added after any existing meshes and the listing order corresponds to the values in `segment.patch_file_name`.
- A new `.command` file is written, updated with the filenames of the new `segment.csv` and mesh parameter `.json` files. These are placed in the same folder as the original files, with `_ribbonmesh` appended.

## Using celeri-segmesh
1. Modify `<segment.csv>` file so that `create_ribbon_mesh = 1` for all segments that you want meshed.  Make sure that a `<config.json>` file points to this `<segment.csv>` file.
    - Case I: `create_ribbon_mesh = 1` the bottom of the mesh is some complex representation of the base of each segment.
    - Case II: `create_ribbon_mesh = 2` the bottom of the mesh is the same as the top of the mesh but projected down dip (generally preferred for complex fault traces).
2. Call `celeri-segmesh`.  For example: `celeri-segmesh <config.json> -el 2 8`.  The `-el 2 8` part sets a meshing target 2 km element spacing at the top of the mesh and 8 km at the bottom.
    - Case I: No mesh length scale given, `celeri-segmesh <config.json>` assumes a 5 km mesh spacing target.
    - Case II: One mesh length scale given, `celeri-segmesh <config.json> -el 2` specifies 2 km mesh spacing target across entire mesh.
    - Case III: Two mesh length scales given, `celeri-segmesh <config.json> -el 2 8` specifies 2 km mesh spacing target across at the top of the mesh and 8 km mesh spacing target at the bottom of the mesh.
3. This produces (and will overwrite) updated model files:
    - Creates `<*_segmesh.csv>`: Updated segment file with `mesh_flag`s and `mesh_file_name`s set
    - Creates `<*_segmesh.json>`: Updated config file referencing new meshes
    - Creates `<*mesh_params_segmesh.json>`: Mesh parameter file
    - Creates `<*.msh>` files in your mesh directory


## Batch setting of mesh parameters
After `segmesh.py`  has been run, set the mesh parameters using `apply_mesh_params.py`.  For example:

```bash
python apply_mesh_params.py ./data/mesh/mesh_params_0004_template_shallow.json ./data/mesh/wna_mesh_004_segmesh_to_template.json --start_idx 1 --alt_template ./data/mesh/mesh_params_0004_template_steep.json --dip_threshold 75
```

Parameters will be applied to all meshes after the first one (`--start_idx 1`) found in the file `./data/mesh/wna_mesh_004_segmesh_to_template.json`.  

- If the average mesh dip is shallower than `--dip_threshold 75`, parameters from `./data/mesh/mesh_params_0004_template_shallow.json` will be set.
- If the average mesh dip is steeper than `--dip_threshold 75,` parameters from `./data/mesh/mesh_params_0004_template_steep.json` will be set.
- A new mesh parameters file named `./data/mesh/wna_mesh_004_segmesh_to_template_templated.json` will be created.



## Creating "Base of elastic layer" (BEL) meshes
1. Create a `<polygon.csv>` file with lon and lat coordinates of an approximate geographic polygon representing the BEL region.
2. Run `python create_bel_mesh_from_poly.py <polygon.csv> <buffer> <depth> <mesh spacing>`
   - `<buffer>`: Length scale (approximate km) to create a smooth outer buffer of the initial polygon using shapely
   - `<depth>`: Depth of BEL (km).  Should be a positive number, but is converted to negative when writing the output `.msh` file.
   - `<mesh spacing>`: Approximate spacing of mesh elements (approximate km)
3. BEL mesh parameters must then be manually appended to a `<mesh.json>` file.

