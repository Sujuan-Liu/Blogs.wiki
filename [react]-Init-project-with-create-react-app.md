随着cra的版本更新，初始化项目的方式也进行了改变。
### **as-is:**
* npm install -g create-react-app
* npx create-react-app project-name --use-npm --template [template]

### **to-be:**
如果已经将cra全局安装，那么根据之前安装先remove:
* npm uninstall -g create-react-app
* yarn global remove create-react-app
* npm init react-app project-name --use-npm --template [template]

然后要做的就是等待 ~^_^~