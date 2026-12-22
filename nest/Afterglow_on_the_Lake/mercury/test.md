flowchart TD
    City[湖城] --> Lake[星落湖]
    City --> River[夕流河]
    City --> Hospital[湖城市第一医院]
    City --> School[湖城一中]
    Hospital --> Ward[霞远病房]
    School --> Classroom[千阳教室]

```mermaid
flowchart TD
    City[湖城] --> Lake[星落湖]
    City --> River[夕流河]
    City --> Hospital[湖城市第一医院]
    City --> School[湖城一中]
    Hospital --> Ward[霞远病房]
    School --> Classroom[千阳教室]
```

flowchart TD
    City[湖城]
    Lake[星落湖]
    River[夕流河]
    Hospital[湖城市第一医院]

A[文字]	矩形
A(文字)	圆角矩形
A([文字]) 胶囊形
A((文字)) 圆形
A{文字}	菱形（判断）
A[[文字]] 子程序框
A[(文字)] 数据库/圆柱形

--> 实线箭头
--- 实线，无箭头
-.-> 虚线箭头
==> 粗箭头

flowchart TD
    Lake[星落湖] -- 包含 --> City[湖城]
    Lake -->|位于| City

flowchart TD
    City[湖城] --> Lake[星落湖] --> Park[星落湖公园]

flowchart TD
    City[湖城] --> Lake[星落湖] & Hospital[湖城市第一医院] & School[湖城一中]

flowchart TD
    subgraph City[湖城]
        Lake[星落湖]
        Hospital[湖城市第一医院]
        School[湖城一中]
    end
    Hospital --> Ward[霞远病房]
    School --> Classroom[千阳教室]

%%
