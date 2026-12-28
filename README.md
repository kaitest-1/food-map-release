# 美食地圖：下載與更新

最新版在 [Releases](https://github.com/kaitest-1/food-map-release/releases/latest)。

第一次使用請看操作說明（PDF）：

- [Android 版使用說明](https://github.com/kaitest-1/food-map-release/raw/main/FoodMap-guide.pdf)
- [iPhone 版使用說明](https://github.com/kaitest-1/food-map-release/raw/main/FoodMap-iPhone-guide.pdf)

下方的檔案是 Android 版。iPhone 版的安裝檔請向提供這個 app 的人索取。

| 檔案 | 用途 |
|---|---|
| [FoodMap.apk](https://github.com/kaitest-1/food-map-release/releases/latest/download/FoodMap.apk) | 完整版，約 268 MB，內含所有地區資料 |
| [FoodMap-lite.apk](https://github.com/kaitest-1/food-map-release/releases/latest/download/FoodMap-lite.apk) | 精簡版，約 20 MB，日本、中國大陸與翻譯資料之後再下載 |
| jp.zip、cn.zip、ocr.zip | 精簡版在 app 內下載的資料 |
| version.json | app 檢查新版用 |

## 在 app 內自動檢查新版

更多功能 → 檢查新版。更新網址已預設為 `github.com/kaitest-1/food-map-release`，每天檢查一次。

## 發布新版

建立新的 Release，附上「更新站」資料夾裡的全部 6 個檔案，並設為 Latest。APK 與資料包要一起更新，版本不符的資料包不會安裝。

不要把原始碼或簽章金鑰放到這裡。
