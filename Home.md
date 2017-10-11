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
       获取各海域、地图的id和名称。形如：
       {"areaName":
          {"mapNo":"mapName",
           "mapNo":"mapName",
           ······
          },
        "areaName":
          {
            ······
          }
       }
       实例：
       {"1-鎮守府海域 (1)":
          {"11":"鎮守府正面海域 (1-1)",
           "12":"南西諸島沖 (1-2)",
           ······
          },
        "2-南西諸島海域 (2)":
          {
            ······
          }
       }

    2、请求参数：
       "query"："map"，
       "mapno"：mapNo，
       获取地图的图片和战斗点数组。形如：
       {"img":url,"point":String[pointName,pointName,······]}
       实例：
       {"img":
          "https://upload.kcwiki.org/commons/thumb/4/4a/Map1-1.png/600px-Map1-1.png",
        "point":
          ["A","B","C (Boss)"]
       }

    3、请求参数：
       "query"："point"，
       "mapno"：mapNo，
       "point"：pointName，
       可选参数（仅针对活动图）：
       "difficulty"：[3,2,1](三选一，分别表示甲、乙、丙),
       "assessment": [SAB,SA,S](三选一，分别表示各个包含的评价),
       获取该点的掉落数据。形如：
       {"非稀有": {
           "舰娘": {
           "是否稀有": boolean,
           "掉率": x%,
           "ship": 舰娘
           },
           ······
         },
         "稀有": {
           ······
         }
       } 
       实例：
       {"notrare": {
           "三日月": {
           "rare": "false",
           "rate": "0.003",
           "ship": "三日月"
           },
           ······
         },
         "rare": {
           ······
         }
       } 

