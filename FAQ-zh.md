# 常見問題

## 如何顯示完整的書籤名稱

試試看這個自訂樣式?

    .title { height: auto; }
    .favicon {
      float: left;
      padding-right: 5px;
    }

## 愛亞亞，是不是應該做個間隔，不然密密麻麻好難分

可以使用自訂樣式, 加入這行:

    .title { padding: 1px 0; }

把 px 的值加大的話, 間距會變更大.

## 如何改變預設的字型

可以使用自訂樣式, 加入這幾行:

    body {
      font-family: '你的字型名稱';
      font-size: 18px;
    }

## 未來會加入編輯功能嗎

我想保持這個擴充套件簡潔, 所以目前並沒有加入編輯功能的計劃.