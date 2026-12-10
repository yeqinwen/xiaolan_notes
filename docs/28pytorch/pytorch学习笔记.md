



|                                                                                                                              |     |
| ---------------------------------------------------------------------------------------------------------------------------- | --- |
| [vdorbs/geometry-processing: Basic geometry processing utilities for PyTorch](https://github.com/vdorbs/geometry-processing) |     |



使用pytorch写数字几何处理算法
```python
# ARAP 能量示例：只需写前向
def arap_energy(V, R, edges, weights):
    diff = V[edges[:,0]] - V[edges[:,1]]
    rot = R[edges[:,0]] @ diff.unsqueeze(-1)
    return (weights * (rot.squeeze(-1) - diff).norm(dim=-1)**2).sum()

E = arap_energy(V, R, edges, w)
E.backward()  # 梯度自动出来
```