### 带路制空速查
    数据来源：https://zh.kcwiki.org/wiki/%E5%88%B6%E7%A9%BA%E5%B8%A6%E8%B7%AF%E9%80%9F%E6%9F%A5
    1、请求参数：
       "query"："mapfast"，
       获取各海图的制空、带路、推荐配置信息。形如：
       {"areaName": {
            "mapID": [
                {
                    "bestaviation": 空确数值,
                    "enemyaviation": 敌方制空数值,
                    "betteraviation": 空优数值,
                    "guideline": 带路,
                    "url": wiki海图url,
                    "recommended": 建议阵容,
                    "raiders": 攻略
                }
            ],
            "mapID": [
                {
                    ······
                }
            ],
            ······
       }
       实例：
       {"镇守府海域": {
            "1-1": [
                {
                    "bestaviation": "null",
                    "enemyaviation": "null",
                    "betteraviation": "null",
                    "guideline": "无",
                    "url": "https://zh.kcwiki.org/wiki/1-1",
                    "recommended": "任意",
                    "raiders": "任意1~2艘以上舰船。"
                }
            ],
            "1-2": [
                {
                    "bestaviation": "null",
                    "enemyaviation": "null",
                    "betteraviation": "null",
                    "guideline": "无",
                    "url": "https://zh.kcwiki.org/wiki/1-2",
                    "recommended": "任意",
                    "raiders": "任意4艘以上舰船。"
                }
            ],
            ······
       }

### 远征信息查询
    数据来源：https://zh.kcwiki.org/wiki/%E8%BF%9C%E5%BE%81%E5%88%97%E8%A1%A8
    1、请求参数：
       "query"：expedition，
       获取各远征地图的要求、收获信息。形如：
       {"areaName": {
            "远征id": {
                "reward": String "null" / Array [itemName],
                "fuelused": 燃料消耗,
                "steel": 获得钢材,
                "ammo": 获得弹药,
                "fuel": 获得燃料,
                "appointedship": 钦点船只,
                "ammoused": 弹药消耗,
                "ship": 舰娘获得经验,
                "aluminum": 获得铝材,
                "admiral": 司令部获得经验,
                "bucket": 运输桶数量,
                "chinese": 远征中文名,
                "lowcount": 最低需要舰娘数,
                "japanese": 远征日文名,
                "fleetlevel": 最低舰队等级,
                "id": 远征id,
                "time": 远征时间,
                "flagshiplevel": 最低旗舰等级
            },
            "远征id": {
                ······
            },
            ······
       }
       实例：
       {"镇守府海域": {
            "1": {
                "reward": "null",
                "fuelused": "-3",
                "steel": "null",
                "ammo": "30",
                "fuel": "null",
                "appointedship": "任意",
                "ammoused": "null",
                "ship": "10",
                "aluminum": "null",
                "admiral": "10",
                "bucket": "null",
                "chinese": "练习航海",
                "lowcount": "2",
                "japanese": "練習航海",
                "fleetlevel": "null",
                "id": "1",
                "time": "00:15",
                "flagshiplevel": "1"
            },
            "2": {
                "reward": [
                    "高速修复材"
                ],
                "fuelused": "-5",
                "steel": "30",
                "ammo": "100",
                "fuel": "null",
                "appointedship": "任意",
                "ammoused": "null",
                "ship": "15",
                "aluminum": "null",
                "admiral": "20",
                "bucket": "null",
                "chinese": "长距离练习航海",
                "lowcount": "4",
                "japanese": "長距離練習航海",
                "fleetlevel": "null",
                "id": "2",
                "time": "00:30",
                "flagshiplevel": "2"
            },
            ······
       }

### 明石工厂
    数据来源：http://akashi-list.me/
    1、请求参数：
       "query"："akashilist"，
       "type"："all" / 明石装备类型id，
       获取今日改修列表信息。形如：
       {"装备id": {
            "id": 明石工厂装备id,
            "imgurl": 明石工厂装备图片url,
            "status": {
                "面板属性1": [
                    面板属性（与改修加成数组）
                ],
                "面板属性2": [
                    面板属性（与改修加成数组）
                ]
            },
            "秘书舰": [
                {
                    "imgurl": 明石工厂秘书舰图片url,
                    "weeks": [
                        该秘书舰允许改修的日期数组（日语）
                    ]
                }
            ],
            "title": 装备名字
        },
        "装备id": {
           ······
         }
       } 
       实例：
       {"w019": {
            "id": "w019",
            "imgurl": "http://akashi-list.me/img/weapon019.png",
            "status": {
                "aa": [
                    "2",
                    "+0.2",
                    "+0.4",
                    "+0.6",
                    "+0.8",
                    "+1.0",
                    "+1.2",
                    "+1.4",
                    "+1.6",
                    "+1.8",
                    "+2.0"
                ],
                "ar": [
                    "3"
                ]
            },
            "supportShip": [
                {
                    "imgurl": "http://akashi-list.me/img/s025.jpg",
                    "weeks": [
                        "日",
                        "月",
                        "火",
                        "水",
                        "木",
                        "金",
                        "土"
                    ]
                }
            ],
            "title": "九六式艦戦"
        },
        "w197": {
            ······
         }
       } 

       2、请求参数：
       "query"："akashiitem"，
       "wid"：装备id，
       获取某装备的改修详情。形如：
       {"resource": {
            "title": [
                "★",
                "開発資材",
                "改修資材",
                "消費装備"
            ],
            "level1": [    //0-5星消耗
                "不确保消耗 / 确保消耗",
                "不确保消耗 / 确保消耗",
                "是否消耗额外装备"
            ],
            "level2": [    //6-9星消耗
                "不确保消耗 / 确保消耗",
                "不确保消耗 / 确保消耗",
                "是否消耗额外装备"
            ],
            "MAX": [    //转换消耗
                "不确保消耗 / 确保消耗",
                "不确保消耗 / 确保消耗",
                "是否消耗额外装备"
            ],
            "upgrade": 转换产物
        },
        "status": {
            "改修属性": [
                改修加成数组
            ]
        }
    }
     实例：
     {"resource": {
            "title": [
                "★",
                "開発資材",
                "改修資材",
                "消費装備"
            ],
            "level1": [
                "2 / 5",
                "2 / 3",
                "-"
            ],
            "level2": [
                "3 / 6",
                "2 / 4",
                "九六式艦戦 × 1"
            ],
            "MAX": [
                "4 / 8",
                "3 / 5",
                "12.7mm単装機銃 × 2"
            ],
            "upgrade": "F4F-4"
        },
        "status": {
            "対空": [
                "+0.2",
                "+0.4",
                "+0.6",
                "+0.8",
                "+1.0",
                "+1.2",
                "+1.4",
                "+1.6",
                "+1.8",
                "+2.0"
            ]
        }
    }
    3、请求参数：
       "query"："thankslist"，
       获取明石工厂的贡献者名单数组。!!!注意!!! 使用明石工厂模块，前后端必须实现该接口，且需要向明石工厂单独申请授权！！！
       
### 任务列表
    数据来源：https://zh.kcwiki.org/wiki/%E4%BB%BB%E5%8A%A1
    1、请求参数：
    填坑中
