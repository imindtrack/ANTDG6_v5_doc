# Antd G6 相关使用说明

## 前言

G6 是一个强大的关系可视化图表，适用 React、Vue、及原生开发。由于其文档繁杂，且关系图又在前端开发中较少用到，因此相较于 echarts 图表，面对上级突然丢过来的关系图大多数人应该是和我一样对着 G6 文档发呆的。文档中自有黄金屋，文档中自有颜如玉，奈何峦嶂重重，实难相会也。且看我娓娓道来，揭开其神秘面纱

**注：本文档所有示例代码都是基于 G6 5.0.0 版本的，过往版本请自行校对是否存在相关 API**

## 1. 基本概念

G6 图表最重要的概念就是 data，而 data 由 node(节点) 和 eddge(边) 组成。其中 node 用来设置节点的样式，以及 node 在图表中的位置。而 edge 则是用来控制节点与节点之间的连接的，这不是必选项，但是 80%的场景下都是需要的配置的。下面是一个最基本的 G6 图表：

```html
<script src="https://unpkg.com/@antv/g6@5/dist/g6.min.js"></script>
<div id="container" style="width: 900px; height: 900px"></div>

<script>
  const data = {
    nodes: new Array(3).fill(0).map((item, index) => {
      return { id: `node${index + 1}`, data: { label: `node${index}-label` }, style: { x: Math.random() * 900, y: Math.random() * 900 } };
    }),
    edges: [
      { source: "node1", target: "node2" },
      { source: "node2", target: "node3" },
      { source: "node3", target: "node1" },
    ],
  };

  const graph = new G6.Graph({
    container: "container",
    data,
  });

  graph.render();
</script>
```

上述案例就是一个在容器内的随机位置构成的一个三角形结构，关于节点的位置计算，在后续的使用中也是极为重要的

### 边的类型

边的类型分为以下几种：

> line 直线边
> polyline 折线边
> quadratic 二次贝塞尔曲线边
> cubic 三次贝塞尔曲线边
> cubicVertical 垂直三次贝塞尔曲线边
> cubicHorizontal 水平三次贝塞尔曲线边

### 节点的高级应用

节点的位置设置，G6 提供了 position 属性，该属性是一个对象，对象中包含 x 和 y 两个属性，分别表示节点的 x 坐标和 y 坐标，但是在绝大多数环境下，我们都不会使用这种方式去自定义节点的位置，一般会使用自定义节点去设置相关属性，即使用 `register` 函数自定义节点
