
環境安裝完畢的情況下，依序輸入以下指令

```
npm install
bower install --allow-root
gulp build --env production
```

依據環境重啟 PM2

```
pm2 restart {id}
```