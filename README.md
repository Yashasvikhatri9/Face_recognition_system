# Face Recognition & Scraping System

A robust, high-precision face recognition pipeline built with **InsightFace** (ArcFace/RetinaFace). Optimized for high-density 4K group photos using advanced tiling and NMS.

## 🚀 Key Features

- **Tiling Detection**: Slices 4K images into overlapping grids to detect tiny faces (even in the back rows).
- **One-Shot Learning**: Can recognize a person from just a single manual photo.
- **Robust Scraping**: Automatically extracts, filters, and pads faces from training videos.
- **Database Caching**: Saves profiles to `face_db.npy` for instant loading during testing.
- **RGB Consistent**: Enforced color space consistency for maximum accuracy (distances < 1.0).

## 📁 Structure

- `scrapping.py`: Extracts training faces from videos in `videos/`.
- `pipeline.py`: Main recognition script (supports batch and single-image testing).
- `documentation.md`: Detailed technical guide on models and tuning.
- `dataset/`: Training images (organized by name).
- `test/`: Group photos to be analyzed.
- `output/`: Labeled results.

## 🛠️ Quick Start

### 1. Requirements
Ensure you have the virtual environment active and dependencies installed:
```powershell
pip install insightface onnxruntime-gpu opencv-python tqdm
```

### 2. Scraping (Optional)
If you have training videos in `videos/`:
```powershell
python scrapping.py
```

### 3. Running Recognition
**Batch Mode** (Process everything in `test/`):
```powershell
python pipeline.py
```

**Single Image Mode** (Fast testing):
```powershell
python pipeline.py "test/your_image.jpg"
```

**Force Rebuild Database**:
```powershell
python pipeline.py --rebuild
```

## ⚙️ Tuning for 4K
If faces are being missed in very large photos:
1. Open `pipeline.py`.
2. Ensure `DET_SIZE_TEST` is set to `(4000, 4000)`.
3. Adjusted the `3x3` tiling grid if needed for even more density.
