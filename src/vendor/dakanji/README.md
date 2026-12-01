# DaKanji 单字识别模型（手写识别）

- 来源：https://github.com/CaptainDario/DaKanji-Single-Kanji-Recognition release v2.0（MIT 许可，见 LICENSE.txt）
- `char_classifier.onnx`：release 资产 char_classifier_onnx.zip（int8 量化）；`labels.txt`：char_classifier_labels.zip，6507 个字（汉字、平假名、片假名），顺序即输出下标
- 输入：灰度图 (1,1,H,W)，任意尺寸，黑底白字（笔迹为 1）；输出 probs (1,6507)
- 作者要求的署名：Character recognition powered by machine learning from Dariyooo (DaAppLab)
