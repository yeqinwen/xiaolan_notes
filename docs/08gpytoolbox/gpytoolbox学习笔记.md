
[Home - Gpytoolbox](https://gpytoolbox.org/latest/)



[odedstein/sgi-introduction-course](https://github.com/odedstein/sgi-introduction-course)
[Polyscope - Python](https://polyscope.run/py/)
[Home - Gpytoolbox](https://gpytoolbox.org/latest/)

安装运行环境：推荐使用python3.9，因为openmesh只能使用3.9

```python
conda creat -n new_dgp_env python=3.9

conda activate new_dgp_env

python -m pip install libigl

python -m pip install polyscope # 可以交互式可视化

pip install trimesh

pip install openmesh # openmesh最高版本只支持python3.9

pip install pygeodesic

pip install pyvista

pip install networkx

pip install meshlib

pip install pymeshlab

python -m pip install gpytoolbox

pip install meshio"[all]"

pip install ezdxf

pip install triangle

```

有些库安装可以不兼容
先不要安装 `gpytoolbox`，我的代码没有用的这个库
```
pygeodesic 0.1.11 requires numpy<3,>=2, but you have numpy 1.26.4 which is incompatible.

安装gpytoolbox和安装pygeodesic不兼容

需要的python版本不一样

conda list # 查看安装的所有库
```





# 1 001_starting_Python

```python
import gpytoolbox as gpy  
print(gpy.__version__)  
import polyscope as ps  
print(ps.np.__version__)  
import numpy as np  
print(np.__version__)  
import scipy as sp  
print(sp.__version__)
```
打印：
```python
0.3.3
2.0.2
2.0.2
1.13.1
```

# 2 002_NumPy

# 3 003_a_triangle_mesh
## 1 可视化一个二维三角形
```python
import polyscope as ps  
import numpy as np  
  
v = np.array([[0.,0.], [1.,0.], [0.,1.]])  
f =  np.array([[0,1,2]])  
  
ps.init()  
ps.register_surface_mesh("triangle", v,f,  
                         color=np.array([0, 91, 255]) / 255,  
                         edge_width=0.3,  
                         edge_color=[1, 1, 1],  
                         smooth_shade=True,  
                         # material="flat"  
                         )  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("planar")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("tile_reflection")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.5)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706153419.png]]


## 2 可视化一个三维三角形
```python
import polyscope as ps  
import numpy as np  
  
v = np.array([[0., 0., 0.], [1., 0., 0.], [0., 1., 0.]])  
f = np.array([[0, 1, 2]])  
  
ps.init()  
ps.register_surface_mesh("triangle", v, f,  
                         color=np.array([0, 91, 255]) / 255,  
                         edge_width=0.3,  
                         edge_color=[1, 1, 1],  
                         smooth_shade=True,  
                         # material="flat"  
                         )  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("planar")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("tile_reflection")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.5)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706153628.png]]

## 3 可视化一个矩形

```python
import polyscope as ps  
import numpy as np  
  
v = np.array([[0., 0., 0.], [1., 0., 0.], [0., 1., 0.], [1., 1., 0.]])  
f = np.array([[0, 1, 2],  
              [1, 3, 2]])  
  
ps.init()  
ps.register_surface_mesh("triangle", v, f,  
                         color=np.array([0, 91, 255]) / 255,  
                         edge_width=0.3,  
                         edge_color=[1, 1, 1],  
                         smooth_shade=True,  
                         # material="flat"  
                         )  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("planar")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("tile_reflection")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.5)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706153909.png]]

## 4 可视化一个四面体
```python
import polyscope as ps  
import numpy as np  
  
v = np.array([[0., 0., 0.], [1., 0., 0.], [0., 1., 0.], [0., 0., 1.]])  
f = np.array([[1,0,2], [0,1,3], [1,2,3], [2,0,3]])  
  
ps.init()  
ps.register_surface_mesh("tetrahedron", v, f,  
                         color=np.array([0, 91, 255]) / 255,  
                         edge_width=0.3,  
                         edge_color=[1, 1, 1],  
                         # smooth_shade=True,  
                         # material="flat"                         )  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("planar")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("tile_reflection")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.5)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706154131.png]]

## 5 可视化一个立方体

```python
import polyscope as ps  
import numpy as np  
  
def simple_cube():  
    """Construct a triangle mesh for a single cube.  
  
    This function returns two variables, the vertex-list V and the face-list    F describing a triangle mesh of a single cube.    """  
    V = np.array([[0., 0., 0.],  
        [1., 0., 0.],  
        [0., 1., 0.],  
        [1., 1., 0.],  
        [0., 0., 1.],  
        [1., 0., 1.],  
        [0., 1., 1.],  
        [1., 1., 1.]])  
  
    F = np.array([[0, 1, 2],  
        [1, 3, 2],  
        [0, 1, 4],  
        [1, 5, 4],  
        [1, 3, 7],  
        [1, 7, 5],  
        [3, 2, 6],  
        [3, 6, 7],  
        [2, 0, 6],  
        [0, 4, 6],  
        [4, 5, 6],  
        [5, 7, 6]])  
  
    return V, F  
  
v,f = simple_cube()  
  
ps.init()  
ps.register_surface_mesh("cube", v, f,  
                         color=np.array([0, 91, 255]) / 255,  
                         edge_width=0.3,  
                         edge_color=[1, 1, 1],  
                         # smooth_shade=True,  
                         # material="flat"                         )  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("planar")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("tile_reflection")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.5)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706154259.png]]


# 4 004_reading_and_writing_a_mesh

```python
import gpytoolbox as gpy  
import numpy as np  
import polyscope as ps  
  
# 读取mesh  
v,f = gpy.read_mesh('bunny.obj')  
  
# 写入mesh(obj、ply、stl)  
gpy.write_mesh('bunny.stl', v,f)  
  
ps.init()  
ps.register_surface_mesh("bunny", v, f,  
                         color=np.array([0, 91, 255]) / 255,  
                         # edge_width=0.3,  
                         edge_color=[1, 1, 1],  
                         # smooth_shade=True,  
                         # material="flat"                         )  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("planar")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("tile_reflection")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.5)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706154810.png]]

# 5 005_plotting_a_function

## 1 画每个顶点的函数
```python
import gpytoolbox as gpy  
import numpy as np  
import polyscope as ps  
  
v, f = gpy.read_mesh('spot.obj')  
  
func = v[:, 0] ** 2 + v[:, 1] ** 2 + v[:, 2] ** 2  
  
ps.init()  
ps_spot = ps.register_surface_mesh("spot", v, f,  
                                   color=np.array([0, 91, 255]) / 255,  
                                   # edge_width=0.3,  
                                   edge_color=[1, 1, 1],  
                                   # smooth_shade=True,  
                                   # material="flat"                                   )  
  
ps_spot.add_scalar_quantity("func", func, enabled=True)  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("planar")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("tile_reflection")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.5)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706160533.png]]

## 2 画每个面的函数
```python
import gpytoolbox as gpy  
import numpy as np  
import polyscope as ps  
  
v, f = gpy.read_mesh('spot.obj')  
  
centers = (v[f[:, 0], :] + v[f[:, 1], :] + v[f[:, 2], :]) / 3.  # 每个面的中心  
func = centers[:, 0] ** 2 + centers[:, 1] ** 2 + centers[:, 2] ** 2  
  
ps.init()  
ps_spot = ps.register_surface_mesh("spot", v, f,  
                                   color=np.array([0, 91, 255]) / 255,  
                                   # edge_width=0.3,  
                                   edge_color=[1, 1, 1],  
                                   # smooth_shade=True,  
                                   # material="flat"                                   )  
  
ps_spot.add_scalar_quantity("func", func,  
                            defined_on="faces",  
                            cmap="reds",  
                            enabled=True)  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("planar")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("tile_reflection")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.5)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706160917.png]]

```
cmap="blues"
```

![[Pasted image 20260706161049.png]]

# 6 006_shading_perspective
[[polyscope学习笔记]]

# 7 007_boundary

## 1 可视化边界点

```python
import numpy as np  
import polyscope as ps  
import gpytoolbox as gpy  
  
v = np.array([[0, 0], [0, 0.5], [0, 1], [0.5, 0], [0.5, 0.5], [0.5, 1], [1, 0], [1, 0.5], [1, 1]])  
f = np.array([[0, 3, 1], [3, 4, 1], [1, 4, 2], [4, 5, 2], [3, 6, 4], [6, 7, 4], [4, 7, 5], [7, 8, 5]])  
  
bnd_v_ids = gpy.boundary_vertices(f)  
bnd_e = gpy.boundary_edges(f)  
  
ps.init()  
ps_mesh = ps.register_surface_mesh("mesh", v, f,  
                                   color=np.array([0, 91, 255]) / 255,  
                                   edge_width=0.3,  
                                   edge_color=[1, 1, 1],  
                                   smooth_shade=True,  
                                   # material="normal"  
                                   )  
  
ps.register_point_cloud("bnd_points", v[bnd_v_ids], radius=0.01)  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("none")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("shadow_only")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.8)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706164032.png]]

## 2 求所有边界边的长度

```python
import numpy as np  
import polyscope as ps  
import gpytoolbox as gpy  
  
v = np.array([[0, 0], [0, 0.5], [0, 1], [0.5, 0], [0.5, 0.5], [0.5, 1], [1, 0], [1, 0.5], [1, 1]])  
f = np.array([[0, 3, 1], [3, 4, 1], [1, 4, 2], [4, 5, 2], [3, 6, 4], [6, 7, 4], [4, 7, 5], [7, 8, 5]])  
  
  
# 计算边界长度  
def boundary_length(V, F):  
    # 边界边  
    bdry_edges = gpy.boundary_edges(F)  
  
    # 连接每条边的起点和终点  
    BE = V[bdry_edges[:, 1], :] - V[bdry_edges[:, 0], :]  
  
    # 求总的边的长度  
    L = np.sum(np.linalg.norm(BE, axis=-1))  
  
    return L  
  
  
bnd_edge_length = boundary_length(v, f)  
print(bnd_edge_length)  
  
ps.init()  
ps_mesh = ps.register_surface_mesh("mesh", v, f,  
                                   color=np.array([0, 91, 255]) / 255,  
                                   edge_width=0.3,  
                                   edge_color=[1, 1, 1],  
                                   smooth_shade=True,  
                                   # material="normal"  
                                   )  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("none")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("shadow_only")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.8)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

