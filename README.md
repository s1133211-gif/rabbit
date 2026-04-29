# 翻牌配對遊戲 - 修改紀錄

## 2025年

### 2025-03-18

#### 1. 單人模式成績顯示修復
- **問題**: 單人模式時，分數沒有正確顯示和累加
- **原因**: 單人模式使用了 `score1` 而不是 `score`
- **修復**: 在 `checkMatch()` 函數中判斷模式，分別更新對應的分數變數
- **修改位置**: `makeAIMove()` ~ `checkMatch()` 函數

```javascript
// 修改前
if (isMatch) {
    card1.matched = true;
    card2.matched = true;
    score1 += 10;
    document.getElementById('score1').textContent = score1;
}

// 修改後
if (isMatch) {
    card1.matched = true;
    card2.matched = true;
    if (mode === 1) {
        score += 10;
        document.getElementById('score').textContent = score;
    } else {
        score1 += 10;
        document.getElementById('score1').textContent = score1;
    }
}
```

---

#### 2. AI 難度調整
- **問題**: AI 太聰明，玩家很難贏
- **修復**: 加入隨機機制，讓 AI 有 50% 機率變笨（完全隨機翻牌）
- **修改位置**: `makeAIMove()` 函數

```javascript
// 修改說明
const useSmartMove = Math.random() > 0.5;
// 50% 機率使用聰明策略（找配對）
// 50% 機率使用笨策略（隨機亂翻）
```
