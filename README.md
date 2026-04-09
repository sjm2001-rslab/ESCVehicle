# ESCVehicle
ESCVehicle: A Drone-based Visible-Infrared Vehicle Benchmark with Extensive Scene Coverage [(paper)](https://ieeexplore.ieee.org/document/11358942)

## Abstract
UAV-based vehicle detection aims to efficiently identify and distinguish vehicle targets from aerial remote sensing imagery, and has been widely applied in areas such as traffic management and emergency response. However, existing datasets often suffer from limited scene diversity and insufficient environmental complexity, making it challenging to effectively train and comprehensively evaluate multimodal algorithms under real world complex scenarios. To address this limitation, we introduce ESCVehicle, the first visible-infrared vehicle detection dataset with extensive scene coverage captured by drones. The dataset comprises 10,727 pairs of aligned visible and infrared images, over 360,000 finely annotated rotated bounding boxes, and spans seven vehicle categories, nine representative scene types, and typical day-night periods. Data collection was conducted under both natural and adverse weather conditions, offering rich and comprehensive data support for vehicle detection and classification tasks. In addition, to tackle the challenges of robust detection in complex environments, we propose a novel Cross-Modal Complex Scene Vehicle Detection framework (C<sup>2</sup>-VeD). The framework incorporates an Adaptive Feature Enhancement Convolution (AFEConv), which focuses on distinguishing target features from complex background patterns. By employing feature selection and channel reorganization mechanisms, AFEConv enhances the representation of target-relevant features while suppressing background interference. Furthermore, a Cross-Modal Context Aware Fusion (CM-CAF) module is introduced to model the spatial dependencies of local features through cross-modal fusion and spatial context awareness, thereby reinforcing the complementarity between modalities and improving detection accuracy and robustness. Experimental results on the ESCVehicle dataset demonstrate that the proposed framework achieves superior performance under various complex scene conditions. 


## Dataset
A comprehensive drone-based vehicle detection dataset is essential for advancing research in related fields. To address this need, we present the Visible-Infrared Vehicle Dataset with Extensive Scene Coverage (ESCVehicle), which expands the dataset’s coverage to a broader range of scenes, i.e., building, parking lot, road, tree covered, rain, fog, snowfield, lakes nearby and hills accompanied by detailed annotations, and is specifically designed to support vehicle detection tasks in complex and diverse environments. Furthermore, we select seven vehicle categories of frequent interests in drone applications, i.e., car, suv, truck, bus, van, freight car and construction vehicle. We carefully annotated more than 360,000 oriented bounding boxes of object instances from these categories. 

### Scene sample
![预览图](scene_sample.png)

### Vehicle sample
![预览图](vehicle_sample.png)

## Data download
You can directly download the dataset from here.

- [Google Drive](coming soon...)
- [Baidu Yun](https://pan.baidu.com/s/1_Ahx2ji8jpbQhDv78J97tA?pwd=1109)

### Dataset Split

To ensure temporal consistency and avoid data leakage, the dataset is split on a per-sequence basis. Specifically, each image sequence is divided into training, validation, and test subsets according to a predefined ratio.

All frames within a sequence are partitioned proportionally, rather than randomly sampling images across different sequences. This strategy preserves the continuity and structural coherence of each sequence while preventing overlap between subsets.

## Code
The implementation code is currently being organized and will be released publicly in the near future.

## Citation
If you use this data for your research, please consider citing:
```
@article{song2026escvehicle,
  author={Song, Jiamin and Zhang, Nan and Wang, Zhenhao and Tian, Tian},
  journal={IEEE Transactions on Geoscience and Remote Sensing}, 
  title={ESCVehicle: A Drone-Based Visible–Infrared Vehicle Benchmark With Extensive Scene Coverage}, 
  year={2026},
  volume={64},
  pages={1-16},
  doi={10.1109/TGRS.2026.3655959}}
```

related work:
```
@article{zhang2025omni,
  title={Omni-Scene Infrared Vehicle Detection: An Efficient Selective Aggregation approach and a unified benchmark},
  author={Zhang, Nan and Chai, Borui and Song, Jiamin and Tian, Tian and Zhu, Pengfei and Ma, Jiayi and Tian, Jinwen},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  volume={223},
  pages={244--260},
  year={2025},
  publisher={Elsevier}
}
```
## Any question

This dataset is independently collected and annotated by the authors for research purposes only.
All data are obtained from publicly accessible environments.

If any content in this dataset is found to involve privacy concerns or potential infringement, please contact the authors promptly. We will take immediate actions, including modification or removal of the relevant data.

If you have any other questions or suggestions, please feel free to contact us. 

Email to: [Jiamin Song](mailto:sjm2001@hust.edu.cn) or [Tian Tian](mailto:ttian@hust.edu.cn) or [Zhenhao Wang](mailto:18863621407@163.com).
