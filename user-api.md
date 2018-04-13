---
style: ocean
---
# 用户管理

--- 
#### 1. 获取用户列表
- **描述：** 用户列表的数据逻辑
	> - 当请求时间间隔超过60分钟，就会去微信端同步一次最新的用户信息，且落盘到本地数据库
	> - 列表每次加载的数据都是微信端同步到本地数据库后的数据，因为要支持分页，必须要在本地操作，微信端不支持分页
- **URL:**  `/ztcbsweb/wechat/user/get.json`
- **类型:** `GET `
- *请求参数:*  

| 名称 | 类型| 必填项 |描述
|:---|:---|:---|:---|
| nickName| String | 否 | 昵称
| pageNo| Integer| 否 | 页码，默认是 1
| pageSize | Integer| 否 | 每页总数，默认20

- **返回结果**
```
{
    "success": true,
    "message": "success",
    "data": {
        "total": 168,
        "pages": 9,
        "pageNo": 1,
        "pageSize": 20,
        "array": [
            {
                "openId": "ojiYuwA5uy3yIPdt6SQXsbeTX1rk",
                "nickName": "蓝海星晨",
                "sex": 1,
                "city": "Xi'an",
                "province": "Shaanxi",
                "country": "China",
                "remark": "",
                "groupId": 0,
                "tagidList": "内部测试",
                "wechatOpenAppId": "wxcd0c656168705046",
                "subscribe": 1,
                "subscribeTime": null
            }.....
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
| openId|  用户的标识，对当前公众号唯一
| nickName|  用户的昵称
| sex|  用户的性别，值为1时是男性，值为2时是女性，值为0时是未知
| city|  用户所在城市
| province|  用户所在省份
| country|  用户所在国家
| remark|  公众号运营者对粉丝的备注
| tagidList|  用户被打上的标签列表
|subscribe| 用户是否订阅该公众号标识，0：未关注，1：已关注

---
#### 2. 用户设置标签
- **URL:**  `ztcbsweb//wechat/user/tag/setting.json`
- **类型:** `POST`
- *请求参数:*    
***PS:表单形式提交参数***

| 名称 | 类型| 必填项 |描述
|:---|:---|:---|:---|
| openIds| String | 是 | 用户的唯一标志，支持多个用户逗号(,)拼接成字符串传递到后台
| tagId| Integer| 是 | 标签Id
| type| Integer| 是 | 设置标签的标识，0：取消标签，1：绑定标签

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





