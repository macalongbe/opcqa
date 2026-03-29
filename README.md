# OPC QA - QualifyStar 測試工程手冊

OPC Quality Assurance - 光學鄰近校正品質驗證工具

---

## 1. 測試目標分層

| 層級 | 測試什麼 | 關注重點 |
|------|----------|----------|
| **單元測試** | 各 API 函式 | 參數邊界、錯誤處理 |
| **整合測試** | API 組合流程 | GDD stage 串接 |
| **系統測試** | 完整 runcard 執行 | 輸入→模擬→輸出 |
| **效能測試** | 大圖重用、分散式 | 速度、記憶體 |

---

## 2. 測試用例設計

### 2.1 API 等價類邊界
- 每個 API 的**必填/選填參數**
- **spec 語法**：`<`, `>`, `<=`, `>=`, `not`
- 單位：nm vs. µm（易錯）

### 2.2 幾何場景覆盖

| Pattern | 說明 | 預期結果 |
|---------|------|----------|
| ENDCAP_GOOD | 正常端點覆蓋（50nm）| ✅ PASS |
| ENDCAP_SHORT | 端點不足（20nm）| ❌ FAIL |
| ENDCAP_LONG | 端點過長（100nm）| ❌ FAIL |
| WIDTH_VAR | 多寬度變化（80/100/120/200nm）| 視 spec 而定 |
| LENGTH_VAR | 多長度變化（200/500/1000/2000nm）| 視 spec 而定 |
| ENDCAP_LOOSE | 寬鬆 spec（> 10nm）| ✅ PASS |
| ENDCAP_TIGHT | 嚴格 spec（50nm ±5nm）| 視實際覆蓋值 |

### 2.3 預期結果矩陣

| Pattern | 尺寸 (nm) | Endcap (nm) | Spec | 預期結果 |
|---------|----------|--------------|------|----------|
| GOOD | 500×100 | 50 | Cst()<110 | ✅ PASS |
| SHORT | 500×100 | 20 | Cst()>20 | ❌ FAIL |
| LONG | 500×100 | 100 | Cst()<100 | ❌ FAIL |
| LOOSE | 500×100 | 30 | Cst()>10 | ✅ PASS |
| TIGHT | 500×100 | 50 | 45<=Cst()<=55 | ✅ PASS |
| W80 | 80×100 | 50 | Cst()<110 | ✅ PASS |
| W100 | 100×100 | 50 | Cst()<110 | ✅ PASS |
| W120 | 120×100 | 50 | Cst()<110 | ✅ PASS |
| W200 | 200×100 | 50 | Cst()<110 | ✅ PASS |

---

## 3. 測試資料準備

### 3.1 GDS/OAS 測試檔
- 使用 gdstk 生成已知尺寸的 layout
- 標記每個 polygon 的預期座標
- 建立「金手指」參考結果

### 3.2 Model 測試檔
- 正常模型
- 極端參數模型
- 破壞性模型（模擬錯誤輸入）

### 3.3 Gauge 檔
- 合法範圍內的 gauge
- 邊界值 gauge（exactly at spec limit）
- 超出範圍的 gauge

---

## 4. API 測試覆蓋矩陣

### 4.1 QStar_API（檢查類）

| API | 測試重點 | 边界條件 |
|-----|----------|----------|
| `endcap` | 端點覆蓋距離 | spec = 0, 臨界值, 超大值 |
| `NILS_check` | NILS 檢查 | 臨界曝光劑量 |
| `ILS_check` | ILS 檢查 | 直線性臨界 |
| `AF_check` | 槼焦檢查 | 最佳/離焦 |
| `meas_cdv` | CD 變異測量 | 最小/最大 CD |
| `PVBAND/pvband` | Process Window | 边界曝光/離焦組合 |
| `pinch` | 夾頸檢測 | 臨界寬度 |
| `bridge` | 橋接檢測 | 臨界間距 |
| `MEAS_EPE` | EPE 測量 | 各種 jog 情況 |
| `xor_check` | XOR 差異檢測 | 完全匹配/局部差異 |

### 4.2 CStar_API（模型類）

| API | 測試重點 |
|-----|----------|
| `set_model` | 模型設置、target_base |
| `set_simulator` | 模擬器參數 |

### 4.3 Rule_Repair_API（修復類）

| API | 測試重點 |
|-----|----------|
| `set_speedup_prms` | 加速參數 |
| `set_brief_mrc_prms` | Brief MRC 修復 |
| `set_full_mrc_prms` | Full MRC 修復 |
| `set_move_mode_prms` | 移動模式 |
| `set_repair_limit_prms` | 修復限制 |

---

## 5. 自動化測試框架

```python
# test_framework.py
import subprocess
import sqlite3
import os

class QualifyStarTestRunner:
    def __init__(self, runcard_path, output_dir):
        self.runcard = runcard_path
        self.output = output_dir
    
    def run_test(self, test_name, expected_pass):
        """執行單一測試並驗證結果"""
        # 1. 執行 runcard
        result = subprocess.run(
            ['go_qstar', '-r', self.runcard, '-n', '4'],
            capture_output=True
        )
        
        # 2. 解析 SQLite 輸出
        db_path = os.path.join(self.output, 'output.db')
        conn = sqlite3.connect(db_path)
        cursor = conn.cursor()
        
        # 3. 取得測試結果
        cursor.execute("SELECT result FROM defects WHERE test=?", (test_name,))
        actual_pass = cursor.fetchone()[0] == 'PASS'
        
        # 4. 斷言
        return actual_pass == expected_pass

# 使用範例
runner = QualifyStarTestRunner('runcard_endcap.yml', './output')
assert runner.run_test('endcap_good', expected_pass=True)
assert runner.run_test('endcap_short', expected_pass=False)
```

---

## 6. 回歸測試策略

每次產品更新（vA_2024.07_x）需確認：
- [ ] 既有功能不受影響
- [ ] 新增 API 向後相容
- [ ] Feature toggle 組合正確
- [ ] 舊有 runcard 仍可正常執行

### 版本回歸清單

| 版本 | 更新內容 | 需回歸項目 |
|------|----------|------------|
| vA_2024.07_6 | 最新版 | 全部 |

---

## 7. 常見錯誤陷阱

| 陷阱 | 說明 | 避免方式 |
|------|------|----------|
| Spec 語法錯誤 | `Cst()<` vs `Cst() <`（空格）| 嚴格遵循文件格式 |
| 單位搞混 | nm 當 µm 輸入 | 明確標注單位 |
| Layer 對應錯誤 | target_layer vs ref_layer 搞反 | 雙人審查 |
| 分組 threshold 重疊 | group 邊界值重複 | 確認邊界不重疊 |
| Model 版本不符 | SimStar 版本與 model.yml 不匹配 | 記錄版本組合 |

---

## 8. 工具鏈

- [QualifyStar CREATOR](https://www.amegadac.com) - OPC 驗證引擎
- [SimStar](https://www.amegadac.com) - 光刻模擬模型
- [gdstk](https://github.com/heitzmann/gdstk) - GDSII 布局生成 Python 函式庫

---

## 9. 建議工作流程

1. **建立測試案例庫**（Excel/Notion）
2. **自動化 GDS 生成**（用 gdstk）
3. **建立 CI/CD 流程**（每次 commit 跑 regression）
4. **建立 Bug tracking**（記錄失敗案例）

---

## 10. 聯繫

- 產品：AMEGADAC QualifyStar
- 版本：vA_2024.07_6
- 授權：需要 AMEGADAC 有效授權
