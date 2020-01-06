# GCP App Engine Python Web App 布署速記
部屬一個python web app 的步驟大致如下:
1. 使用Pycharm 完成開發一個 Flask(或其他框架的應該也可以) Web App
2. 準備app.yaml 和  requirements.txt ，這兩個是在Google App Engine環境執行必備的檔案。
app.yaml代表執行環境配置，用教學(https://cloud.google.com/appengine/docs/standard/python3/quickstart) 裡預設的就夠了

 預設 app.yaml
 ```
 runtime: python37
```
3. 準備 requirements.txt，代表需要的套件，在pycharm 下的 console 執行以下指令即會自動生成
> pip freeze > requirements.txt 

4. 將專案放到github上

5. 照著 [https://youtu.be/j_zD8jfVQJ4](https://youtu.be/j_zD8jfVQJ4) 裡的步驟做，省略掉"pip install -t lib -r requirements.txt" 這個指令（requirements.txt已在步驟三生成好了）

6. 第一次跑會比較久，大概 10 分鐘內會結束。 第二次就快多了。

7. (在flex環境下)若web-app執行結果和本地不同有問題，使用(https://cloud.google.com/appengine/docs/flexible/python/debugging-an-instance) 。提供的方式連線到 container 看 log 除錯。
```
sudo docker ps // 列出所有的 container
sudo docker logs [CONTAINER-NAME] // 查看log
```
8. 後續更新，若是使用第 5 點方法(使用GCP Console ```git clone``` 專案 到gcp上)部屬的話，要更新 web-app 時，只要使用GCP的網頁console，用```git pull``` 把 repository更新下來，再呼叫 ```gcloud app deploy --[要取代掉的版本號]``` 就能更新web-app了。  
註：若是更新的不同的版本號，記得要把舊的版本給停掉，詳請閱: [Pricing-of-google-app-engine-flexible-env-a-500-lesson](https://stackoverflow.com/questions/47125661/pricing-of-google-app-engine-flexible-env-a-500-lesson)


Demo: https://tw-lottery-statistic.appspot.com/

Github: https://github.com/314pies/Taiwan-receipt-lottery-statistic

部署新版本後，.css檔沒更新問題  
https://stackoverflow.com/questions/2783082/css-file-not-updating-on-deploy-google-appengine
https://cloud.google.com/appengine/docs/standard/php/getting-started/serving-static-files

Pricing-of-google-app-engine-flexible-env-a-500-lesson：
https://stackoverflow.com/questions/47125661/pricing-of-google-app-engine-flexible-env-a-500-lesson

gae-runtimes/python37_app_builder:python37... 問題：
https://stackoverflow.com/questions/52176949/cannot-deploy-app-engine-python-3-after-cleanup-cloud-storage-containers-images  
我自己是把resource->storage -> 下面的'值區'都刪掉後，再重新deploy 一次就正常了
