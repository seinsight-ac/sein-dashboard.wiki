## 如何使用
```
rails secret
```
複製產出的key，並在`config`內新增`secrets.yml`的檔案
```
development:
  secret_key_base: <貼上複製的key>
  # 在這裡添加新的資料

test:
  secret_key_base: <貼上複製的key>
  # 在這裡添加新的資料
```
分別加入以下所需資料
- FB資料[如何取得](https://github.com/seinsight-ac/sein-dashboard/wiki/%E9%97%9C%E6%96%BCFB%E8%B3%87%E6%96%99)
  - `FB_APP_ID: <fb app id資料>`
  - `FB_SECRET: <fb secret資料>`
  - `FB_TOKEN: <fb token資料>`
- GA資料[如何取得](https://github.com/seinsight-ac/sein-dashboard/wiki/%E9%97%9C%E6%96%BCGA%E8%B3%87%E6%96%99)
  - `GOOGLE_API_KEY: <google api key資料>`
  - `GOOGLE_API_SECRET: <google api secret資料>`
  - `GOOGLE_REFRESH_TOKEN: <google fresh token資料>`
- recaptcha資料[如何取得](https://github.com/seinsight-ac/sein-dashboard/wiki/recapture)
- Mailchimp資料[如何取得](https://github.com/seinsight-ac/sein-dashboard/wiki/%E9%97%9C%E6%96%BCMailchimpy%E8%B3%87%E6%96%99)
  - `MAILCHIMP_URL: https://<你的編號>.api.mailchimp.com/3.0/`
  - `MAILCHIMP_KEY: <mailchimp key資料>`

