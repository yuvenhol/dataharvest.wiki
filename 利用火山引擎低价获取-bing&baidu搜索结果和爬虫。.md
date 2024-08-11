很多时候，我们需要使用搜索引擎来获取数据来作为AI数据的来源，中文搜索服务提供商的较少，而且价格通常较为昂贵。但是我最近发现火山引擎的扣子平台可以为我们提供十分低价的搜索。
![](https://yuvenhol-1255563050.cos.ap-beijing.myqcloud.com/img/202408112338262.png)
## 步骤
1. 注册扣子平台。https://www.coze.cn/home
2. 创建bot，然后在插件中选择你需要搜索引擎，注意baidu搜索为非官方插件，并不一定稳定。
<img width="304" alt="image" src="https://github.com/user-attachments/assets/a9473497-23d0-4009-847b-5c7b7a865662">
<img width="967" alt="image" src="https://github.com/user-attachments/assets/aa8d55f9-5202-42d9-8351-99073e4cd0f5">
3. 发布，注意选择API。
<img width="1331" alt="image" src="https://github.com/user-attachments/assets/d5972142-9360-4d9b-9caa-3d0334fa289c">
4. 使用API访问智能体。
api文档：https://www.coze.cn/open
<img width="989" alt="image" src="https://github.com/user-attachments/assets/8ac81a6b-c782-43a7-bbb7-b5deda308400">

## 注意
conversation_id 每次都要保证唯一性，否则，插件信息第二次访问不会返回。

