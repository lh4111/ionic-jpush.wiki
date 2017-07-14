1. 克隆`ionic-native`并安装依赖
```
git clone https://github.com/ionic-team/ionic-native

cd ionic-native-master && npm i
```
2. 新增一个ionic-native插件拓展
```
// 调用此命令，并将`PluginName`替换为希望添加的插件名称
// 第一个字母一定要大写，使用大驼峰命名
gulp plugin:create -n PluginName
```
执行上面这条命令会创建一个目录`src/@ionic-native/plugins/plugin-name/`里面有一个`index.ts`文件
//TODO