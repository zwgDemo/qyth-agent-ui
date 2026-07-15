<template>
  <div class="app-container opc-dashboard">
    <section class="hero-card">
      <div class="hero-copy">
        <div class="hero-heading">
          <div>
            <h1>早上好，张总！ <span class="wave">👋</span></h1>
            <p>我是你的 AI CEO 助手，已为你生成今日经营简报</p>
          </div>
          <div class="date-chip">
            <el-icon><Calendar /></el-icon>
            <span>2026-07-14&nbsp;&nbsp;星期二</span>
          </div>
        </div>

        <div class="hero-panels">
          <div class="health-panel">
            <div class="panel-label">企业健康度</div>
            <div class="health-score">
              <strong>86</strong><span>分</span><b>良好</b>
            </div>
            <div class="health-meta">较昨日 <em>↑ 5分</em></div>
            <div class="health-progress"><i /></div>
          </div>

          <div class="brief-panel">
            <div class="panel-label">AI 今日建议（3条重点）</div>
            <div v-for="item in heroSuggestions" :key="item.text" class="brief-item">
              <span class="status-dot" :class="item.level" />
              <span class="brief-text">{{ item.text }}</span>
              <span class="level-tag" :class="item.level">{{ item.tag }}</span>
            </div>
          </div>
        </div>
      </div>

      <div class="hero-visual" aria-hidden="true">
        <span class="orb orb-one" />
        <span class="orb orb-two" />
        <div class="robot">
          <div class="robot-antenna"><i /></div>
          <div class="robot-head">
            <i class="robot-ear left" />
            <i class="robot-ear right" />
            <div class="robot-face"><i /><i /><b /></div>
          </div>
          <div class="robot-body"><i /></div>
          <div class="robot-arm left"><i /></div>
          <div class="robot-arm right"><i /></div>
          <div class="robot-shadow" />
        </div>
        <button class="report-button" type="button">查看完整分析报告</button>
      </div>
    </section>

    <section class="metrics-grid">
      <article v-for="metric in metrics" :key="metric.title" class="metric-card">
        <div class="metric-title">
          <span class="metric-icon" :style="{ color: metric.color, background: metric.tint }">
            <el-icon><component :is="metric.icon" /></el-icon>
          </span>
          {{ metric.title }}
        </div>
        <div class="metric-value"><small v-if="metric.prefix">{{ metric.prefix }}</small>{{ metric.value }}<small v-if="metric.suffix">{{ metric.suffix }}</small></div>
        <div class="metric-change">{{ metric.caption }} <em :class="metric.trend">{{ metric.change }}</em></div>
        <svg class="sparkline" viewBox="0 0 150 42" preserveAspectRatio="none" aria-hidden="true">
          <defs>
            <linearGradient :id="`spark-${metric.key}`" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0" :stop-color="metric.color" stop-opacity="0.23" />
              <stop offset="1" :stop-color="metric.color" stop-opacity="0" />
            </linearGradient>
          </defs>
          <polygon :points="`0,42 ${metric.points} 150,42`" :fill="`url(#spark-${metric.key})`" />
          <polyline :points="metric.points" :stroke="metric.color" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
      </article>
    </section>

    <section class="workspace-grid">
      <article class="dashboard-card team-panel">
        <header class="card-header">
          <h2>我的AI团队</h2>
          <button type="button">全部员工 <el-icon><ArrowRight /></el-icon></button>
        </header>
        <div class="team-grid">
          <div v-for="member in teamMembers" :key="member.name" class="member-card">
            <div class="member-avatar" :class="member.theme">{{ member.avatar }}</div>
            <div class="member-info">
              <strong>{{ member.name }}</strong>
              <span>{{ member.role }}</span>
              <small><i :class="member.status" />{{ member.note }}</small>
            </div>
          </div>
          <button class="add-member" type="button">
            <span>＋</span>
            <div><strong>添加AI员工</strong><small>创建你的专属AI员工</small></div>
          </button>
        </div>
      </article>

      <article class="dashboard-card advice-panel">
        <header class="card-header"><h2>AI 今日建议</h2></header>
        <div class="advice-list">
          <div v-for="item in advices" :key="item.title" class="advice-item" :class="item.level">
            <div class="advice-badge">{{ item.icon }}</div>
            <div class="advice-body">
              <b>{{ item.label }}</b>
              <strong>{{ item.title }}</strong>
              <span>{{ item.detail }}</span>
            </div>
            <button type="button">{{ item.action }}</button>
          </div>
        </div>
      </article>

      <article class="dashboard-card risk-panel">
        <header class="card-header">
          <h2>风险预警</h2>
          <button type="button">更多 <el-icon><ArrowRight /></el-icon></button>
        </header>
        <div class="risk-list">
          <div v-for="item in risks" :key="item.title" class="risk-item" :class="item.level">
            <span class="risk-icon">{{ item.icon }}</span>
            <div>
              <b>{{ item.label }}</b>
              <strong>{{ item.title }}</strong>
              <small>{{ item.detail }}</small>
            </div>
            <time>{{ item.time }}</time>
          </div>
        </div>
      </article>
    </section>

    <section class="analysis-grid">
      <article class="dashboard-card trend-panel">
        <header class="card-header trend-header">
          <div>
            <h2>经营趋势分析</h2>
            <div class="chart-tabs">
              <button class="active" type="button">销售额</button>
              <button type="button">利润</button>
              <button type="button">现金流</button>
              <button type="button">客户增长</button>
            </div>
          </div>
          <div class="chart-tools">
            <button type="button">近14天 <el-icon><Calendar /></el-icon></button>
            <button type="button" aria-label="下载"><el-icon><Download /></el-icon></button>
          </div>
        </header>
        <div class="trend-chart">
          <div class="y-axis"><span>80,000</span><span>60,000</span><span>40,000</span><span>20,000</span><span>0</span></div>
          <div class="chart-canvas">
            <svg viewBox="0 0 720 175" preserveAspectRatio="none" aria-label="近14天销售额趋势">
              <defs>
                <linearGradient id="area-gradient" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0" stop-color="#2f7df6" stop-opacity="0.22" />
                  <stop offset="1" stop-color="#2f7df6" stop-opacity="0" />
                </linearGradient>
              </defs>
              <g class="grid-lines"><line x1="0" y1="15" x2="720" y2="15"/><line x1="0" y1="52" x2="720" y2="52"/><line x1="0" y1="89" x2="720" y2="89"/><line x1="0" y1="126" x2="720" y2="126"/><line x1="0" y1="163" x2="720" y2="163"/></g>
              <polygon points="0,145 55,142 110,129 165,117 220,95 275,92 330,72 385,68 440,77 495,76 550,78 605,70 660,72 720,69 720,175 0,175" fill="url(#area-gradient)" />
              <polyline points="0,145 55,142 110,129 165,117 220,95 275,92 330,72 385,68 440,77 495,76 550,78 605,70 660,72 720,69" fill="none" stroke="#2475f3" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" vector-effect="non-scaling-stroke" />
              <g class="chart-dots"><circle cx="0" cy="145" r="3"/><circle cx="55" cy="142" r="3"/><circle cx="110" cy="129" r="3"/><circle cx="165" cy="117" r="3"/><circle cx="220" cy="95" r="3"/><circle cx="275" cy="92" r="3"/><circle cx="330" cy="72" r="3"/><circle cx="385" cy="68" r="3"/><circle cx="440" cy="77" r="3"/><circle cx="495" cy="76" r="3"/><circle cx="550" cy="78" r="3"/><circle cx="605" cy="70" r="3"/><circle cx="660" cy="72" r="3"/><circle cx="720" cy="69" r="3"/></g>
            </svg>
            <div class="chart-tooltip"><b>07-10</b><span><i />销售额：58,600</span></div>
            <div class="x-axis"><span v-for="date in chartDates" :key="date">{{ date }}</span></div>
          </div>
        </div>
      </article>

      <article class="dashboard-card task-panel">
        <header class="card-header">
          <h2>待办任务</h2>
          <button type="button">全部任务（12）<el-icon><ArrowRight /></el-icon></button>
        </header>
        <div class="task-list">
          <div v-for="task in tasks" :key="task.title" class="task-item">
            <i class="task-check" />
            <span>{{ task.title }}</span>
            <time :class="task.urgent ? 'urgent' : ''">{{ task.time }}</time>
            <b v-if="task.tag" :class="task.tagClass">{{ task.tag }}</b>
          </div>
        </div>
      </article>
    </section>

    <section class="dashboard-card quick-panel">
      <header class="card-header"><h2>快速入口</h2></header>
      <div class="quick-grid">
        <button v-for="entry in quickEntries" :key="entry.title" type="button">
          <span :style="{ color: entry.color, background: entry.tint }"><el-icon><component :is="entry.icon" /></el-icon></span>
          {{ entry.title }}
        </button>
      </div>
    </section>
  </div>
