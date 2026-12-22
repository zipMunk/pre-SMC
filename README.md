# SmartMed Connect · 智能医药问讯系统

2024 年 6 月山东大学软件学院创新实训项目。在已有 Spring Boot 医药信息系统的基础上，项目将疾病与药品查询、病史记录和 Ming 模型对话接入同一个 Web 应用。读者可以从两条路径了解实现：一条查询结构化医药资料，另一条用病史和对话记录构造模型请求。

## 疾病与药品查询

用户可以按疾病分类或名称检索，打开疾病详情并查看关联药品。服务端通过 MyBatis-Plus 访问 MySQL，将分页结果、分类和查询历史交给 Thymeleaf 模板渲染。数据库用 `illness_medicine` 表维护疾病和药品的关联。[页面控制器](SmartMed_Connect/src/main/java/com/SmartMed_Connect/controller/SystemController.java) · [数据表定义](sql_script/smart-medicine.sql)

## Ming 对话

登录用户在 `/ming_doctor` 页面提交问题，前端将内容发送到 `POST /message/ming_query`。服务先尝试恢复历史消息；开始新对话时，会读取用户的一条病史记录，将其与首个问题一起发送给模型。服务从响应的 `choices` 中提取回复，并将对话写入 `chat_message`。这段流程依赖一个单独运行的 `ming-moe-4B` 推理服务。[消息入口](SmartMed_Connect/src/main/java/com/SmartMed_Connect/controller/MessageController.java) · [模型调用与记录读写](SmartMed_Connect/src/main/java/com/SmartMed_Connect/service/MingAPIService.java)

## 本地运行

环境采用 JDK 8、Maven、Spring Boot 2.6.7 和 MySQL。仓库的 SQL 导出自 MySQL 5.7.44。[构建配置](SmartMed_Connect/pom.xml)

1. 创建一个名为 `smart-medicine` 的空数据库，字符集选用 `utf8mb4`，将 `sql_script/smart-medicine.sql` 导入该库。脚本会重建同名数据表，请使用独立的演示库。
2. 在本机设置 `DB_USERNAME` 和 `DB_PASSWORD` 环境变量，并按实际情况调整 `spring.datasource.url`。如需使用 Ming 对话，将 `ming.url` 指向提供 `/v1/chat/completions` 的推理服务。默认模型服务地址为 `http://127.0.0.1:6006/v1/chat/completions`。[应用配置](SmartMed_Connect/src/main/resources/application.yml)
3. 在仓库根目录执行以下命令。

```shell
cd SmartMed_Connect
mvn spring-boot:run
```

打开 `http://localhost:8081/index.html` 可浏览疾病和药品资料。体验 Ming 对话时，先登录演示账号并填写虚构病史，再进入对话页。项目用于教学演示，模型输出仅供展示。

### 外部服务配置

按需在运行环境中设置以下变量。使用新分配的凭据，并将其保存在本机环境或密钥管理服务中。

| 环境变量 | 用途 |
| --- | --- |
| `DASHSCOPE_API_KEY` | DashScope 模型调用 |
| `ALIYUN_OSS_ACCESS_KEY_ID` | 阿里云 OSS 访问 ID |
| `ALIYUN_OSS_ACCESS_KEY_SECRET` | 阿里云 OSS 访问密钥 |
| `SMTP_USERNAME` | 发件邮箱账号 |
| `SMTP_PASSWORD` | 邮件服务认证凭据 |
