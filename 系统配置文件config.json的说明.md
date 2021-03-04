以HttpProxy项目为例，发布后在publish目录下会生成三配置文件：

1、config.json  开发环境的配置文件内容如下：
  
{
  "ServerConfig": {
    "ConfigCenter": {
      "ConfigType": 3,
      "Ip": "http://localhost/config.json"
    }
  }
}