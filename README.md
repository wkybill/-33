# remove_tan_kah_kee_only

本仓库提供一个可在 **VS Code / Jupyter** 直接运行的 Notebook：`remove_tan_kah_kee_only.ipynb`，用于**仅删除船体上的 `TAN KAH KEE` 字样**，并尽量保持其他文字、标线、设备细节、海浪纹理与船体原有蓝色不变。

## 1. 目标与约束
- 仅处理目标文本：`TAN KAH KEE`（大小写不敏感）。
- 非目标区域尽量保持像素外观不变，尤其是蓝色船体。
- 输出视频分辨率、帧率与输入一致。
- 不通过裁剪或缩放规避问题。
- 尽量减少闪烁、拖影、色偏与涂抹痕迹。

## 2. 仓库内容
- `remove_tan_kah_kee_only.ipynb`：完整处理流程 Notebook
- `requirements.txt`：Python 依赖
- `媒体1.mp4`：输入视频
- `debug/`：调试产物目录（运行后自动生成）
- `temp/`：临时目录（运行后自动生成）

## 3. 安装
### 3.1 Python 依赖
建议使用 Python 3.10+：

```bash
pip install -r requirements.txt
```

### 3.2 外部工具
#### tesseract（必需，负责 OCR 验证）
- macOS: `brew install tesseract`
- Ubuntu: `sudo apt-get install tesseract-ocr`
- Windows: `choco install tesseract` 或手动安装后加入 PATH

#### ffmpeg（推荐，负责复用原音轨）
- macOS: `brew install ffmpeg`
- Ubuntu: `sudo apt-get install ffmpeg`
- Windows: `choco install ffmpeg`

> 若 `ffmpeg` 不可用，Notebook 会保留无声输出并给出告警，不会中断。
>
> 若 `tesseract` 不可用，Notebook 同样不会中断，但默认**不会执行修复导出**，以避免误删。安装后重新运行 Export 即可。

## 4. 运行顺序
请严格按 Notebook 内的章节顺序执行：
1. Quick Start
2. Setup
3. CONFIG
4. Metadata
5. Initial ROI
6. Candidate + OCR Validation
7. Tracking
8. Mask Refinement
9. Inpaint + Blue Preservation
10. Temporal Consistency
11. Export
12. Evaluation
13. Troubleshooting

## 5. 技术路线说明
Notebook 按以下三层约束实现“仅目标文本”删除：

### A. 候选区域检测
- 在用户框定的船体 ROI 内，使用 **HSV 低饱和高亮白字筛选**。
- 结合 **灰度自适应阈值** 与边缘增强。
- 使用连通域筛选候选框，排除噪声区域。

### B. OCR 文本验证（强约束）
- 对候选区域调用 `pytesseract` 做 OCR。
- 对识别结果做归一化与相似度计算。
- 只有当识别结果与 `TAN KAH KEE` 高相似时才允许通过。

### C. 几何与时序一致性约束
- 使用模板匹配做跨帧跟踪。
- 若某帧 OCR 暂时失败，但前几帧轨迹稳定且跟踪分数足够高，允许短时沿用历史轨迹。
- 多候选同时出现时，只保留与历史轨迹最一致且 OCR 最匹配的一项。

> 结论：**没有通过 OCR + 轨迹双验证的区域，一律禁止修复。**

## 6. 关键参数
Notebook 的 `CONFIG` 单元集中管理所有参数，重点包括：

- `TARGET_TEXT = "TAN KAH KEE"`
- `OCR_SIM_THRESHOLD`
- `MASK_MAX_AREA_RATIO`
- `FEATHER_PIXELS`
- `INPAINT_RADIUS`
- `TEMPORAL_STRENGTH`
- `DEBUG_EVERY_N_FRAMES`
- `ENABLE_COLOR_GUARD = True`
- `ENABLE_FAILSAFE_BYPASS = True`

另有一些推荐关注参数：
- `TRACK_CONFIDENCE_THRESHOLD`
- `TRACK_ONLY_MAX_FRAMES`
- `COLOR_GUARD_DELTA_THRESHOLD`
- `COLOR_GUARD_HARD_LIMIT`

## 7. 调试输出
Notebook 会在 `debug/` 下保存：
- 每 N 帧：
  - `original.png`
  - `candidates.png`
  - `mask.png`
  - `repaired.png`
  - `comparison.png`
- `debug_log.csv`：逐帧记录
  - 是否通过 OCR
  - OCR 相似度
  - 是否执行修复
  - 掩膜面积
  - 颜色差指标
  - 失败原因
  - 跟踪分数

## 8. 导出机制
- 先输出无声临时视频到 `temp/output_no_tan_kah_kee_silent.mp4`
- 再尝试使用 ffmpeg 复用原音轨
- 若复用失败，保留无声输出并复制为最终输出：`output_no_tan_kah_kee.mp4`

## 9. 验收标准
请至少抽查 100 帧，确认：
1. 仅 `TAN KAH KEE` 被去除；
2. 其他元素无明显误删；
3. 船体蓝色无明显整体偏色；
4. 连续播放无明显闪烁跳变。

Notebook 的 **Evaluation** 单元可导出 100 帧对比图到 `debug/review_samples/`，便于人工抽查。

## 10. 推荐调参顺序（若结果未达标）
请按以下顺序调参，不要一次改太多：

1. **先调 OCR 阈值**
   - 误删其他文字：提高 `OCR_SIM_THRESHOLD`
   - 漏检目标文字：适度降低 `OCR_SIM_THRESHOLD`

2. **再调掩膜参数**
   - 掩膜过大：降低 `MASK_MAX_AREA_RATIO`
   - 边缘太硬：适度提高 `FEATHER_PIXELS`
   - 掩膜笔画缺失：检查 ROI 是否过小，并适度调整候选筛选

3. **再调时序参数**
   - 闪烁明显：小幅提高 `TEMPORAL_STRENGTH`
   - 拖影明显：小幅降低 `TEMPORAL_STRENGTH`

4. **最后调颜色保护**
   - 若蓝色不稳定：保持 `ENABLE_COLOR_GUARD=True`
   - 若局部颜色仍偏差较大：降低 `INPAINT_RADIUS`，并结合更严格的 OCR / 掩膜约束

## 11. 常见报错
### 11.1 `未检测到 tesseract`
说明 OCR 环境未配置。请先安装 tesseract 并确保命令行可直接执行：

```bash
tesseract --version
```

### 11.2 `未检测到 ffmpeg`
说明无法自动复用原音轨。请安装 ffmpeg，并确保命令行可直接执行：

```bash
ffmpeg -version
```

### 11.3 `ROI 选择失败`
如果 `plt.ginput` 在当前前端不可用，请直接在 `CONFIG['INITIAL_ROI']` 中手动填写 `(x, y, w, h)`。

### 11.4 `无法创建 VideoWriter`
通常是本机 OpenCV 编码器支持不足。可尝试：
- 更新 OpenCV
- 在本机安装常见编码器
- 使用桌面版 Python / VS Code 本地环境重新运行

## 12. 使用建议
- 先在 Initial ROI 中尽量只框住目标字样附近的船体区域。
- 先执行到 Candidate / Mask 预览，确认“只覆盖字形笔画”。
- 再开启 `RUN_EXPORT = True` 处理整段视频。
- 导出后务必用 Evaluation 抽查 100 帧。
