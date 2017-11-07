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

## 三、值绑定
### 1、插值表达式 {{}}
### 2、属性绑定:把html的属性跟控制器上的一个属性绑定。   [src]="imgUrl"
    - 样式绑定：[class.empty]="star" (star是布尔值，为true时，生效)
### 3、事件绑定：(click)="toProductDetails()"

## 四、组件
### 1、输入属性 @Input()
    - 如何将父组件中的数据通过输入属性传递给子组件。

## 五、路由
- ng new router --routing
### 1、在路由时传递数据

- 在查询参数中传递数据


- 在路由路径中传递数据
  - 第一步：修改路由配置中的path属性使其可以携带参数
  - 第二步: 修改路由链接的参数来传递数据
  - 第三步：

- 在路由配置中传递数据



