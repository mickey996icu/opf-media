## 关联商品与数据 PR / Target Product & Companion Data PR

- **商品标识 / Product ID**: `gtin:`
- **关联数据仓 PR（后合入）/ Companion `opf-data` PR (merge second)**:

## 自检清单 / Pre-Merge Checklist

> 📸 审稿红线与特殊包装裁图细则详见 **[《实拍裁图与数据建模实操指南》](https://github.com/mickey996icu/open-packaged-food/blob/main/docs/CAPTURE-AND-MODELING-GUIDE.zh-CN.md)** / **[Label Capture & Data Modeling Guide](https://github.com/mickey996icu/open-packaged-food/blob/main/docs/CAPTURE-AND-MODELING-GUIDE.md)**。

- [ ] **本地媒体校验 / Media Validation**：已运行 `opf validate-media` 且全部通过（内容寻址 `media/<h0:2>/<h2:4>/<sha256>.webp`、`<= 1000px`、无 `EXIF/XMP` 元数据，关键文字清晰可读且无取景裁切残缺）。 / Passed `opf validate-media` (content-addressed WebP, `<= 1000px`, stripped of `EXIF/XMP` chunks, sharp legible text without framing cuts).
- [ ] **功能裁剪与隐私门禁 / Functional-Crop & Privacy Gate**：仅上传局部功能性标签文字裁剪图且 `region` 标注名副其实（环形盒盖须用纯色块遮盖中央商业插画后标 `full_back_label`；无条码的局部品名或净含量文字块须标 `other` 而非 `barcode_net_content`），**严禁整盒正面商业美工封面图**，且不含购买小票、人脸/手部或未打码精确到日的生产/到期批号（可留年月遮日）。 / Cropped functional text regions matching declared `region` only (central artwork on circular lids masked with solid block as `full_back_label`; barcode-free name/net-weight snippets tagged `other`; no front cover art, receipts, faces/fingers, or unredacted day-precision lot inkjets).
- [ ] **合入顺序 / Dual-PR Merge Order**：本 `opf-media` PR 必须**先于**关联的 `opf-data` PR 合入 `main`。 / Merge this `opf-media` PR **FIRST**, before merging the companion `opf-data` PR.
- [ ] **原创与许可声明 / DCO & Open License**：提交包含 `Signed-off-by`（`git commit -s`），裁剪标签图遵循 `CC BY-SA 4.0`。 / Signed-off DCO (`git commit -s`), licensed under `CC BY-SA 4.0`.
