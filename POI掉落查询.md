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
