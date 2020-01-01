部屬一個python web app 的步驟大致如下:
1. 使用Pycharm 完成開發一個 Flask(或其他框架的應該也可以) Web App
2. 準備 app.yaml代表環境配置，用教學(https://cloud.google.com/appengine/docs/flexible/python/quickstart)裡預設的就夠了

app.yaml
```
runtime: python
env: flex
entrypoint: gunicorn -b :$PORT main:app

runtime_config:
  python_version: 3
```
3. 準備 requirements.txt 代表需要的套件，在pycharm 下的 console 執行以下指令即會自動生成
> pip freeze > requirements.txt 

4. 照著 [https://youtu.be/j_zD8jfVQJ4](https://youtu.be/j_zD8jfVQJ4) 裡的步驟做，

