# 20 款熱門玩法小遊戲，手機打開就能玩

全部用 **Claude Opus 5.6（強度 high）** 做的網頁遊戲。直接玩：**https://emilyduet.github.io/opus-games/**

名字、角色和畫面都是原創，只參考現在流行的玩法。每款附提示詞、設計筆記和實測數字。

| 遊戲 | 玩法 | 製作時間 | 自己檢查 | 行數 | 影片 |
|---|---|---|---|---|---|
| [晴光公寓](https://emilyduet.github.io/opus-games/games/apt/) | 3D 公寓看裝潢 | 50 分 13 秒 | 34 次 | 841 | [看影片](https://youtu.be/EnHo403XvJk) |
| [方塊塞滿滿](https://emilyduet.github.io/opus-games/games/block/) | 方塊消除 | 27 分 15 秒 | 6 次 | 633 | [看影片](https://youtu.be/9ZJrBv8uNNA) |
| [箭頭逃出去](https://emilyduet.github.io/opus-games/games/arrow/) | 箭頭解謎 | 18 分 03 秒 | 7 次 | 482 | [看影片](https://youtu.be/4DdCDIk38GU) |
| [迴轉壽司分色](https://emilyduet.github.io/opus-games/games/sushi/) | 輸送帶分色 | 29 分 35 秒 | 7 次 | 543 | [看影片](https://youtu.be/OcG7T_sCzo4) |
| [湯圓合合看](https://emilyduet.github.io/opus-games/games/tang/) | 掉落合成 | 32 分 03 秒 | 8 次 | 671 | [看影片](https://youtu.be/-E52PONHX1c) |
| [雜貨店收納王](https://emilyduet.github.io/opus-games/games/shop/) | 3D 收納三消 | 23 分 27 秒 | 11 次 | 800 | [看影片](https://youtu.be/xBKLLqS2Ypc) |
| [木板拆螺絲](https://emilyduet.github.io/opus-games/games/screw/) | 拆螺絲解謎 | 22 分 51 秒 | 21 次 | 836 | [看影片](https://youtu.be/ikdRXBvGKLE) |
| [公車站大塞車](https://emilyduet.github.io/opus-games/games/bus/) | 塞車解謎 | 25 分 36 秒 | 9 次 | 811 | [看影片](https://youtu.be/s016clR_1MI) |
| [黑洞吃夜市](https://emilyduet.github.io/opus-games/games/hole/) | 黑洞吞吞吞 | 24 分 21 秒 | 19 次 | 701 | [看影片](https://youtu.be/OvWiHt2qpZ4) |
| [戳戳布丁](https://emilyduet.github.io/opus-games/games/pudding/) | 軟綿綿療癒玩具 | 41 分 20 秒 | 13 次 | 1,093 | [看影片](https://youtu.be/R4oKe0tNePM) |
| [珍奶丟給你](https://emilyduet.github.io/opus-games/games/boba/) | 丟東西給路人 | 35 分 23 秒 | 14 次 | 1,066 | [看影片](https://youtu.be/sMcS_D927Bw) |
| [一顆珍珠變一億](https://emilyduet.github.io/opus-games/games/pearl/) | 數字門倍增 | 22 分 26 秒 | 5 次 | 487 | [看影片](https://youtu.be/X_igtCq19cU) |
| [端湯滑雪](https://emilyduet.github.io/opus-games/games/soup/) | 平衡加閃避 | 25 分 03 秒 | 12 次 | 968 | [看影片](https://youtu.be/D0kL_ppWfYs) |
| [倉鼠過馬路](https://emilyduet.github.io/opus-games/games/hamster/) | 過馬路 | 20 分 28 秒 | 11 次 | 752 | [看影片](https://youtu.be/5cUo8-FwnwA) |
| [鬆餅疊疊樂](https://emilyduet.github.io/opus-games/games/pancake/) | 料理手感 | 24 分 21 秒 | 11 次 | 718 | [看影片](https://youtu.be/h29JuAYiyE8) |
| [畫什麼變什麼](https://emilyduet.github.io/opus-games/games/draw/) | 一筆畫物理 | 33 分 20 秒 | 12 次 | 960 | [看影片](https://youtu.be/iDGLwtMVKeo) |
| [雪夜守燈塔](https://emilyduet.github.io/opus-games/games/tower/) | 塔防 | 22 分 36 秒 | 11 次 | 678 | [看影片](https://youtu.be/Zntt1Q4Gpzw) |
| [彩色試管](https://emilyduet.github.io/opus-games/games/tube/) | 倒水分色 | 19 分 22 秒 | 7 次 | 631 | [看影片](https://youtu.be/rpaaQoRvt7E) |
| [港邊釣魚](https://emilyduet.github.io/opus-games/games/fishing/) | 悠閒釣魚 | 23 分 41 秒 | 12 次 | 749 | [看影片](https://youtu.be/CVDz6dJCOAs) |
| [末班車請關門](https://emilyduet.github.io/opus-games/games/door/) | 反應判斷 | 21 分 20 秒 | 28 次 | 858 | [看影片](https://youtu.be/vVXeRx8eyWY) |

## 自己做一款

1. 開一個空資料夾，在裡面打開 Claude Code，輸入 `/model` 選 Opus 5.6，再輸入 `/effort high`。
2. 從 [`prompts/`](prompts/) 挑一份提示詞貼上。3D 的那幾款，先把 [`vendor/three`](vendor/three) 複製進資料夾。
3. 做好以後，在手機和電腦上都玩一次，把怪怪的地方截圖貼回去，請它修。

注意：一款大約用掉 68,000 到 195,000 個輸出 token，用量會算在你的方案裡。

## 怎麼測的

每一款都用 390x844 的模擬手機觸控和 1280x720 的滑鼠真的玩過。沒有在每一種實體手機上測過，遇到問題歡迎開 issue。

公開版和 AI 交出來的原檔不同的地方：

- 公車站大塞車：手機上關卡名稱淡出以後，還會擋住手指，第 4 關有一台車點不到。我們實測發現後修好了。
- 鬆餅疊疊樂：翻面的力道門檻調低（原本手指滑慢一點就折到，8 次有 7 次），折到以後更容易救回來；「再往上滑一次」的提示移到按鈕上方，不會蓋住按鈕

## 授權

[CC BY-NC 4.0](LICENSE)。可以分享和修改，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。`vendor/three` 是 [three.js](https://github.com/mrdoob/three.js)，用它自己的 MIT 授權。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
