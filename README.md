# Python
__pycache__/
*.py[cod]
venv/
.venv/
.env

# Jupyter
.ipynb_checkpoints/

# Raw and intermediate datasets
data/raw/*
data/interim/*
data/external/*

# Keep folder structure
!data/raw/**/.gitkeep
!data/interim/**/.gitkeep
!data/external/**/.gitkeep

# Generated datasets
data/processed/*.csv

# Trained models
models/checkpoints/
models/final/
*.pkl
*.joblib
*.h5
*.pt
*.pth
*.safetensors

# Outputs
outputs/logs/
outputs/predictions/

# System files
.DS_Store
Thumbs.db