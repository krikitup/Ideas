# 🎨 Open Multimodal Rigging & Animation Pipelines  
Two open projects designed to bridge vision → rigging → animation workflows, fully reproducible and open-source.

---

## 🧍 Project A — 2D → 3D Rigged Mesh

### 📈 Flow Overview
![3D Rigging Pipeline](https://www.mdpi.com/applsci/applsci-15-10372/article_deploy/html/images/applsci-15-10372-g001.png)
![Human Mesh Reconstruction](https://pub.mdpi-res.com/electronics/electronics-14-02362/article_deploy/html/images/electronics-14-02362-g001.png)

### ⚙️ Steps
1. **Input:** single or few RGB images of a person.  
2. **Detection & Pose:** use YOLO/MMPose for 2D joints + bounding boxes.  
3. **Segmentation (optional):** extract person silhouette (U²-Net, SAM2).  
4. **3D Mesh Regression:** infer SMPL- or STAR-based mesh (ROMP, PARE).  
5. **Rig Generation:** align skeleton, auto-skin mesh (via Blender Rigify or PyTorch3D).  
6. **Export:** GLB / FBX + JSON joints metadata.  
7. **(Optional)** add text or video-based motion conditioning (OpenCLIP, MotionGPT).

### 🧰 Open Tools
| Stage | Tools |
|-------|-------|
| Detection | MMPose / MediaPipe / YOLOv8 |
| Segmentation | U²-Net / SAM2 / RITM |
| 3D Mesh | ROMP / PARE / HybrIK / STAR |
| Rigging | Blender (headless) / Rigify / PyTorch3D / trimesh |
| Conditioning | OpenCLIP / T2M-GPT / MotionGPT |
| Export | GLB (pygltflib), FBX (Blender), JSON (custom) |

### 🧪 Output
- Textured 3D mesh with skeleton  
- Rig weights for deformation  
- Motion clips or static poses  
- Optional CLIP-conditioned ranking  

---

## 🪄 Project B — 2D Image → 2D Animation Rig

### 🎞️ Flow Overview
![2D Rigging Pipeline](https://pixune.com/wp-content/uploads/2025/05/Rigging-and-Skinning-Pipeline-for-Characters-3-1030x515.jpg)
![2D Animation Process](https://animotionsstudio.com/wp-content/uploads/2024/09/2D-Animation-Pipeline-1024x399.jpg)

### ⚙️ Steps
1. **Input:** single PNG/JPG of character/person.  
2. **Segmentation:** isolate parts (head, torso, limbs).  
3. **Pose Estimation:** detect 2D keypoints (MMPose, MediaPipe).  
4. **Triangulated Mesh:** Delaunay sampling on each part polygon.  
5. **Skinning Weights:** inverse-distance or biharmonic weighting.  
6. **Bone Graph:** auto-generate skeleton hierarchy.  
7. **Animation Driver:** use live 2D pose sequence or keyframes.  
8. **Export:** Godot `.tscn`, DragonBones JSON, or web viewer (PixiJS/Three.js).

### 🧰 Open Tools
| Stage | Tools |
|-------|-------|
| Segmentation | RITM / U²-Net / SAM2 |
| Keypoints | MMPose / MediaPipe |
| Mesh & Skinning | OpenCV / scipy.spatial.Delaunay / shapely |
| Rigging & Animation | Godot 4 Skeleton2D / Polygon2D, Synfig, OpenToonz |
| Export | Godot scene / DragonBones JSON / WebGL viewer |

### 🧪 Output
- 2D deformable mesh per body part  
- Rig (bone hierarchy + weights)  
- Live-driven or keyframed animations  
- Fully open, editable in Godot/Synfig  

---

## 🧭 Summary Comparison

| Project | Input | Output | Core Concept | Primary Tools |
|----------|--------|---------|---------------|----------------|
| **A – 2D→3D Rigging** | 1–3 RGB images | 3D rigged mesh | Monocular 3D reconstruction + rigging | MMPose, ROMP, Blender |
| **B – 2D→2D Animation** | Single image | 2D mesh + rig + animation | Auto-skinning & deformation for 2D assets | U²-Net, MMPose, Godot |

---

## 🚀 Recommended Flow
Start with **Project B** (fast visual payoff, no 3D dependencies) → extend to **Project A** for full multimodal 3D capabilities.  

Both share:
- Pose estimation backbone (MMPose / MediaPipe)  
- Segmentation masks  
- Mesh + skinning logic (2D or 3D space)  
- Unified exporter interface  

---

## 📂 Next Steps
- [ ] Scaffold repos: `twod_rig/` & `threed_rig/`  
- [ ] Implement minimal pipeline scripts (`infer_image.py`, `export_godot.py`)  
- [ ] Add sample data + demo notebooks  
- [ ] Integrate simple web viewers for preview  
- [ ] Iterate with motion conditioning (CLIP or MotionGPT)

---

**Made for creators, researchers, and open-source contributors** who want editable, free alternatives to proprietary rigging systems.
