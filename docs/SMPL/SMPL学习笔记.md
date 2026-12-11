
[JunukCha/textured_smpl](https://github.com/JunukCha/textured_smpl)
SMPL纹理

[SMPL基础 | Modesty.](https://toddy110.github.io/2025/09/19/SMPL%E5%9F%BA%E7%A1%80/)
[autocyz/smpl_understand: understand about SMPLmodel（http://smpl.is.tue.mpg.de/downloads）](https://github.com/autocyz/smpl_understand)



[IsshikiHugh/LearningHumans: Code snippets for understanding common techniques for virtual humans.](https://github.com/IsshikiHugh/LearningHumans)
smpl相关的讲解，很有用



|                                                                                                                                                                                                                                   |                                      |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| [ETS-BodyModeling/ImplicitParametricAvatar](https://github.com/ETS-BodyModeling/ImplicitParametricAvatar)                                                                                                                         | ![[Pasted image 20261211123011.png]] |
| [kumori97/UBSP-Net](https://github.com/kumori97/UBSP-Net)                                                                                                                                                                         |                                      |
| [kumori97/neck-and-shoulder-measurement](https://github.com/kumori97/neck-and-shoulder-measurement)**Non-contact rapid neck socket depth and shoulder width measurement for pillow design**                                       |                                      |
| [autocyz/2DJoint-3DSMPL: mapping 2D person joints to 3D SMPL model](https://github.com/autocyz/2DJoint-3DSMPL)                                                                                                                    |                                      |
| [igamenovoer/smplx-toolbox: Developer utilities for SMPL-X human parametric model: optimization, objective generation, visualization, and format conversion for DCC tools](https://github.com/igamenovoer/smplx-toolbox)SMPL-X工具箱 |                                      |
| [SoroushMehraban/Tutorial-Human-Parametric-Models: CSC2503 Tutorial: Human Parametric Models](https://github.com/SoroushMehraban/Tutorial-Human-Parametric-Models)CSC2503 Tutorial: Human Parametric Models                       |                                      |
| [Anirudh257/Render-SMPL-X-mesh-on-system-without-GPU](https://github.com/Anirudh257/Render-SMPL-X-mesh-on-system-without-GPU)                                                                                                     |                                      |
| [Anirudh257/Render-SMPL-X-mesh-on-system-without-GPU](https://github.com/Anirudh257/Render-SMPL-X-mesh-on-system-without-GPU)                                                                                                     |                                      |
| [changken/bev_smpl_skeleton](https://github.com/changken/bev_smpl_skeleton)                                                                                                                                                       |                                      |
| [JunukCha/textured_smpl](https://github.com/JunukCha/textured_smpl)                                                                                                                                                               | ![[Pasted image 20261211125136.png]] |
| [gcbellys/RVH_SMPLHD_FitPure](https://github.com/gcbellys/RVH_SMPLHD_FitPure)                                                                                                                                                     |                                      |


## 1 AMASS


|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                      |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| [Pallab38/amass_SMPL: AMASS Tutorial focused on SMPL](https://github.com/Pallab38/amass_SMPL)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |                                      |
| [Ceveloper/AMASS-skeleton-to-SMPL: Convert AMASS-format 3D joint sequences to SMPL meshes. via optimization. For Human Motion Prediction.](https://github.com/Ceveloper/AMASS-skeleton-to-SMPL)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                      |
| [Jacobs-University/ICCV---AMASS---Archive-of-Motion-ICCV---AMASS---Archive-of-Motion-Capture-as-Surface-Shapes: Deep Learning Computer Vision models depend on massive datasets for their advance computations. There are multiple human motion capture datasets available which serves the purpose of doing the base computations but lack to be the ideal dataset in two major ways. Either, the datasets are very small and are constrained to only particular motion or the output generated by these datasets is not natural, that is, it’s not true to our humane movements. These problems are solved by AMASS (Archive of Motion Capture as Surface Shapes) which generates highly versatile SMPL (Multi Person Linear Model) model outputs which includes standard skeletal representation and a full surface body mesh. The MoSh algorithm which is used to generate the output is modified to incorporate the soft tissue dynamics and renamed to MoSh++. The dataset is then made richer by adding data from datasets like DMPL (Dynamic SMPL) and MANO (Hand Model with Articulated and Non-rigid Deformations). AMASS is able to generate output which is compatible with recent graphics engines, game engines and animations requirements.](https://github.com/Jacobs-University/ICCV---AMASS---Archive-of-Motion-ICCV---AMASS---Archive-of-Motion-Capture-as-Surface-Shapes) | ![[Pasted image 20261211130234.png]] |






## 2 拟合扫描人体

### 2.1 设置姿态参数

```python
A_pose_np = np.zeros((1, 72))
A_pose_np[:, 3 * 1 + 2] = 0.1  # 右腿长开
A_pose_np[:, 3 * 2 + 2] = -0.1  # 左腿长开

A_pose_np[0, 3 * 1 + 1] = 0.3  # 右腿沿大腿轴线旋转 
A_pose_np[0, 3 * 2 + 1] = -0.3  # 左腿沿大腿轴线旋转 

A_pose_np[0, 3 * 13 + 2] = -0.2  # 左手
A_pose_np[0, 3 * 14 + 2] = 0.2  # 右手
A_pose_np[0, 3 * 16 + 2] = -0.8  # 左臂
A_pose_np[0, 3 * 17 + 2] = 0.8  # 右臂
```





### 2.2 保存拟合参数
```python
import json

with open("result_betas.json", "w") as fp:
    json.dump(
        {"betas": betas.detach().cpu().numpy().tolist()},
        fp,
        sort_keys=True,
        indent=4,
        ensure_ascii=False
    )

result_poses = poses.detach().cpu().numpy()
with open("result_poses.json", "w") as fp:
    json.dump(
        {"poses": poses.detach().cpu().numpy().tolist()},
        fp,
        sort_keys=True,
        indent=4,
        ensure_ascii=False
    )

with open("result_trans.json", "w") as fp:
    json.dump(
        {"trans": trans.detach().cpu().numpy().tolist()},
        fp,
        sort_keys=True,
        indent=4,
        ensure_ascii=False
    )
```

### 2.3 加载拟合参数

```python
import json

with open("result_poses.json", "r", encoding="utf-8") as fp:
    result_poses = json.load(fp)

with open("result_betas.json", "r", encoding="utf-8") as fp:
    result_betas = json.load(fp)

with open("result_trans.json", "r", encoding="utf-8") as fp:
    result_trans = json.load(fp)

result_poses = result_poses["poses"]
result_betas = result_betas["betas"]
result_trans = result_trans["trans"]
```