## 如何设置第三方依赖
### 1、将第三方类库安装到本地，用npm ：如 $ npm install jquery --save
### 2、将类库引到项目中：angular-cli.json
    - "style":["../node_modules/bootstrap/dist/css/bootstrap.css],
    - "scripts":[../node_modules/bootstrap/dist/js/bootstrap.js ,  ../node_modules/jquery/dist/jquery.js]
### 3、