</template>

<script setup name="Index">
const heroSuggestions = [
  { text: '客户A已15天未付款，建议今天跟进回款', tag: '高', level: 'high' },
  { text: '产品B库存不足，建议采购500件', tag: '中', level: 'medium' },
  { text: '广告ROI下降12%，建议优化投放策略', tag: '低', level: 'low' }
]

const metrics = [
  { key: 'sales', title: '今日销售额', icon: 'TrendCharts', prefix: '￥', value: '56,800', caption: '较昨日', change: '↑ 12.5%', trend: 'up', color: '#2878f0', tint: '#e9f2ff', points: '0,33 12,28 24,30 36,17 48,14 60,29 72,25 84,28 96,23 108,26 120,14 132,9 144,13 150,7' },
  { key: 'profit', title: '本月利润', icon: 'Wallet', prefix: '￥', value: '128,000', caption: '利润率', change: '23%', trend: 'danger', color: '#844cf4', tint: '#f1eaff', points: '0,32 12,28 24,29 36,23 48,14 60,31 72,24 84,15 96,28 108,25 120,6 132,14 144,31 150,34' },
  { key: 'cash', title: '现金余额', icon: 'Money', prefix: '￥', value: '680,000', caption: '可支撑', change: '120 天', trend: 'danger', color: '#19b977', tint: '#e6f8f0', points: '0,31 12,29 24,20 36,16 48,27 60,32 72,24 84,30 96,27 108,12 120,8 132,19 144,26 150,34' },
  { key: 'customer', title: '客户总数', icon: 'User', value: '258', caption: '新增', change: '15 ↑', trend: 'danger', color: '#ff8a1f', tint: '#fff1e4', points: '0,32 12,29 24,22 36,10 48,27 60,30 72,24 84,29 96,20 108,25 120,11 132,17 144,5 150,17' },
  { key: 'orders', title: '待处理订单', icon: 'Tickets', value: '23', caption: '较昨日', change: '↓ 3', trend: 'up', color: '#15afc1', tint: '#e3f8fa', points: '0,31 12,29 24,22 36,12 48,19 60,31 72,26 84,30 96,21 108,25 120,10 132,6 144,21 150,28' },
  { key: 'risk', title: '库存风险', icon: 'Warning', value: '3', suffix: '项', caption: '需要关注', change: '', trend: '', color: '#ff4c4c', tint: '#ffebeb', points: '0,5 12,28 24,32 36,18 48,31 60,34 72,29 84,35 96,31 108,20 120,13 132,26 144,29 150,33' }
]

