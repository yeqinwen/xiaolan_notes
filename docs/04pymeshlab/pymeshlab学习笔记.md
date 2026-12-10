[cnr-isti-vclab/PyMeshLab: The open source mesh processing python library](https://github.com/cnr-isti-vclab/PyMeshLab)
[PyMeshLab — PyMeshLab documentation](https://pymeshlab.readthedocs.io/en/latest/)

[GCoiffier/Point_Cloud_Processing_Demos: The python demos associated with my lecture on point cloud processing and surface reconstruction](https://github.com/GCoiffier/Point_Cloud_Processing_Demos)



```python
# 如果当前 mesh 名称或者路径包含中文，则容易报错
ms.save_current_mesh("mesh.obj")

# 路径中没有中文，不会报错
ms.save_current_mesh(r"C:\Users\yeqin\Downloads\mesh.obj")
```



```python
import numpy as np
import polyscope as ps
import pymeshlab

ms = pymeshlab.MeshSet()
path = "000.stl"
ms.load_new_mesh(path)
# ms.show_polyscope()

mesh = ms.current_mesh()
v = mesh.vertex_matrix()
f = mesh.face_matrix()

ms.save_current_mesh(
    r"C:\Users\yeqin\Downloads\mesh.obj"
)

ps.init()
ps.register_surface_mesh("body", v, f,
                         color=np.array([0, 91, 255]) / 255,
                         edge_width=0.00003,
                         edge_color=[1, 1, 1],
                         smooth_shade=True,
                         )

# ps.register_point_cloud("body_v", v, radius=0.002)
ps.set_ground_plane_mode("none")
# ps.set_navigation_style("planar")
ps.set_up_dir("y_up")
ps.set_view_projection_mode("orthographic")  # orthographic 正交投影   perspective 透视投影
ps.set_SSAA_factor(4)
ps.show()
```