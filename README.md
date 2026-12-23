# AIMNet · Molecular property prediction

An experimental adaptation of [AIMNet](https://github.com/aiqm/aimnet) for predicting molecular properties from atomic coordinates and element identities. The project explored attention and training changes to the original model.

## Explore the implementation

Start with [geometry optimization](examples/geometry_optimization.ipynb) for a worked example. The default branch contains model definitions, YAML configurations, and pretrained weights. It does not include a standalone training script for the attention experiment.

| Component | Role |
| --- | --- |
| [Modules](aimnet/modules.py) | Build atomic environment features and update atom representations. |
| [Models](aimnet/models.py) | Map representations to multiple outputs and combine ensemble members. |
| [Loaders](aimnet/loaders.py) | Construct models from YAML and load checkpoint weights. |
| [Pretrained assets](aimnet/pretrained/aimnet) | Inspect the configuration and weights for each fold. |

<img width="548" alt="AIMNet experiment figure" src="https://github.com/user-attachments/assets/23146da0-e1e4-4f1c-b751-925d2027cd4a">

See the [license](LICENSE) and [original implementation](https://github.com/aiqm/aimnet) for attribution.
