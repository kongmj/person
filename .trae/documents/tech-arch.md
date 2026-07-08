## 1. 架构设计

```mermaid
graph LR
    A[用户浏览器] --> B[前端应用]
    B --> C[Mock数据层]
    
    subgraph 前端应用
        B1[搜索模块]
        B2[应用详情模块]
        B3[链路关系图模块]
        B4[变更日历模块]
    end
    
    subgraph Mock数据层
        C1[应用数据]
        C2[依赖关系数据]
        C3[变更计划数据]
    end
```

## 2. 技术描述
- **前端**: React@18 + TypeScript + TailwindCSS@3 + Vite
- **状态管理**: Zustand
- **图标库**: Lucide React
- **图表库**: D3.js (用于链路关系图)
- **路由**: React Router DOM
- **数据**: Mock数据，无需后端

## 3. 路由定义
| 路由 | 用途 |
|------|------|
| / | 首页，应用搜索和列表展示 |
| /app/:id | 应用详情页，展示应用信息和链路图 |
| /calendar | 变更日历页，展示上下游变更计划 |

## 4. 数据模型

### 4.1 应用数据模型
```typescript
interface Application {
  id: string;
  name: string;
  code: string;
  owner: string;
  ownerEmail: string;
  riskLevel: 'low' | 'medium' | 'high';
  status: 'running' | 'warning' | 'error';
  description: string;
  createdAt: string;
  updatedAt: string;
}
```

### 4.2 依赖关系数据模型
```typescript
interface Dependency {
  id: string;
  sourceAppId: string;
  targetAppId: string;
  type: 'upstream' | 'downstream';
  dependencyType: 'api' | 'database' | 'message' | 'shared';
}
```

### 4.3 变更计划数据模型
```typescript
interface ChangePlan {
  id: string;
  appId: string;
  appName: string;
  title: string;
  description: string;
  changeType: 'deploy' | 'maintenance' | 'upgrade' | 'emergency';
  riskLevel: 'low' | 'medium' | 'high';
  scheduledDate: string;
  owner: string;
  status: 'pending' | 'in-progress' | 'completed' | 'cancelled';
  affectedApps: string[];
}
```

## 5. 项目结构
```
src/
├── components/
│   ├── AppCard.tsx          # 应用卡片组件
│   ├── SearchBar.tsx        # 搜索栏组件
│   ├── RiskBadge.tsx        # 风险等级徽章
│   ├── DependencyList.tsx   # 依赖列表组件
│   ├── LinkGraph.tsx        # 链路关系图组件
│   ├── Calendar.tsx         # 变更日历组件
│   └── Header.tsx           # 页面头部组件
├── pages/
│   ├── HomePage.tsx         # 首页
│   ├── AppDetailPage.tsx    # 应用详情页
│   └── CalendarPage.tsx     # 变更日历页
├── stores/
│   └── appStore.ts          # 应用状态管理
├── data/
│   └── mockData.ts          # Mock数据
├── types/
│   └── index.ts             # 类型定义
├── App.tsx
├── main.tsx
└── index.css
```

## 6. 核心功能实现

### 6.1 搜索功能
- 支持按子系统编号、应用名称模糊搜索
- 实时搜索，输入后自动过滤

### 6.2 链路关系图
- 使用 D3.js 力导向图展示应用间关系
- 支持拖拽、缩放交互
- 点击节点显示应用详情

### 6.3 变更日历
- 月视图展示变更计划
- 按风险等级颜色标记
- 悬停显示变更详情
