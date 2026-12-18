# AutomatesdTestingPlatform-API
# **一个基于Python+React的API自动化测试平台**
自动化测试平台是一个高效，回归成本低，可进行结果对比的API测试平台，帮助测试者方便快速的进行API测试。

***
## 描述：自动化测试平台是一个高效，回归成本低，可进行结果对比的API测试平台，帮助测试者方便快速的进行API测试。
## 安装：
[仓库地址]
## 使用说明
## 目录结构
## 数据库结构
- 数据库仅设置一个platform.db数据库
- 表结构如下
  
项目表
|   id  |   name        |   description     |
|   :-- |   :------     |   :----------:    |
|   1   |   B2管理系统      |  描述             |

请求体储存表
|   id  |   base_url     |   url_path   |   method  |   name    |   header  |   body    |   query_params    |   description |   timeout |   expected_status |   assertions  |   created_at  |   updated_at |   project_id  |
|   :-- |   :------     |   :------     |   :------     |   :------     |   :------     |   :------     |   :------     |   :------     |   :------     |   :------     |   :-----------     |   :------     |   :------     |   :--:    |
|   1   |   http:192.168.100.35:5555    |  /v1/person   |    get    |   人员测试    |   {"token":"sjkkk...."}   |   {"id":1}    |   Null    |   "用于获取人员列表"  |   200     |   200     |   [\{"type":"status_code","operator":"eq","expected":200\}] | 2027-01-25  |   2027-01-26  |   1   |

- 断言输入数据结构
字段：
type : str ("status_code"/"json_path")  //断言类型  status_code代表断言响应码；json_path代表断言响应体jsonpath路径
path: str | None ("$data") //json path点号路径
operator: str ("eq"/"ne"/"gt"/"gte"/"lt"/"lte"/"contains"/"empty"/"not_empty"/"exists"/"regex"/"type"/"len_eq") //操作  eq等于；ne不等于；gt大于；gte大于等于；lt小于；lte小于等于；contains包含；empty为空；not_empty不为空；exists字段存在；regex正则匹配；type类型校验；len_eq长度等于
expectd: json/text //期望值

\[{"type":"status_code","operator":"eq",expected:"200","sort_order":1},{"type":"json_path","path":"$data.success","operator":"eq",expected:"200"}\]
## 贡献指南

