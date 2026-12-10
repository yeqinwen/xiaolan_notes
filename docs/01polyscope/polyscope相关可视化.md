

|                                                                                                                                                                                                                                                                    |                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| [vector-heat-net/visualize/visualize_mesh.py at main · gaoalexander/vector-heat-net](https://github.com/gaoalexander/vector-heat-net/blob/main/visualize/visualize_mesh.py)                                                                                        |                                      |
| [vector-heat-net/visualize/visualize_results.py at main · gaoalexander/vector-heat-net](https://github.com/gaoalexander/vector-heat-net/blob/main/visualize/visualize_results.py)                                                                                  |                                      |
| [yig/sharpedge at 84b4db4e94c56ef7a274ff47a1b1cf860c2c126f](https://github.com/yig/sharpedge/tree/84b4db4e94c56ef7a274ff47a1b1cf860c2c126f)                                                                                                                        |                                      |
| [colingalbraith/Parametric-Model-of-Plain-Knit-Yarns-Python-Port: A python port of Keenan Cranes Parametric Model of Plain Knit Yarns](https://github.com/colingalbraith/Parametric-Model-of-Plain-Knit-Yarns-Python-Port)                                         | ![[Pasted image 20261210212129.png]] |
| [colingalbraith/BCC-Viewer: Interactive 3D viewer for .bcc yarn-level cloth models — tube rendering, curvature & baked AO shading, cutaway slicing. Python + Polyscope.](https://github.com/colingalbraith/BCC-Viewer#sample-models)                               | ![[Pasted image 20261210211817.png]] |
| [clementjambon/viewer-tutorial](https://github.com/clementjambon/viewer-tutorial)<br>[clementjambon/ps-utils: Utils for Polyscope](https://github.com/clementjambon/ps-utils)<br>[clementjambon/brepdiff_webvis](https://github.com/clementjambon/brepdiff_webvis) |                                      |

```python
import igl
import numpy as np
import polyscope as ps
from scipy.stats import stats
from sklearn.neighbors import NearestNeighbors
from tqdm import tqdm

def visualize_mesh(v, f, normals=None, scalars=None, vectors=None, name="mesh", position=np.array([0, 0, 0]), defined_on="vertices"):
    ps.set_ground_plane_mode("none")
    ps.register_surface_mesh(name, v, f, enabled=True)
    ps.get_surface_mesh(name).set_position(position)
    ps.get_surface_mesh(name).set_edge_width(0.1)

    if scalars is not None:
        ps.get_surface_mesh(name).add_scalar_quantity("scalar_data", scalars, defined_on=defined_on)
    if vectors is not None:
        ps.get_surface_mesh(name).add_vector_quantity("vector_data", vectors, vectortype='standard', defined_on=defined_on)
    if normals is not None:
        ps.get_surface_mesh(name).add_vector_quantity("normals", normals)

# mesh_filepath = "/Users/alexandergao/git/unified-geometry-representation/data/sig17_seg_benchmark/meshes/train/faust/volumetric_normal_test.obj"
#
# v, _, n, f, _, _ = igl.read_obj(mesh_filepath)
# print(n)
# ps.init()
#
# ps.register_point_cloud("cloud", v)
# ps.get_point_cloud("cloud").add_vector_quantity("normals", n)
# ps.show()
```