# 生活账单记录系统 - 技术架构文档

## 1. 架构设计

```mermaid
graph TB
    subgraph "前端层"
        A[React 应用] --> B[状态管理 Context]
        A --> C[路由 React Router]
    end

    subgraph "数据层"
        D[Local Storage] --> E[账单数据]
        D --> F[分类配置]
        D --> G[用户设置]
    end

    A --> D
```

## 2. 技术描述
- **前端框架**: React@18 + TypeScript
- **样式方案**: Tailwind CSS@3 + 自定义CSS变量
- **构建工具**: Vite
- **图表库**: Recharts(轻量级React图表库)
- **图标库**: Lucide React(现代开源图标)
- **路由**: React Router DOM@6
- **数据存储**: Local Storage(客户端本地存储)
- **初始化工具**: Vite初始化工具

## 3. 路由定义
| 路由 | 用途 | 组件 |
|------|------|------|
| / | 首页,展示支出图标和概览 | HomePage |
| /add | 记账页面,添加新账单 | AddBillPage |
| /statistics | 统计页面,图表分析 | StatisticsPage |
| /detail/:id | 账单详情页面 | BillDetailPage |

## 4. 数据模型

### 4.1 数据模型定义

```mermaid
erDiagram
    BILL ||--o| CATEGORY : belongs_to
    BILL {
        string id PK
        string type "income/expense"
        float amount
        string category_id FK
        string description
        datetime created_at
        datetime updated_at
    }
    CATEGORY {
        string id PK
        string name
        string icon
        string color
        string gradient
        string type "income/expense"
    }
```

### 4.2 数据定义语言

#### 账单数据结构 (TypeScript)
```typescript
interface Bill {
  id: string;
  type: 'income' | 'expense';
  amount: number;
  categoryId: string;
  description?: string;
  createdAt: string;
  updatedAt: string;
}
```

#### 分类数据结构 (TypeScript)
```typescript
interface Category {
  id: string;
  name: string;
  icon: string;
  color: string;
  gradient: string;
  type: 'income' | 'expense';
}
```

#### Local Storage 键值
- `bill_tracker_bills`: 账单数据数组
- `bill_tracker_categories`: 分类配置数据
- `bill_tracker_settings`: 用户设置(主题、货币符号等)

### 4.3 初始分类数据
```typescript
const defaultCategories: Category[] = [
  { id: 'food', name: '餐饮', icon: 'UtensilsCrossed', color: '#FF6B6B', gradient: 'from-orange-400 to-red-500', type: 'expense' },
  { id: 'transport', name: '交通', icon: 'Car', color: '#4ECDC4', gradient: 'from-cyan-400 to-blue-500', type: 'expense' },
  { id: 'shopping', name: '购物', icon: 'ShoppingBag', color: '#FF69B4', gradient: 'from-pink-400 to-purple-500', type: 'expense' },
  { id: 'entertainment', name: '娱乐', icon: 'Gamepad2', color: '#9B59B6', gradient: 'from-purple-400 to-purple-600', type: 'expense' },
  { id: 'medical', name: '医疗', icon: 'Heart', color: '#E74C3C', gradient: 'from-red-400 to-red-600', type: 'expense' },
  { id: 'education', name: '教育', icon: 'BookOpen', color: '#2ECC71', gradient: 'from-green-400 to-green-600', type: 'expense' },
  { id: 'housing', name: '居住', icon: 'Home', color: '#D35400', gradient: 'from-amber-500 to-orange-600', type: 'expense' },
  { id: 'other', name: '其他', icon: 'MoreHorizontal', color: '#95A5A6', gradient: 'from-gray-400 to-gray-600', type: 'expense' },
  { id: 'salary', name: '工资', icon: 'Wallet', color: '#F39C12', gradient: 'from-yellow-400 to-orange-500', type: 'income' },
  { id: 'bonus', name: '奖金', icon: 'Gift', color: '#E67E22', gradient: 'from-orange-400 to-red-500', type: 'income' },
  { id: 'investment', name: '投资', icon: 'TrendingUp', color: '#3498DB', gradient: 'from-blue-400 to-blue-600', type: 'income' },
  { id: 'other_income', name: '其他收入', icon: 'PlusCircle', color: '#1ABC9C', gradient: 'from-teal-400 to-green-500', type: 'income' }
];
```

## 5. 核心组件架构

```mermaid
graph TD
    App --> Layout
    Layout --> Header
    Layout --> MainContent
    Layout --> BottomNav

    MainContent --> HomePage
    MainContent --> AddBillPage
    MainContent --> StatisticsPage
    MainContent --> BillDetailPage

    HomePage --> CategoryIconGrid
    HomePage --> MonthlyOverview
    HomePage --> RecentBills

    AddBillPage --> TypeSelector
    AddBillPage --> CategorySelector
    AddBillPage --> AmountInput
    AddBillPage --> DescriptionInput

    StatisticsPage --> TimeRangeSelector
    StatisticsPage --> TrendChart
    StatisticsPage --> PieChart

    BillDetailPage --> BillInfo
    BillDetailPage --> DeleteButton
```

## 6. 性能优化策略
- **数据缓存**: 使用React Context缓存账单数据,减少Local Storage读取
- **虚拟列表**: 最近账单列表使用虚拟滚动(如果数据量大)
- **懒加载**: 图表组件按需加载
- **防抖**: 金额输入和搜索功能使用防抖
- **本地存储优化**: 批量操作时合并更新,减少写入次数

## 7. 用户体验优化
- **即时反馈**: 所有操作都有动画和视觉反馈
- **数据持久化**: 自动保存,无需手动提交
- **空状态设计**: 无数据时展示友好的引导界面
- **错误处理**: 完善的错误提示和边界处理
- **快捷操作**: 支持键盘快捷键和手势操作