```mermaid
flowchart LR
    A["Core / Left Module"]

    subgraph TopGroup[" "]
        direction TB
        B["Top Right Module"]
    end

    subgraph BottomGroup[" "]
        direction TB
        C["Bottom Right Module"]
    end

    %% 蓝色箭头组：3条向右，2条向左
    A --> B
    A --> B
    A --> B
    B --> A
    B --> A

    %% 绿色箭头组：5条向右，2条向左
    A --> C
    A --> C
    A --> C
    A --> C
    A --> C
    C --> A
    C --> A

    %% 配色样式（还原灰、蓝、绿模块及连线颜色）
    style A fill:#eceff1,stroke:#90a4ae,stroke-width:2px,rx:10,ry:10
    style B fill:#e3f2fd,stroke:#42a5f5,stroke-width:2px,rx:10,ry:10
    style C fill:#e8f5e9,stroke:#66bb6a,stroke-width:2px,rx:10,ry:10
    style TopGroup fill:none,stroke:none
    style BottomGroup fill:none,stroke:none

    linkStyle 0,1,2,3,4 stroke:#42a5f5,stroke-width:2px
    linkStyle 5,6,7,8,9,10,11 stroke:#66bb6a,stroke-width:2px
