## 简单实用命令
```
step 1.
curl -XPOST http://localhost:9200/barcode/

step 2.
curl -XPOST http://localhost:9200/barcode/fulltext/_mapping -d'
{
    "fulltext": {
             "_all": {
            "indexAnalyzer": "mmseg",
            "searchAnalyzer": "mmseg",
            "store": "false"
        },
        "properties": {
            "barcode": {
                "type": "string",
                "store": "true",
                "term_vector": "with_positions_offsets",
                "indexAnalyzer": "mmseg",
                "searchAnalyzer": "mmseg",
                "include_in_all": "true",
                "boost": 8
            },
            "name": {
                "type": "string",
                "store": "true",
                "term_vector": "with_positions_offsets",
                "indexAnalyzer": "mmseg",
                "searchAnalyzer": "mmseg",
                "include_in_all": "true",
                "boost": 8
            },
            "brand": {
                "type": "string",
                "store": "true",
                "term_vector": "with_positions_offsets",
                "indexAnalyzer": "mmseg",
                "searchAnalyzer": "mmseg",
                "include_in_all": "true",
                "boost": 2
            },
            "spec": {
                "type": "string",
                "index": "no",
                "include_in_all": "true",
                "boost": 2
            },
            "company": {
                "type": "string",
                "index": "no"
            },
            "price": {
                "type": "double",
                "index": "no"
            },
            "remoteUrl": {
                "type": "string",
                "index": "no"
            }
        }
    }
}'



# insert
curl -XPOST http://localhost:9200/barcode/fulltext/6927260250133 -d'
{
    "barcode":"6927260250133",
    "name":"PVC袋装花边剪刀",
    "brand":"公主",
    "spec":"P5013",
    "company":"广东联众文具有限公司",
    "price":"9.00",
    "remoteUrl":"http://wenku.baidu.com/img/fb149bc16137ee06eff91827",
    "imgUrl":""
}'

# Query:
1.
curl -XPOST http://localhost:9200/barcode/fulltext/_search  -d'
{
    "query" : { "term" : { "_all" : "中国" }}
}'
2.
curl -XPOST http://192.168.20.96:9200/barcode/fulltext/_search?q=中国
```