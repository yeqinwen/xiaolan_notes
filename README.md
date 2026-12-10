
[小蓝笔记网站](https://yeqinwen.github.io/xiaolan_notes/)，使用[MkDocs template](https://github.com/jobindjohn/obsidian-publish-mkdocs)构建，笔记网页保存在[github](https://github.com/yeqinwen/xiaolan_notes)

[pengsida/learning_research: 本人的科研经验](https://github.com/pengsida/learning_research)

## 1 obsidian+github+MkDocs
1. obsidian：记笔记
2. github desktop：将笔记同步到github
3. github：保存笔记文件
4. MkDocs：将笔记发布为网页

**新建的笔记、安装的插件都会同步到github**

## 2 obsidian插件
1. Number Headings：自动标题
2. floating toc：浮动目录
3. code styler：方便保存、显示和复制代码


## 3 注意

1. 图片保存在每个目录下的 `assets`文件夹下；在添加图片时，需要在每个图片前面加上`assets/`，从而确保在obsidian、github和mkdoc网页上都能正常显示！
2.  obsidian设置：文件与链接->链接-> 不勾选“使用wiki链接”(`![[assets/xxx.png]]` → `![](assets/xxx.png)`)；勾选“始终更新内部链接”
3. 在obsidian的插件Number Headings设置里面勾选skip top heading level，这样的话，obsidian里的层级标题与网页上的标题就是一致的。
4. 在将obsidian笔记同步到git时，可以使用两个工具，一个是github自带的github desktop，一个是obsidan的git插件。obsidan的git插件受网络影响比较大，github desktop同步要更好一些！


## 4 obsidian外观设置
obsidian主题：blue topaz

字体：18号

设置仓库图片保存位置：assets

![[Pasted image 20260804110423.png]]


## 5 数字几何处理算法库

1. [libigl](https://libigl.github.io/)
2. [trimesh](https://trimesh.org/)
3. [OpenMesh](https://github.com/nmaxwell/OpenMesh-Python)+ [OpenMesh Python cheat sheet ](https://gist.github.com/zishun/0ba4f7925a1cd1ece890eb4dee4cd81e)
4. [Gpytoolbox](https://gpytoolbox.org/0.2.0/)
5. [Polyscope](https://polyscope.run/py/)
6. [PyVista](https://docs.pyvista.org/)
7. [PyMeshLab](https://pymeshlab.readthedocs.io/en/latest/) +[Pymeshlab使用教程-CSDN博客](https://blog.csdn.net/BoBoZz19/article/details/150527757)
8. [open3D](https://github.com/isl-org/Open3D)
9. [PyMesh](https://pymesh.readthedocs.io/en/latest/)
10. [vedo](https://vedo.embl.es/) 可视化
11. [potpourri3d](https://github.com/nmwsharp/potpourri3d)
12. [Easy3D](https://3d.bk.tudelft.nl/liangliang/software/easy3d_doc/python/index.html)
13. [point-cloud-utils](https://github.com/fwilliams/point-cloud-utils)：重要
14. [Mouette](https://gcoiffier.github.io/mouette/) 重要
15. [meshio](https://github.com/nschloe/meshio) 读取多种类型的 mesh
16. [signedheat3d](https://nzfeng.github.io/signed-heat-docs/py/)：用来快速计算mesh符号距离
17. [triangle](https://github.com/drufat/triangle)：[Triangle](https://rufat.be/triangle/index.html)三角剖分——重要
18. [MeshLib](https://github.com/MeshInspector/MeshLib?tab=readme-ov-file)
19. [MeshUtility](https://github.com/zishun/MeshUtility)
20. [distance3d](https://github.com/AlexanderFabisch/distance3d)：3D距离计算和碰撞检测
21. [py3DViewer](https://github.com/cg3hci/py3DViewer)
22. [pymeshfix](https://github.com/pyvista/pymeshfix)
23. [sdf](https://github.com/sxyu/sdf)
24. [MPI-IS Mesh Processing Library](https://github.com/MPI-IS/mesh)
25. [Mosaic](https://github.com/qnzhou/Mosaic)：将三维模型图片打包成一个大图片
26. [pyacvd](https://github.com/pyvista/pyacvd?tab=readme-ov-file)
27. [mesh_simplification](https://github.com/astaka-pe/mesh_simplification)
28. [hole-filling](https://github.com/kentechx/hole-filling)
29. [visualize-point-clouds](https://github.com/enesgokdemir/visualize-point-clouds)
30. [euclid](https://pypi.org/project/euclid/)
31. [viser](https://github.com/nerfstudio-project/viser)可视化
32. [K3D](https://k3d-jupyter.org/index.html) 可视化
33. [otmanon/simki](https://github.com/otmanon/simkit) 基于物理的动画库
34. [otmanon/skinning](https://github.com/otmanon/skinning) 蒙皮
35. [BlenderToolbox)](https://github.com/HTDerekLiu/BlenderToolbox) 渲染图片
36. [InteractiveComputerGraphics/stark: Stark](https://github.com/InteractiveComputerGraphics/stark) 面料模拟
37. [pyg-team/pytorch_geometric](https://github.com/pyg-team/pytorch_geometric) pytorch 图神经网络模型
38. [zishun/pyqt-meshviewer](https://github.com/zishun/pyqt-meshviewer?tab=readme-ov-file) 可视化
39. [Luo-Yihao/Atom3d](https://github.com/Luo-Yihao/Atom3d)
40. [RichardScottOZ/torchmesh](https://github.com/RichardScottOZ/torchmesh?tab=readme-ov-file) 非常重要
41. [pyvista/pyacvd](https://github.com/pyvista/pyacvd) remesh
42. [JeffreyXiang/CuMesh](https://github.com/JeffreyXiang/CuMesh) pytorch 数字几何处理
43. [ArmanMaesumi/panopti](https://github.com/ArmanMaesumi/panopti) 交互式 3d 可视化——非常重要
44. [steliosploumpis/menpo3d](https://github.com/steliosploumpis/menpo3d)
45. [Examples that use Pygfx — pygfx documentation](https://docs.pygfx.org/stable/_gallery/index.html) pygfx 可视化库
46. [jax-ml/jax](https://github.com/jax-ml/jax)
47. [m3shware/m3sh](https://github.com/m3shware/m3sh) 半边数据结构
48. [pbatoolkit](https://github.com/Q-Minh/PhysicsBasedAnimationToolkit) 物理模拟（软体变形）
49. [signed-heat-python.](https://github.com/nzfeng/signed-heat-python/tree/main) 计算符号热距离
50. [GCoiffier/neural_implicit_lab](https://github.com/GCoiffier/neural_implicit_lab)
51. [zihay/gQuery: gQuery: Fast CPU and GPU-Accelerated Geometry Queries](https://github.com/zihay/gQuery)
