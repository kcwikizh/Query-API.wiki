**Welcome to the wechatApp-api wiki!**

目录
1. <font color="#1E90FF"><b><a href="https://github.com/kcwikizh/Query-API/wiki/POI%E6%8E%89%E8%90%BD%E6%9F%A5%E8%AF%A2">POI掉落查询</a></b></font>
2. <font color="#1E90FF"><b><a href="https://github.com/kcwikizh/Query-API/wiki/%E5%B8%A6%E8%B7%AF%E5%88%B6%E7%A9%BA%E9%80%9F%E6%9F%A5">带路制空速查</a></b></font>
3. <font color="#1E90FF"><b><a href="https://github.com/kcwikizh/Query-API/wiki/%E8%BF%9C%E5%BE%81%E4%BF%A1%E6%81%AF%E6%9F%A5%E8%AF%A2">远征信息查询</a></b></font>
4. <font color="#1E90FF"><b><a href="https://github.com/kcwikizh/Query-API/wiki/%E6%98%8E%E7%9F%B3%E5%B7%A5%E5%8E%82">明石工厂</a></b></font>

### 使用说明（尚未完善容错机制）
    附带请求参数访问：https://wx.kcwiki.org/query
    请求参数见各分标题内容。
    返回数据：（json字符串）
    1. status：
       success - 请求成功
       failure - 请求失败（多数是因为参数不正确）
       error - 服务器内部错误
    2. data ：
       返回的数据内容，
       如果为success则为json字符串，其余均为错误原因。

### POI掉落查询
    数据来源：https://db.kcwiki.org/drop/
    1、请求参数：
       "query"："area"，
       获取各海域、地图的id和名称。

    2、请求参数：
       "query"："map"，
       "mapno"：mapNo，
       获取地图的图片和战斗点数组。

    3、请求参数：
       "query"："point"，
       "mapno"：mapNo，
       "point"：pointName，
       可选参数（仅针对活动图）：
       "difficulty"：[3,2,1](三选一，分别表示甲、乙、丙),
       "assessment": [SAB,SA,S](三选一，分别表示各个包含的评价),
       获取该点的掉落数据。

### 带路制空速查
    数据来源：https://zh.kcwiki.org/wiki/%E5%88%B6%E7%A9%BA%E5%B8%A6%E8%B7%AF%E9%80%9F%E6%9F%A5
    1、请求参数：
       "query"："mapfast"，
       获取各海图的制空、带路、推荐配置信息。

### 远征信息查询
    数据来源：https://zh.kcwiki.org/wiki/%E8%BF%9C%E5%BE%81%E5%88%97%E8%A1%A8
    1、请求参数：
       "query"：expedition，
       获取各远征地图的要求、收获信息。

### 明石工厂
    数据来源：http://akashi-list.me/
    1、请求参数：
       "query"："akashilist"，
       "type"："all" / 明石装备类型id，
       获取今日改修列表信息。

    2、请求参数：
       "query"："akashiitem"，
       "wid"：装备id，
       获取某装备的改修详情。

    3、请求参数：
       "query"："thankslist"，
       获取明石工厂的贡献者名单数组。!!!注意!!! 使用明石工厂模块，前端必须实现该查询页面，样式自定！！！
       
### 任务列表
    数据来源：https://zh.kcwiki.org/wiki/%E4%BB%BB%E5%8A%A1
    1、请求参数：
    填坑中
