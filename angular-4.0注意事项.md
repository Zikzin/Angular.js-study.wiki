## 一、如何设置第三方依赖
### 1、将第三方类库安装到本地，用npm ：如 $ npm install jquery --save
### 2、将类库引到项目中：angular-cli.json
    - "style":["../node_modules/bootstrap/dist/css/bootstrap.css],
    - "scripts":[../node_modules/bootstrap/dist/js/bootstrap.js ,  ../node_modules/jquery/dist/jquery.js]
    
### 3、将jquery、boostrap的类型文件描述也安装到本地：(保证typescipt能识别JavaScript)
      - npm install @types/jquery --save-dev
      - npm install @types/bootstrap --save-dev

## 二、命令行
### 1、 如生成导航栏组件：（angular 4.0核心是组件）
    - ng g component navbar
    - 该命令会生成四个文件：html、css、ts、spec.ts(用于测试)，并且更新app.module.ts（在declarations可以看到新生成的组件）
