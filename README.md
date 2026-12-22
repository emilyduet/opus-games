# 3 款熱門玩法小遊戲，手機打開就能玩

全部用 **Claude Opus 5.6（強度 high）** 做的網頁遊戲。直接玩：**https://emilyduet.github.io/opus-games/**

名字、角色和畫面都是原創，只參考現在流行的玩法。每款附提示詞、設計筆記和實測數字。

| 遊戲 | 玩法 | 製作時間 | 自己檢查 | 行數 | 影片 |
|---|---|---|---|---|---|
| [箭頭逃出去](https://emilyduet.github.io/opus-games/games/arrow/) | 箭頭解謎 | 18 分 03 秒 | 7 次 | 482 | 準備中 |
| [黑洞吃夜市](https://emilyduet.github.io/opus-games/games/hole/) | 黑洞吞吞吞 | 24 分 21 秒 | 19 次 | 701 | 準備中 |
| [倉鼠過馬路](https://emilyduet.github.io/opus-games/games/hamster/) | 過馬路 | 20 分 28 秒 | 11 次 | 752 | 準備中 |

## 自己做一款

1. 開一個空資料夾，在裡面打開 Claude Code，輸入 `/model` 選 Opus 5.6，再輸入 `/effort high`。
2. 從 [`prompts/`](prompts/) 挑一份提示詞貼上。3D 的那幾款，先把 [`vendor/three`](vendor/three) 複製進資料夾。
3. 做好以後，在手機和電腦上都玩一次，把怪怪的地方截圖貼回去，請它修。

注意：一款大約用掉 68,000 到 115,000 個輸出 token，用量會算在你的方案裡。

## 怎麼測的

每一款都用 390x844 的模擬手機觸控和 1280x720 的滑鼠真的玩過。沒有在每一種實體手機上測過，遇到問題歡迎開 issue。

## 授權

[CC BY-NC 4.0](LICENSE)。可以分享和修改，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。`vendor/three` 是 [three.js](https://github.com/mrdoob/three.js)，用它自己的 MIT 授權。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