打印：
```python
4
```

## 3 边界三角形

可视化sub_mesh的技巧
```python
ps_mesh = ps.register_surface_mesh("mesh", v, f)  
ps_sub_mesh = ps.register_surface_mesh("sub_mesh", v, f[sub_mesh_f_ids])  
```

```python
import numpy as np  
import polyscope as ps  
import gpytoolbox as gpy  
  
v, f = gpy.read_mesh("goathead.obj")  
  
  
def boundary_triangles(F):  
    # Compute boundary edges.  
    bdry_edges = gpy.boundary_edges(F)  
  
    # Find all triangles that contain both vertices of a boundary edge.  
    # HINT: Look at the documentation of the `where` or `nonzero` function in    # NumPy.    bdry_tri_list = []  
    for ei in range(bdry_edges.shape[0]):  
        e = bdry_edges[ei, :]  
        for fi in range(F.shape[0]):  
            f = F[fi, :]  
            if np.nonzero(e[0] == f)[0].shape[0] > 0 and np.nonzero(e[1] == f)[0].shape[0] > 0:  
                bdry_tri_list.append(fi)  
  
    return np.array(bdry_tri_list)  
  
  
boundary_triangle = boundary_triangles(f)  
print(boundary_triangle)  
print(len(boundary_triangle))  
unique_boundary_triangle = np.unique(boundary_triangle)  
print(unique_boundary_triangle)  
print(len(unique_boundary_triangle))  
  
ps.init()  
ps_mesh = ps.register_surface_mesh("mesh", v, f,  
                                   color=np.array([0, 91, 255]) / 255,  
                                   edge_width=0.3,  
                                   edge_color=[1, 1, 1],  
                                   smooth_shade=True,  
                                   # material="normal"  
                                   )  
  
ps_bnd_triangle = ps.register_surface_mesh("bnd_triangle", v, f[unique_boundary_triangle],  
                                           # color=np.array([0, 91, 255]) / 255,  
                                           edge_width=0.3,  
                                           edge_color=[1, 1, 1],  
                                           smooth_shade=True,  
                                           # material="normal"  
                                           )  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("none")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("shadow_only")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.8)  # 这个数值也可以设置很大  
ps.set_up_dir("z_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('y_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706170045.png]]

![[Pasted image 20260706170101.png]]

# 8 008_normals

## 1 每个面法线

```python
import numpy as np  
import polyscope as ps  
import gpytoolbox as gpy  
  