const teamMembers = [
  { name: 'AI CEO', role: '公司经营总指挥', note: '分析完成', avatar: '🤖', theme: 'blue', status: 'online' },
  { name: 'AI 财务经理', role: '财务分析与风险控制', note: '发现 2 个异常', avatar: '🧑🏻‍💼', theme: 'orange', status: 'warning' },
  { name: 'AI 销售经理', role: '客户跟进与商机挖掘', note: '发现 5 个商机', avatar: '👩🏻‍💼', theme: 'navy', status: 'online' },
  { name: 'AI 运营经理', role: '营销推广与内容生成', note: '内容已生成 8 篇', avatar: '👩🏻‍💻', theme: 'purple', status: 'online' },
  { name: 'AI 采购经理', role: '采购计划与供应管理', note: '库存预警 3 项', avatar: '🤖', theme: 'green', status: 'warning' }
]

const advices = [
  { label: '高优先级', title: '客户A（上海科技）已15天未付款，金额￥26,800', detail: '建议：今日联系客户跟进回款', action: '去处理', icon: '✦', level: 'high' },
  { label: '中优先级', title: '产品B（智能手表）库存不足，当前仅剩 45 件', detail: '建议：立即采购 500 件', action: '去处理', icon: '◈', level: 'medium' },
  { label: '机会发现', title: '客户C近期浏览频繁，有追加订单意向', detail: '建议：主动联系，提供优惠方案', action: '去跟进', icon: '◎', level: 'low' }
]

