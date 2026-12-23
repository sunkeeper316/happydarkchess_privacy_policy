# 超級暗棋（SuperBanqi）隱私權政策與使用條款

超級暗棋（SuperBanqi）的隱私權政策／使用條款頁面，透過 GitHub Pages 發布：

https://sunkeeper316.github.io/happydarkchess_privacy_policy/

## 指定語系

在網址後面加上 `?lang=<語系代碼>`，即可直接開啟對應語言的頁面：

| 語言 | 參數 | 頁面 |
|---|---|---|
| 繁體中文 | `?lang=zh_TW` | `privacy_policy_zh_tw.html` |
| 简体中文 | `?lang=zh_CN` | `privacy_policy_zh_cn.html` |
| English | `?lang=en` | `privacy_policy_en.html` |
| 日本語 | `?lang=ja` | `privacy_policy_ja.html` |
| 한국어 | `?lang=ko` | `privacy_policy_ko.html` |
| ไทย | `?lang=th` | `privacy_policy_th.html` |
| Tiếng Việt | `?lang=vi` | `privacy_policy_vi.html` |
| Français | `?lang=fr` | `privacy_policy_fr.html` |
| Deutsch | `?lang=de` | `privacy_policy_de.html` |
| Italiano | `?lang=it` | `privacy_policy_it.html` |
| Bahasa Indonesia | `?lang=id` | `privacy_policy_id.html` |

範例：

```
https://sunkeeper316.github.io/happydarkchess_privacy_policy/?lang=ja
```

### 代碼寫法

- 大小寫不拘，`-` 與 `_` 皆可（`zh_TW`、`zh-tw` 相同）。
- 可帶地區碼，會取前面的語言代碼判斷（例如 `en_US`、`ja-JP`、`fr-CA`）。
- 中文：含 `Hant`、`TW`、`HK`、`MO` 視為繁體（如 `zh_Hant_TW`、`zh-HK`），其餘中文（`zh`、`zh_CN`）及含 `Hans` 者（如 `zh_Hans_HK`）視為簡體。
- 印尼語舊代碼 `in` 等同 `id`。

## 語系判斷順序

`index.html` 依下列順序決定要跳轉的頁面：

1. 網址參數 `?lang=`
2. 未帶參數或代碼不支援時，依瀏覽器語言（`navigator.languages`）
3. 都不符合時，預設英文

> 瀏覽器停用 JavaScript 時無法讀取參數，一律顯示英文版。

## 新增語言

1. 新增 `privacy_policy_<代碼>.html`。
2. 在 `index.html` 的 `langMap` 與頁面下方連結加入對應項目。
3. 在各語言頁面的語言切換選單（`.lang-switch`）加入新選項。
4. 更新本 README 的語系表格。