v, f = gpy.read_mesh("spot_low_resolution.obj")  
f_normals = gpy.per_face_normals(v, f)  
  
ps.init()  
ps_spot = ps.register_surface_mesh("spot", v, f,  
                                   color=np.array([0, 91, 255]) / 255,  
                                   edge_width=0.3,  
                                   edge_color=[1, 1, 1],  
                                   smooth_shade=True,  
                                   # material="normal"  
                                   )  
  
ps_spot.add_vector_quantity("per-face normals", f_normals, defined_on="faces", enabled=True)  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("none")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("shadow_only")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.8)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706171305.png]]

## 2 每个顶点的法线
[sgi-introduction-course/008_normals/008_normals.md at main · odedstein/sgi-introduction-course](https://github.com/odedstein/sgi-introduction-course/blob/main/008_normals/008_normals.md)

```python
import numpy as np  
import polyscope as ps  
import gpytoolbox as gpy  
  
v, f = gpy.read_mesh("spot_low_resolution.obj")  
v_normals = gpy.per_vertex_normals(v,f)  
  
ps.init()  
ps_spot = ps.register_surface_mesh("spot", v, f,  
                                   color=np.array([0, 91, 255]) / 255,  
                                   edge_width=0.3,  
                                   edge_color=[1, 1, 1],  
                                   smooth_shade=True,  
                                   # material="normal"  
                                   )  
  
ps_spot.add_vector_quantity("per-vertex normals", v_normals, defined_on="vertices", enabled=True)  
  
ps.set_view_projection_mode("perspective")  # orthographic 正交投影   perspective 透视投影  
# ps.set_navigation_style("none")  # ['turntable','free','planar','none','first_person']  
ps.set_ground_plane_mode("shadow_only")  # ['none','tile','tile_reflection','shadow_only']  
# ps.set_ground_plane_height(-0.001)  # 这两行有用  
ps.set_shadow_blur_iters(3)  # 模糊的程度，这个数值可以设置很大  
ps.set_shadow_darkness(0.8)  # 这个数值也可以设置很大  
ps.set_up_dir("y_up")  # 这个和设置视角会冲突，因此在添加视角参数时，这一行要注释掉  
ps.set_front_dir('z_front')  # 这两行有用  
ps.set_SSAA_factor(4)  
ps.show()
```

![[Pasted image 20260706171419.png]]

