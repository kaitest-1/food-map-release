# 美食地圖：下載與更新

最新版在 [Releases](https://github.com/kaitest-1/food-map-release/releases/latest)。

第一次使用請看操作說明（PDF）：

- [Android 版使用說明](https://github.com/kaitest-1/food-map-release/raw/main/FoodMap-guide.pdf)
- [iPhone 版使用說明](https://github.com/kaitest-1/food-map-release/raw/main/FoodMap-iPhone-guide.pdf)

## Android 版

| 檔案 | 用途 |
|---|---|
| [FoodMap.apk](https://github.com/kaitest-1/food-map-release/releases/latest/download/FoodMap.apk) | 完整版，約 269 MB，內含所有地區資料 |
| [FoodMap-lite.apk](https://github.com/kaitest-1/food-map-release/releases/latest/download/FoodMap-lite.apk) | 精簡版，約 20 MB，日本、中國大陸與翻譯資料之後再下載 |
| jp.zip、cn.zip、ocr.zip | 精簡版在 app 內下載的資料 |
| version.json | app 檢查新版用 |

## iPhone 版

適用 iOS 16.4 以上。要用電腦安裝，免費 Apple 帳號每 7 天要重裝一次，步驟請看上面的 iPhone 版使用說明。

| 檔案 | 用途 |
|---|---|
| [FoodMap-lite.ipa](https://github.com/kaitest-1/food-map-release/releases/latest/download/FoodMap-lite.ipa) | 精簡版，約 21 MB，日本、中國大陸與翻譯資料之後在 app 內下載 |
| [FoodMap.ipa](https://github.com/kaitest-1/food-map-release/releases/latest/download/FoodMap.ipa) | 完整版，約 269 MB，內含所有地區資料 |

## 在 app 內自動檢查新版（Android）

更多功能 → 檢查新版。更新網址已預設為 `github.com/kaitest-1/food-map-release`，每天檢查一次。

## 發布新版

建立新的 Release，附上「更新站」資料夾裡的全部 8 個檔案，並設為 Latest。APK 與資料包要一起更新，版本不符的資料包不會安裝。

不要把原始碼或簽章金鑰放到這裡。
