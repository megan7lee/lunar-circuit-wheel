# 月球摩天輪挑戰

[啟動遊戲](https://megan7lee.github.io/lunar-circuit-wheel/) · [原始提示詞](PROMPT.md)

星光小璃的國小電路遊戲。十關各一題，共十題。前五關逐一點亮五個車廂，後五關逐一把車廂升級成藍光。進度保存在目前使用的瀏覽器，重新開啟可繼續原來的進度。

## 玩法

- 點選元件再點插槽，或把元件拖到插槽。每次換零件用掉一步，測試電路和查看提示免費。
- 智慧透視鏡讓每題起始步數增加兩步。首次查看該題的科學小提示會獲得一次鼓勵加持。
- 答對後走到下一個工作臺，開始下一關。不限重試次數。已解鎖的關卡可從下方路線重玩。
- 遊戲從第三人稱月面開始。用 WASD、方向鍵或方向按鈕移動星光小璃，拖曳看四周。走近金色任務標記，工作臺就會開啟。解完電路後回到月面，走到下一個工作臺。重新走近同一個工作臺時，也可以按 E 互動。
- 建議使用支援 WebGL 2 的現代瀏覽器，電腦或平板使用橫向畫面。

## 本機原始檔與 Web 建置

- Blender 5.3 原始場景在 **blender/lunar-circuit-wheel.blend**。時間軸 1–241 是摩天輪旋轉、車廂反向補償與小璃頭尾動畫，253–277 是小璃步行。原始檔含五個實體任務工作臺。**blender/build_lunar_wheel.py** 可重建場景和 GLB。
- Godot 4.5.1 專案在 **game/project.godot**。匯入後以 F5 遊玩。已設定 Compatibility、非多執行緒 Web 匯出，安裝對應的匯出範本後可重建。
- **docs/** 裡有可直接部署的 Web 建置。從本資料夾執行下列命令，以瀏覽器開啟 **http://localhost:8000**。

      python3 -m http.server 8000 --directory docs

- 部署到 GitHub Pages 時，將 **docs/** 遊戲檔與 **PROMPT.md** 放到儲存庫根目錄，Pages 啟用 **main / (root)**。上線包的 WebAssembly 用 gzip 壓縮以配合 GitHub 網頁單檔上傳上限。重新部署前，以 **tools/package_web.py** 從 Godot 的原始 Web 匯出重建上述網頁包。

## 參考

Steam 參考採用「整理零件、放到正確位置、看到場景逐步完成」的玩法概念。虛擬展場參考提供全畫面移動與觀看方式。所有遊戲場景與角色均為原創製作。

- [Brick by Brick: Tidy Up the Small Town!](https://store.steampowered.com/app/5228920/Brick_by_Brick_Tidy_Up_the_Small_Town/)
- [Light & Matter 虛擬展館](https://light-and-matter.openai.chatgpt.site/)
