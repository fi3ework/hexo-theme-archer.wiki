## 前言

## 步骤
### 注册帐号(可以用 Github 登录)
前往 Algolia [注册页面](https://www.algolia.com/)，注册一个新账户。 可以使用 GitHub 或者 Google 账户直接登录，注册后的 14 天内拥有所有功能（包括收费类别的）。之后若未续费会自动降级为免费账户，免费账户 总共有 10,000 条记录，每月有 100,000 的可以操作数。注册完成后，创建一个新的 Index，这个 Index 将在后面使用。

![image](https://user-images.githubusercontent.com/12322740/40921716-d512bae6-6842-11e8-804e-53a8e71206ab.png)

### 安装 Algolia
Index 创建完成后，此时这个 Index 里未包含任何数据。 接下来需要安装 [Hexo Algolia](https://github.com/oncletom/hexo-algolia) 扩展， 这个扩展的功能是搜集站点的内容并通过 API 发送给 Algolia。前往站点根目录，执行命令安装：
```bash
npm install --save hexo-algolia
```
### 获取 keys
在 Algolia 服务站点上找到需要使用的一些配置的值，包括 ApplicationID、Search-Only API Key、 Admin API Key。注意，Admin API Key 需要保密保存。点击ALL API KEYS 找到新建INDEX对应的key， 编辑权限，在弹出框中找到ACL选择勾选Add records, Delete records, List indices, Delete index权限，点击update更新。

![](https://user-images.githubusercontent.com/12322740/40921972-7fa7d64e-6843-11e8-9680-0f796767cccc.png)

```yaml
algolia:
  applicationID: 'your applicationID'
  apiKey: 'your apiKey'
  indexName: 'your apiKey name'
  chunkSize: 5000
```