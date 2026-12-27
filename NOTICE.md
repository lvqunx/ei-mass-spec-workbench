# 权利与第三方说明 / Notices

## 软件代码许可范围

本项目作者授权自己拥有权利的软件代码（HTML、CSS、JavaScript 及相关项目文档）采用根目录 `LICENSE` 的 MIT 许可证。该授权不扩大到第三方素材或第三方软件。

网页的作者照片、捐赠收款二维码、QQ群二维码、相关标识、银行账号、邮箱、群号及其他个人信息属于作者明确提供用于项目介绍、联系和捐赠的内容，**不属于 MIT 软件代码授权范围**。各品牌、标志及二维码中承载的其他权利仍归其权利人；请勿将个人信息或收款素材冒用为自己的身份或收款方式。基于软件代码开发及再发布时，请删除或替换这些个人内容。

The MIT License applies to the software code and its documentation only. The author's photograph, donation and community QR images, personal payment and contact details, and third-party trademarks are not licensed under MIT. No right to impersonate the author or use the personal payment details for unrelated purposes is granted.

## 运行时第三方组件

本仓库不内置这些组件，首次图像识峰时，浏览器才会按需下载其上游发行的资源。第三方组件遵守各自的许可与声明，而非本项目的 MIT 许可证。

| 组件 | 许可或权利声明 | 上游资料 |
|---|---|---|
| OpenCV.js 4.10.0 | Apache-2.0（OpenCV 4.5.0 及以后） | [OpenCV license](https://opencv.org/license/) |
| Tesseract.js 5.x | Apache-2.0 | [Tesseract.js license](https://github.com/naptha/tesseract.js/blob/master/LICENSE.md) |
| Tesseract.js-core / OCR language data | 上游 Tesseract 相关项目许可，底层第三方组件遵循其各自声明 | [Tesseract.js-core](https://github.com/naptha/tesseract.js-core)、[Tesseract](https://github.com/tesseract-ocr/tesseract)、[Tesseract language data](https://github.com/tesseract-ocr/tessdata_best) |

实际运行按需使用 OpenCV 官方文档 CDN（docs.opencv.org）和 jsDelivr CDN（cdn.jsdelivr.net）。若自行重新打包这些依赖，应另外遵守对应版本的许可与归属说明。

## 科学资料与限定

自然同位素丰度的参考来源：[CIAAW Isotopic Abundances](https://www.ciaaw.org/isotopic-abundances.htm)。结构风险与机理相关的进一步资料链接已保留在源代码和界面相应说明中，仅为参考引用。

仓库不包含 NIST、MassBank 等实测谱数据库，也不包含任何受限谱库的下载记录、用户实测谱图或独立盲测数据。结构候选由规则枚举产生，理论强度用于辅助解释而非实验鉴定。
