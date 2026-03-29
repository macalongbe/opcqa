# OPC QA

OPC Quality Assurance - 光學鄰近校正品質驗證工具

## 概述

本專案用於半導體光刻 OPC（Optical Proximity Correction）驗證，包含：

- QualifyStar API 測試用例
- Endcap 測試模式
- GDS/OAS 測試圖案生成

## 工具鏈

- [QualifyStar CREATOR](https://www.amegadac.com) - AMEGADAC OPC 驗證引擎
- [SimStar](https://www.amegadac.com) - 光刻模擬模型
- gdstk - GDSII 布局生成 Python 函式庫

## 測試模式

| Pattern | 說明 |
|---------|------|
| ENDCAP_GOOD | 正常端點覆蓋 |
| ENDCAP_SHORT | 端點不足（< 20nm）|
| ENDCAP_LONG | 端點過長（> 100nm）|
| WIDTH_VAR | 多寬度變化 |
| LENGTH_VAR | 多長度變化 |

## 快速開始

```bash
# 克隆專案
git clone https://github.com/macalongbe/opcqa.git
cd opcqa

# 執行 QualifyStar 驗證
go_qstar -r runcard.yml -n 4
```

## 授權

AMEGADAC Confidential - 需要有效授權才能使用