const risks = [
  { label: '高风险', title: '广告成本上涨 35%', detail: 'ROI 降至 1.2，低于行业平均', time: '2 小时前', icon: '▲', level: 'high' },
  { label: '中风险', title: '库存周转率下降 18%', detail: '部分产品积压严重', time: '5 小时前', icon: '▲', level: 'medium' },
  { label: '低风险', title: '客户集中度过高', detail: '前3大客户占比 62%', time: '1 天前', icon: '●', level: 'low' }
]

const tasks = [
  { title: '审核采购订单 PO-20250714-001', time: '今天 10:00 截止', tag: '紧急', tagClass: 'red', urgent: true },
  { title: '跟进客户A回款事宜', time: '今天 18:00 截止', tag: '重要', tagClass: 'orange' },
  { title: '查看AI生成的营销方案', time: '明天 12:00 截止' },
  { title: '确认财务月度报表', time: '7月16日 截止' },
  { title: '参加项目进度会议', time: '7月16日 15:00' }
]

const chartDates = ['07-01', '07-02', '07-03', '07-04', '07-05', '07-06', '07-07', '07-08', '07-09', '07-10', '07-11', '07-12', '07-13', '07-14']

const quickEntries = [
  { title: '创建AI员工', icon: 'UserFilled', color: '#2878f0', tint: '#e9f2ff' },
  { title: '上传企业资料', icon: 'UploadFilled', color: '#10ae72', tint: '#e3f7ef' },
  { title: '导入销售数据', icon: 'Briefcase', color: '#ff901f', tint: '#fff0df' },
  { title: '连接金蝶', icon: 'Connection', color: '#2878f0', tint: '#e9f2ff' },
  { title: '经营分析', icon: 'DataAnalysis', color: '#7d43ef', tint: '#f0e8ff' },
  { title: '新建任务', icon: 'Memo', color: '#8e4df2', tint: '#f2eaff' },
  { title: '智能问答', icon: 'ChatDotRound', color: '#2878f0', tint: '#e9f2ff' },
  { title: '帮助中心', icon: 'QuestionFilled', color: '#8a50ed', tint: '#f2ebff' }
]
</script>

<style scoped lang="scss">
$blue: #2475f3;
$text: #172033;
$muted: #71809a;
$border: #e7edf5;

* { box-sizing: border-box; }

.opc-dashboard {
  min-height: 100vh;
  padding: 16px;
  background: #f4f7fb;
  color: $text;
  font-family: Inter, "PingFang SC", "Microsoft YaHei", sans-serif;
}

button { font: inherit; }

.dashboard-card,
.metric-card,
.hero-card {
  border: 1px solid rgba(223, 231, 242, 0.82);
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 5px 16px rgba(30, 64, 120, 0.07);
}

