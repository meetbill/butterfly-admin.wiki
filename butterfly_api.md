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
## 2.1 amis 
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