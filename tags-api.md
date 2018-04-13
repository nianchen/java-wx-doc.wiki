---
style: ocean
---
标签管理
===
#### 1. 标签列表 
- **URL:**  `/ztcbsweb/wechat/user/tag/get.json`
- **类型:** `GET`
- *请求参数:*    

| 名称 | 类型| 必填项 |描述
|:---|:---|:---|:---|
| name|String|是|标签名称
| pageNo| Integer| 否 | 页码，默认是 1
| pageSize | Integer| 否 | 每页总数，默认20

- **返回结果**
```
{
    "success": true,
    "message": "success",
    "data": {
        "total": 2,
        "pageNo": 1,
        "pages": 1,
        "pageSize": 20,
        "array": [
            {
                "id": 2,
                "name": "星标组",
                "userTotal": 0,
                "wechatOpenAppId": "wxcd0c656168705046"
            },
            {
                "id": 100,
                "name": "内部测试",
                "userTotal": 2,
                "wechatOpenAppId": "wxcd0c656168705046"
            }
        ]
    }
}
```
- ***返回值说明***

| 名称 |描述
|:---|:---|
| success| 请求是否成功，true:成功，false:失败
| message| 返回的消息说明，成功统一都是success，失败给出对应的描述
| data|  
| total| 总记录条目
| pages| 总的页码数
| pageNo|  页码
| pageSize| 每页展示条目
| array|  
| id|  标签Id
| name|  标签名称
| userTotal|  标签下面粉丝数量

--- 
#### 2. 创建标签
- **描述：**
	> - 仅支持单个标签的创建
	> - 标签名称禁止重复，否则错误提示
	> - 每个公众号最多支持100个标签
- **URL:**  `/ztcbsweb/wechat/user/tag/add.json`
- **类型:** `POST`
- *请求参数:*    
***PS:表单形式提交参数***

| 名称 | 类型| 必填项 |描述
|:---|:---|:---|:---|
| name| String | 是 | 标签名称

- **返回结果**
```
{
    "success": true,
    "message": "success",
    "data": null
}
```
- ***返回值说明***

| 名称 |描述
|:---|:---|
| success| 请求是否成功，true:成功，false:失败
| message| 返回的消息说明，成功统一都是success，失败给出对应的描述
| data|  

---
#### 3. 更新标签
- **URL:**  `/ztcbsweb/wechat/user/tag/{id}/update.json`
- **类型:** `POST`
- *请求参数:*    
***PS:表单形式提交参数***

| 名称 | 类型| 必填项 |描述
|:---|:---|:---|:---|
| id|Integer|是|标签Id
| name| String | 是 | 标签名称

- **返回结果**
```
{
    "success": true,
    "message": "success",
    "data": null
}
```
- ***返回值说明***

| 名称 |描述
|:---|:---|
| success| 请求是否成功，true:成功，false:失败
| message| 返回的消息说明，成功统一都是success，失败给出对应的描述
| data| 

---
#### 4. 删除标签 (单个)
- **URL:**  `/ztcbsweb/wechat/user/tag/{id}/delete.json`
- **类型:** `GET`
- *请求参数:*    

| 名称 | 类型| 必填项 |描述
|:---|:---|:---|:---|
| id|Integer|是|标签Id 

- **返回结果**
```
{
    "success": true,
    "message": "success",
    "data": null
}
```
- ***返回值说明***

| 名称 |描述
|:---|:---|
| success| 请求是否成功，true:成功，false:失败
| message| 返回的消息说明，成功统一都是success，失败给出对应的描述
| data| 

---
#### 5.同步标签
- **描述：**
	> - 同步标签的同时会同步一下标签下面的粉丝数目
- **URL:**  `/ztcbsweb/wechat/user/tag/Sync.json`
- **类型:** `GET`

- **返回结果**
```
{
    "success": true,
    "message": "success",
    "data": null
}
```
- ***返回值说明***

| 名称 |描述
|:---|:---|
| success| 请求是否成功，true:成功，false:失败
| message| 返回的消息说明，成功统一都是success，失败给出对应的描述
| data| 

---




 


