# butterfly_api
# 1 butterfly api 样式
```
{
    "stat": "OK",
    "data": {}
}
```
详情见：https://github.com/meetbill/butterfly/wiki/butterfly_requestflow

# 2 amis
## 2.1 amis 要求的返回格式
所有配置在 amis 组件中的接口，都要符合下面的返回格式
```
{
  "status": 0,
  "msg": "",
  "data": {
    ...其他字段
  }
}
```
> * status: 返回 0，表示当前接口正确返回，否则按错误请求处理；
> * msg: 返回接口处理信息，主要用于表单提交或请求失败时的 toast 显示；
> * data: 必须返回一个具有 key-value 结构的对象。

status、msg 和 data 字段为接口返回的必要字段。

详情见：https://baidu.gitee.io/amis/zh-CN/docs/types/api

## 2.2 适配 butterfly 例子
接收适配器器暴露以下参数以供用户进行操作:

> * payload：当前请求的响应 payload，即 response.data
> * response：当前请求的原始响应

> 例子
```
"api": {
    "method": "get",
    "url": "/wuxing/section_list",
    "adaptor":"var data = {status: 0,msg:'ok',data:{items:[{'namespace':'ceshi'}]}};return data;"
    #"adaptor": "var data = {status: 0,msg: payload.stat}; data.data = {items: payload.data.list,count: payload.data.total};return data;"

},

```


