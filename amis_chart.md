# chart

# 1 页面 json
```
{
    "type": "grid",
    "className": "m-t-lg",
    "columns": [
        {
            "type": "chart",
            "name": "chart1",
            "initFetch": true,
            "api": "https://3xsw4ap8wah59.cfc-execute.bj.baidubce.com/api/amis-mock/mock2/chart/chart?name=$name&starttime=${starttime}&endtime=${endtime}"
    }
  ]
}
```

# 2 api 接口
```
{
   "msg" : "ok",
   "status" : 0,
   "data" : {
      "yAxis" : {},
      "xAxis" : {
         "data" : [
            "衬衫",
            "羊毛衫",
            "雪纺衫",
            "裤子",
            "高跟鞋",
            "袜子"
         ]
      },
      "tooltip" : {},
      "legend" : {
         "data" : [
            "销量"
         ]
      },
      "title" : {
         "text" : "销售情况"
      },
      "series" : [
         {
            "name" : "销量",
            "data" : [
               50,
               81,
               50,
               98,
               46,
               65
            ],
            "type" : "bar"
         }
      ]
   }
}
```
# 3 图表下钻
下钻是指在点击本图表的某一部分时，可以打开一个新的图表或超链接，进而查看与图表此部分相关的详细信息。
```
 {
      "type": "grid",
      "className": "m-t-lg",
      "columns": [
        {
          "type": "chart",
          "name": "retstat_ratio",
          "initFetch": true,
          "api": "http://xxx:xxx_port/xingqiao/statistics_retstat_ratio?job_type=unit_migrate",
          "clickAction": {
            "actionType": "link",
            "link": "/xingqiao/list_jobs?page_index=1&job_type=unit_migrate&ret_stat=${name}"
          }
        }
      ]
    }
```
> * 折线图/柱状图
>   * ${name} 表示横坐标的值
>   * ${value} 标识纵坐标的值