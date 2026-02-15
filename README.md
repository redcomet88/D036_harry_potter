# D036 vue+django哈利波特知识图谱可视化系统

> 完整项目收费，可联系QQ: 81040295 微信: mmdsj186011 注明从github来的，谢谢！
也可以关注我的B站： 麦麦大数据 https://space.bilibili.com/1583208775
> 

up主B站：  **麦麦大数据**
关注B站，有好处！

编号:  D036
## 视频
https://www.bilibili.com/video/BV1gQ4y1s7y9/
## 1 系统简介
系统简介：本系统是一个基于Vue和Django构建的哈利波特知识图谱可视化问答系统，旨在为用户提供一个直观、互动的哈利波特知识探索平台。系统的核心功能包括哈利波特知识图谱的可视化展示、以及用户管理模块。主要功能模块包括：首页，展示系统的基本功能和知识图谱的概览；知识图谱可视化，通过关系图展示哈利波特人物间的关联，并支持用户交互操作；以及用户管理模块，包含用户登录、注册和个人设置功能（包括修改头像、个人信息及密码），确保用户体验的个性化和系统的安全性。
## 2 功能设计
该系统采用B/S（浏览器/服务器）架构模式，前端基于Vue.js框架构建，利用HTML、CSS、JavaScript以及Vue生态系统中的组件（如Vuex用于状态管理，Vue Router用于路由导航）开发用户界面，提供丰富的交互功能。前端通过RESTful API与Django后端进行数据交互，后端负责处理业务逻辑并提供数据接口。系统使用MySQL数据库存储用户信息和结构化数据，同时采用Neo4j图数据库存储哈利波特人物间的关系数据，以实现高效的图数据查询和可视化展示。系统还支持用户通过问答功能与知识图谱进行交互，后端通过自然语言处理或规则引擎对用户输入的查询进行解析，并从知识图谱中检索相关信息返回给用户。
### 2.1系统架构图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/784455f769414425af06c3991dda6861.png)
### 2.2 功能模块图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/299429ffdaad4dce9aa5d1b021409be5.png)
## 3 功能展示
### 3.1 知识图谱构造
利用csv文件中的三元组信息，使用python代码导入知识图谱到neo4j中。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8a2c6cf67cb7474a985016647f9ca70d.png)
在neo4j中也可以查看构造的知识图谱：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/11400f9e73944f348cd54d531ddbd169.png)
### 3.2 登录 & 注册
登录界面背景是一个视频，展示和本文系统主题相匹配的内容，登录和注册界面在一个界面下，通过按钮来切换，注册界面输入用户名和密码，会检查这个用户是否存在，登录界面则要检查用户名是否存在以及用户名密码是否正确：  
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e1443a8980bb4ce88b7fd4196db51b97.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/47673cbd5bfa478292e612833d95489c.png)
### 3.3 知识图谱可视化
如果通过校验，则可以进入主页，在主页是一个左侧菜单，右侧操作面板的布局，右上角是登录用户的头像和退出按钮。
通过知识图谱可视化，可以查看《哈利波特》人物关系图，也可以输入关键词进行查询知识图谱子图：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/19a8a08a0f3b41eab81470b02c8fcdf0.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2959c36833124c628455cf12120d526a.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5315e49f92ac4eeb86238a7b73b360a6.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2e8ade3c8ece447f984b8b2452677972.png)

### 3.4 个人设置
个人设置方面包含了**用户信息修改**、**密码修改**功能。
用户信息修改中可以上传头像，完成用户的头像个性化设置，也可以修改用户其他信息。
修改密码需要输入用户旧密码和新密码，验证旧密码成功后，就可以完成密码修改。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/0edbba071d584cc5bd7b01165eaf992e.png)
## 4程序代码
### 4.1 代码说明
代码介绍：本项目旨在构建一个交互式的哈利波特人物知识图谱可视化系统，利用Vue.js框架和ECharts库来实现。系统以哈利波特系列中的人物为节点，展示他们之间的关系。用户可以通过模糊查询功能搜索特定人物，系统将动态更新知识图谱，显示相关联的人物和关系。系统不仅提供直观的可视化界面，还支持交互操作，提升用户体验。
### 4.2 流程图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f3bee3af73c0430ba7db077a59736ed1.png)

### 4.3 代码实例
```python
<template>
  <div id="app">
    <div class="search-container">
      <input v-model="searchKey" type="text" placeholder="搜索人物...">
      <button @click="handleSearch">搜索</button>
    </div>
    <div id="chart" style="width: 100%; height: 600px;"></div>
  </div>
</template>

<script>
import echarts from 'echarts'

export default {
  data() {
    return {
      chart: null,
      searchKey: '',
      // 示例数据格式，实际数据应从后端获取
      graphData: {
        nodes: [],
        edges: []
      }
    }
  },
  mounted() {
    this.chart = echarts.init(document.getElementById('chart'))
    this.initGraph()
  },
  methods: {
    initGraph() {
      // 获取初始图表数据（示例数据）
      this.graphData = {
        nodes: [
          { id: 'Harry', name: '哈利波特' },
          { id: 'Hermione', name: '赫敏' },
          { id: 'Ron', name: '罗恩' },
          { id: 'Voldemort', name: '伏地魔' }
        ],
        edges: [
          { source: 'Harry', target: 'Hermione', label: '朋友' },
          { source: 'Harry', target: 'Ron', label: '朋友' },
          { source: 'Voldemort', target: 'Harry', label: '敌人' }
        ]
      }
      this.drawGraph()
    },
    drawGraph() {
      const option = {
        title: {
          text: '哈利波特人物知识图谱'
        },
        series: [
          {
            type: 'graph',
            layout: 'force',
            data: this.graphData.nodes,
            edges: this.graphData.edges,
            focusNodePadding: 10,
            itemStyle: {
              color: '#fff',
              borderColor: '#333',
              borderWidth: 1,
              label: {
                show: true,
                formatter: '{b}'
              }
            },
            lineStyle: {
              color: '#666',
              width: 1
            }
          }
        ]
      }
      this.chart.setOption(option)
    },
    handleSearch() {
      // 发送模糊查询请求，获取相关数据
      // 示例代码中，进行简单的客户端过滤
      const filteredNodes = this.graphData.nodes.filter(node => 
        node.name.toLowerCase().includes(this.searchKey.toLowerCase())
      )
      // 更新图表
      this.graphData.nodes = filteredNodes
      this.drawGraph()
    }
  }
}
</script>

<style>
.search-container {
  margin: 20px;
  padding: 10px;
  display: flex;
  gap: 10px;
}
</style>

```
