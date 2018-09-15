## 目前如何取得Alexa資料
由於Alexa api須付費才能使用，而另一個相似的排名網站similarweb的api有存取次數限制，所以目前採用爬蟲的方法取得資料

使用[mechanize](https://github.com/sparklemotion/mechanize)這個gem去協助爬蟲
## 爬蟲有什麼風險
爬蟲依賴於對方的程式碼，如果對方前端程式碼一有變動，可能就無法取得資料