## 如何拿到key資料
### 建立FB應用程式
到[這裡](https://developers.facebook.com/)建立新的應用程式，並進入創立的應用程式中
> 到設定裡的基本資料裡可以看到所需的資料<br>
> 應用程式編號為`FB_APP_ID`<br>
> 應用程式密鑰為`FB_SECRET`
<img src="https://farm2.staticflickr.com/1847/44693602961_c486291731_b.jpg" width="1024" height="264" alt="tempsnip">

### 取得FB TOKEN資料
到[這裡](https://developers.facebook.com/tools/explorer/)點選取得用戶權杖，取得粉絲專頁的權杖
> 選擇存取權限
>  - read_insights
>  - manage_pages

<img src="https://farm2.staticflickr.com/1895/44695296421_917c587734.jpg" width="328" height="166" alt="權杖">

點選下圖的`i`，並點選以存取權杖工具開啟，會跳到[存取權杖](https://developers.facebook.com/tools/debug/accesstoken/)的頁面

<img src="https://farm2.staticflickr.com/1866/42886019490_f98aa5640b.jpg" width="500" height="129" alt="權限">

點選`延伸存取權杖`即可獲得長期權杖，複製此權杖，此時權杖有60天的有效期限

> 回到一開始的[頁面](https://developers.facebook.com/)，把剛才複製的權杖貼到存取權杖的欄位，並點選`提交`，此時權杖為永久權杖<br>
> 可以點選`i`看此權限的詳細資料，此時應該不會看到`到期時間`