.hero-card {
  position: relative;
  display: flex;
  min-height: 272px;
  padding: 22px 24px 18px;
  overflow: hidden;
  background: linear-gradient(114deg, #f6fbff 0%, #e8f4ff 46%, #cfe4ff 100%);
}

.hero-card::before {
  position: absolute;
  inset: 0;
  content: "";
  background: radial-gradient(circle at 78% 18%, rgba(255,255,255,.95), transparent 17%), radial-gradient(circle at 88% 72%, rgba(126,87,255,.13), transparent 24%);
}

.hero-copy { position: relative; z-index: 2; flex: 1; min-width: 0; }

.hero-heading {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
}

.hero-heading h1 { margin: 0 0 7px; color: #101828; font-size: 26px; line-height: 1.35; font-weight: 750; }
.hero-heading p { margin: 0; color: #52627c; font-size: 14px; }
.wave { display: inline-block; margin-left: 6px; transform: rotate(-8deg); }

.date-chip {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  border: 1px solid #d9e6f7;
  border-radius: 8px;
  background: rgba(255,255,255,.9);
  color: #3c4a5f;
  font-size: 12px;
  white-space: nowrap;
}

.hero-panels { display: grid; grid-template-columns: 258px minmax(330px, 390px); gap: 14px; margin-top: 18px; }
.health-panel, .brief-panel { min-height: 139px; padding: 17px 18px; border: 1px solid rgba(220,232,246,.82); border-radius: 10px; background: rgba(255,255,255,.74); }
.panel-label { margin-bottom: 10px; color: #202a3a; font-size: 14px; font-weight: 650; }
.health-score { display: flex; align-items: center; gap: 5px; }
.health-score strong { color: #182135; font-size: 42px; line-height: 1; }
.health-score span { align-self: flex-end; margin-bottom: 5px; font-size: 14px; font-weight: 600; }
.health-score b { margin-left: 17px; padding: 8px 18px; border-radius: 8px; background: #dcf7e9; color: #139d5d; font-size: 16px; }
.health-meta { margin: 1px 0 7px; text-align: right; color: #6c7b91; font-size: 12px; }
.health-meta em { color: #13a665; font-style: normal; }
.health-progress { height: 8px; overflow: hidden; border-radius: 8px; background: #dbe6eb; }
.health-progress i { display: block; width: 72%; height: 100%; border-radius: inherit; background: linear-gradient(90deg, #1cc36f, #1aaa6d); }
.brief-panel { padding-top: 16px; }
.brief-item { display: grid; grid-template-columns: 9px 1fr 28px; align-items: center; gap: 8px; min-height: 31px; font-size: 12px; }
.status-dot { width: 7px; height: 7px; border-radius: 50%; box-shadow: 0 0 0 4px rgba(0,0,0,.025); }
.status-dot.high { background: #ff4f55; }.status-dot.medium { background: #ff9d27; }.status-dot.low { background: #21bd78; }
.brief-text { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.level-tag { justify-self: end; width: 25px; padding: 3px 0; border-radius: 12px; text-align: center; }
.level-tag.high { background:#ffe7e8; color:#ef474c; }.level-tag.medium { background:#fff0dc; color:#f18a0a; }.level-tag.low { background:#dcf7eb; color:#13a96d; }

.hero-visual { position: relative; z-index: 2; width: 315px; flex: 0 0 315px; }
.orb { position: absolute; border-radius: 50%; background: rgba(255,255,255,.5); filter: blur(1px); }
.orb-one { right: 17px; top: 29px; width: 35px; height: 35px; }.orb-two { left: 34px; bottom: 52px; width: 18px; height: 18px; }
.robot { position: absolute; left: 68px; top: 37px; width: 165px; height: 166px; filter: drop-shadow(0 15px 12px rgba(43,100,200,.18)); }
.robot-antenna { position:absolute; left:81px; top:0; width:3px; height:18px; border-radius:3px; background:#8db9ef; }
.robot-antenna i { position:absolute; left:-4px; top:-5px; width:11px; height:11px; border:3px solid white; border-radius:50%; background:#4f9cff; box-shadow:0 1px 4px #62a2ed; }
.robot-head { position:absolute; left:37px; top:14px; width:92px; height:66px; border:6px solid #fff; border-radius:31px 31px 27px 27px; background:linear-gradient(145deg,#eef7ff,#bcdcff); box-shadow:inset -8px -5px 15px rgba(63,133,216,.22); }
.robot-face { position:absolute; inset:8px 9px 9px; overflow:hidden; border-radius:20px; background:linear-gradient(160deg,#09152d,#072c64); box-shadow:inset 0 0 9px #1b67d8; }
.robot-face i { position:absolute; top:15px; width:10px; height:17px; border-radius:8px; background:#2da7ff; box-shadow:0 0 7px #31aaff; }.robot-face i:first-child { left:18px; }.robot-face i:nth-child(2) { right:18px; }
.robot-face b { position:absolute; left:32px; bottom:8px; width:13px; height:4px; border-radius:50%; border-bottom:2px solid #46c7ff; }
.robot-ear { position:absolute; top:19px; width:12px; height:28px; border:4px solid white; border-radius:8px; background:#57a9ef; }.robot-ear.left{left:-14px}.robot-ear.right{right:-14px}
.robot-body { position:absolute; left:48px; top:76px; width:70px; height:67px; border:6px solid white; border-radius:22px 22px 30px 30px; background:linear-gradient(145deg,#ddebff,#8bbef3); box-shadow:inset -8px -7px 15px rgba(50,107,199,.2); }
.robot-body i { position:absolute; left:23px; top:18px; width:16px; height:16px; border:4px solid #fff; border-radius:50%; background:#24a7ef; box-shadow:0 0 0 3px rgba(56,159,237,.25); }
.robot-arm { position:absolute; top:85px; width:48px; height:18px; border:5px solid #fff; border-radius:15px; background:#9bc8f6; transform-origin:center; }.robot-arm.left{left:12px;transform:rotate(30deg)}.robot-arm.right{right:5px;top:69px;transform:rotate(-46deg)}
.robot-arm i { position:absolute; right:-10px; top:-7px; width:19px; height:23px; border:5px solid white; border-radius:50%; background:#6facf0; }
.robot-shadow { position:absolute; left:38px; bottom:5px; width:98px; height:12px; border-radius:50%; background:rgba(55,112,191,.18); filter:blur(5px); }
.report-button { position:absolute; right:0; bottom:0; padding:12px 20px; border:0; border-radius:8px; background:linear-gradient(120deg,#6c49f5,#7d2fe9); color:#fff; box-shadow:0 8px 16px rgba(106,62,234,.25); cursor:pointer; font-weight:650; }

.metrics-grid { display:grid; grid-template-columns:repeat(6,minmax(0,1fr)); gap:8px; margin-top:12px; }
.metric-card { position:relative; min-width:0; height:166px; padding:15px 14px 10px; overflow:hidden; }
.metric-title { display:flex; align-items:center; gap:7px; color:#344054; font-size:12px; font-weight:600; white-space:nowrap; }
.metric-icon { display:inline-flex; align-items:center; justify-content:center; width:26px; height:26px; border-radius:8px; font-size:16px; }
.metric-value { margin:11px 0 6px; color:#101828; font-size:25px; line-height:1; font-weight:750; letter-spacing:-.6px; white-space:nowrap; }
.metric-value small { margin:0 3px; font-size:14px; font-weight:650; letter-spacing:0; }
.metric-change { position:relative; z-index:2; color:#667085; font-size:11px; }.metric-change em { margin-left:4px; font-style:normal; }.metric-change .up { color:#13a86a; }.metric-change .danger { color:#f04f53; }
.sparkline { position:absolute; right:10px; bottom:10px; width:calc(100% - 20px); height:48px; }

.workspace-grid { display:grid; grid-template-columns:1.45fr 1.24fr .92fr; gap:10px; margin-top:12px; }
.dashboard-card { min-width:0; padding:13px; }
.card-header { display:flex; align-items:center; justify-content:space-between; gap:12px; margin-bottom:11px; }
.card-header h2 { margin:0; color:#172033; font-size:16px; line-height:1.3; font-weight:700; }
.card-header > button { display:flex; align-items:center; gap:2px; padding:0; border:0; background:transparent; color:#347dec; font-size:11px; cursor:pointer; }
.team-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:8px; }
.member-card, .add-member { min-width:0; height:84px; border:1px solid #edf1f7; border-radius:8px; background:linear-gradient(120deg,#f7fbff,#f2f7ff); }
.member-card { display:flex; align-items:center; gap:10px; padding:10px; }
.member-avatar { display:flex; align-items:center; justify-content:center; flex:0 0 52px; width:52px; height:52px; border-radius:50%; font-size:29px; box-shadow:inset 0 -5px 12px rgba(31,86,181,.12); }.member-avatar.blue{background:#dceaff}.member-avatar.orange{background:#fff0de}.member-avatar.navy{background:#deebff}.member-avatar.purple{background:#eee4ff}.member-avatar.green{background:#dff6f1}
.member-info { display:flex; flex-direction:column; min-width:0; }
.member-info strong { margin-bottom:4px; font-size:13px; }.member-info span { overflow:hidden; color:#6f7d93; font-size:11px; text-overflow:ellipsis; white-space:nowrap; }.member-info small { display:flex; align-items:center; gap:5px; margin-top:5px; color:#738198; font-size:10px; }.member-info small i { width:7px; height:7px; border-radius:50%; background:#1fc47a; }.member-info small i.warning{background:#ff9b20}
.add-member { display:flex; align-items:center; justify-content:center; gap:10px; color:#357de8; cursor:pointer; }.add-member > span { font-size:30px; font-weight:200; }.add-member div { display:flex; flex-direction:column; align-items:flex-start; }.add-member strong{font-size:13px}.add-member small{margin-top:5px;color:#8b99ad;font-size:10px}
.advice-list, .risk-list { display:grid; gap:8px; }
.advice-item { display:grid; grid-template-columns:22px 1fr auto; align-items:center; min-height:84px; padding:10px; border:1px solid; border-radius:8px; box-shadow:0 3px 8px rgba(32,70,120,.045); }
.advice-item.high{border-color:#f8d7da;background:#fffafa}.advice-item.medium{border-color:#f7e2c9;background:#fffdf9}.advice-item.low{border-color:#ceeede;background:#fafffc}
.advice-badge { display:flex; align-items:center; justify-content:center; align-self:start; width:20px; height:20px; border-radius:50%; color:#fff; background:#f04d55; font-size:11px; }.advice-item.medium .advice-badge{background:#ff961e}.advice-item.low .advice-badge{background:#18b877}
.advice-body { display:flex; flex-direction:column; min-width:0; }.advice-body b{margin-bottom:4px;color:#ef4d54;font-size:11px}.advice-item.medium .advice-body b{color:#ef8b15}.advice-item.low .advice-body b{color:#13a76a}.advice-body strong{overflow:hidden;font-size:11px;text-overflow:ellipsis;white-space:nowrap}.advice-body span{margin-top:3px;color:#8592a7;font-size:10px}
.advice-item button { margin-left:7px; padding:5px 9px; border:1px solid #bad2fb; border-radius:5px; background:#f4f8ff; color:#2775ef; font-size:10px; cursor:pointer; }.advice-item.medium button{border-color:#e9dccb;background:#fffaf2;color:#6a6258}.advice-item.low button{border-color:#ccebdd;background:#edfaf4;color:#13a36a}
.risk-item { display:grid; grid-template-columns:24px 1fr auto; align-items:start; min-height:84px; padding:11px 9px; border:1px solid; border-radius:8px; }.risk-item.high{border-color:#f4d9dc;background:#fffafa}.risk-item.medium{border-color:#f3e0c8;background:#fffdfa}.risk-item.low{border-color:#d7e4fa;background:#f9fbff}
.risk-icon { display:flex; align-items:center; justify-content:center; width:20px; height:20px; border-radius:50%; background:#ffeaeb; color:#f14d54; font-size:10px; }.risk-item.medium .risk-icon{background:#fff0dc;color:#f3931b}.risk-item.low .risk-icon{background:#e5f0ff;color:#2878f1}
.risk-item div { display:flex; flex-direction:column; min-width:0; }.risk-item b{margin-bottom:5px;color:#e84c52;font-size:10px}.risk-item.medium b{color:#ed8b16}.risk-item.low b{color:#2878ef}.risk-item strong{font-size:11px}.risk-item small{margin-top:7px;color:#7f8da2;font-size:10px}.risk-item time{padding-top:23px;color:#9aa7b8;font-size:9px;white-space:nowrap}

.analysis-grid { display:grid; grid-template-columns:1.9fr 1fr; gap:10px; margin-top:12px; }
.trend-panel, .task-panel { min-height:231px; }
.trend-header { align-items:flex-start; }
.chart-tabs { display:flex; gap:8px; margin-top:10px; }.chart-tabs button{padding:5px 15px;border:0;border-radius:5px;background:#f1f4f8;color:#63718a;font-size:10px;cursor:pointer}.chart-tabs button.active{background:#2d7bf2;color:#fff;box-shadow:0 3px 7px rgba(45,123,242,.25)}
.chart-tools { display:flex; gap:7px; }.chart-tools button{display:flex;align-items:center;gap:7px;height:29px;padding:0 9px;border:1px solid #e2e8f1;border-radius:6px;background:#fff;color:#38465b;font-size:10px;cursor:pointer}.chart-tools button:last-child{padding:0 8px;font-size:15px}
.trend-chart { display:flex; height:150px; margin-top:3px; }.y-axis{display:flex;flex:0 0 42px;flex-direction:column;justify-content:space-between;padding:1px 7px 17px 0;color:#8090a7;font-size:9px;text-align:right}.chart-canvas{position:relative;flex:1;min-width:0;padding-bottom:18px}.chart-canvas svg{display:block;width:100%;height:132px;overflow:visible}.grid-lines line{stroke:#edf1f6;stroke-width:1;vector-effect:non-scaling-stroke}.chart-dots circle{fill:#2878f1;stroke:white;stroke-width:1.4;vector-effect:non-scaling-stroke}.x-axis{position:absolute;right:-3px;bottom:0;left:-3px;display:flex;justify-content:space-between;color:#7f8da3;font-size:8px}.chart-tooltip{position:absolute;left:60%;top:18px;display:flex;flex-direction:column;gap:5px;padding:9px 12px;border:1px solid #e5ebf4;border-radius:7px;background:#fff;box-shadow:0 7px 17px rgba(35,68,115,.14);font-size:9px}.chart-tooltip b{font-size:10px}.chart-tooltip span{white-space:nowrap}.chart-tooltip i{display:inline-block;width:7px;height:7px;margin-right:6px;border-radius:50%;background:#2475f3}
.task-list { display:grid; gap:7px; padding-top:2px; }.task-item{display:grid;grid-template-columns:15px minmax(0,1fr) auto auto;align-items:center;gap:7px;min-height:27px;font-size:10px}.task-check{width:13px;height:13px;border:1px solid #6ca3f8;border-radius:3px}.task-item span{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.task-item time{color:#8795aa;white-space:nowrap}.task-item time.urgent{color:#f0444b}.task-item b{min-width:34px;padding:4px 6px;border-radius:11px;text-align:center;font-size:9px;font-weight:500}.task-item b.red{background:#ffe8e9;color:#ef474e}.task-item b.orange{background:#fff0dd;color:#ec8d1c}

.quick-panel { margin-top:12px; padding-bottom:11px; }.quick-panel .card-header{margin-bottom:9px}.quick-grid{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));gap:9px}.quick-grid button{display:flex;align-items:center;justify-content:center;gap:8px;min-width:0;height:46px;padding:0 8px;border:1px solid #edf1f6;border-radius:7px;background:#fff;color:#273246;font-size:11px;white-space:nowrap;cursor:pointer;transition:.2s}.quick-grid button:hover{transform:translateY(-2px);border-color:#cfe0fb;box-shadow:0 6px 14px rgba(38,91,166,.1)}.quick-grid button span{display:flex;align-items:center;justify-content:center;flex:0 0 27px;width:27px;height:27px;border-radius:8px;font-size:16px}

@media (max-width: 1350px) {
  .hero-panels { grid-template-columns:240px minmax(315px,365px); }
  .hero-visual { width:270px; flex-basis:270px; }.robot{left:44px}
  .workspace-grid { grid-template-columns:1.35fr 1.18fr .9fr; }
  .metric-card { padding-right:10px; padding-left:10px; }.metric-value{font-size:22px}
}

@media (max-width: 1180px) {
  .hero-visual { display:none; }
  .hero-panels { grid-template-columns:260px minmax(340px,1fr); }
  .metrics-grid { grid-template-columns:repeat(3,minmax(0,1fr)); }
  .workspace-grid { grid-template-columns:1fr 1fr; }.risk-panel{grid-column:1/-1}.risk-list{grid-template-columns:repeat(3,1fr)}
  .quick-grid { grid-template-columns:repeat(4,minmax(0,1fr)); }
}

@media (max-width: 900px) {
  .opc-dashboard { padding:10px; }
  .hero-panels,.workspace-grid,.analysis-grid { grid-template-columns:1fr; }
  .health-panel,.brief-panel { min-height:auto; }
  .risk-list { grid-template-columns:1fr; }
  .hero-heading { flex-direction:column; }.date-chip{align-self:flex-start}
}

@media (max-width: 620px) {
  .hero-card { padding:18px 15px; }.hero-heading h1{font-size:22px}
  .metrics-grid,.team-grid { grid-template-columns:repeat(2,minmax(0,1fr)); }
  .quick-grid { grid-template-columns:repeat(2,minmax(0,1fr)); }
  .member-card,.add-member{height:78px}.member-avatar{flex-basis:43px;width:43px;height:43px;font-size:23px}
  .chart-tabs{flex-wrap:wrap}.x-axis span:nth-child(even){display:none}
}
</style>
