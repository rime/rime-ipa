# 國際音標 /IPA/

配方：℞ **`ipa`**

[Rime](https://rime.im) 國際音標輸入方案

通過字母、數字和符號轉寫輸入 [國際音標](https://en.wikipedia.org/wiki/International_Phonetic_Alphabet)。
內含「[X-SAMPA](https://en.wikipedia.org/wiki/X-SAMPA)」及「雲龍國際音標」兩種編碼方式。

## 授權條款

見 [LICENSE](LICENSE)

## 安裝

與其他依託 Rime 的輸入法一樣，國際音標是一組獨立發行的「配方」數據包。

安裝適合您的設備及操作系統的 [Rime 輸入法](https://rime.im/download) 程序後，請按照以下說明，或借助「東風破」配方管理器，或以手動方式安裝、配置國際音標輸入方案。

### 安裝配方

使用 [東風破 /plum/](https://github.com/rime/plum) 安裝：

```sh
rime install ipa --frontend auto
```

### 啓用方案 - 用配方管理器

注意：`rime add` 命令會棄用初始設置，重新建立自定義的輸入方案列表。

先添加常用的中文輸入法，例如「朙月拼音」：

```sh
rime add luna_pinyin --frontend auto
```

根據所需的國際音標編碼方式添加輸入方案：

- X-SAMPA 編碼

```sh
rime add ipa_xsampa --frontend auto
```

- 雲龍國際音標

```sh
rime add ipa_yunlong --frontend auto
```

完成以上步驟之後，重新部署。更多用法，請參閱 [東風破](https://github.com/rime/plum)、[配方文檔](https://github.com/rime/home/wiki/Recipes)。更多配方見 [rime.im/recipes](https://rime.im/recipes/)。

### 啓用方案 - 用「小狼毫」設定

小狼毫用家可前往「輸入法設定＼方案選單設定」介面，勾選國際音標輸入方案。

按下「中」按鈕，部署數據。

### 手動安裝及配置

1.  從 [GitHub 代碼庫](https://github.com/rime/rime-ipa) 下載全部源碼的 ZIP 包，或單獨下載所需的 YAML 文件。

2.  打開 Rime 輸入法 [用戶文件夾](https://github.com/rime/home/wiki/UserData)，將下載的 YAML 文件移到此處。

3.  啓用國際音標輸入方案。

    在用戶文件夾創建或編輯文件 `default.custom.yaml`，將所需輸入方案的 ID 加入「輸入方案列表」配置項：

    ```yaml
    patch:            # 若文件中已有該行，無須重複
      schema_list/+:  # 同上；"/+" 表示追加輸入方案，若無 "/+" 則表示以下列方案替換默認列表
        - schema: ipa_xsampa   # 按需選配
        - schema: ipa_yunlong  # 按需選配
    ```

4.  完成以上步驟之後，[重新部署](https://github.com/rime/home/wiki/CustomizationGuide#%E9%87%8D%E6%96%B0%E4%BD%88%E7%BD%B2%E7%9A%84%E6%93%8D%E4%BD%9C%E6%96%B9%E6%B3%95)，使配置改動生效。

## 輸入國際音標

在 Rime 輸入法中按 `F4` 或 ``Control+` `` 打開 [方案選單](https://github.com/rime/home/wiki/UserGuide#%E4%BD%BF%E7%94%A8%E6%96%B9%E6%A1%88%E9%81%B8%E5%96%AE)，選取國際音標輸入方案，即可輸入對應編碼獲得音標符號。

運指齊按快捷鍵 `Control+Shift+1` 在最近使用的兩個輸入方案（如常用的中文輸入法和國際音標）之間相互切換。
