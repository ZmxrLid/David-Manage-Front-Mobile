<template>
  <div class="kaoqin-container">
    <!-- 面包屑导航 -->
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>考勤管理</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 查询区域 -->
    <div class="query-section">
      <div class="query-controls">
        <el-date-picker
          value-format="yyyy-MM"
          v-model="month"
          type="month"
          placeholder="选择月份"
          class="month-picker"
          :clearable="false"
        ></el-date-picker>
        <div class="button-group">
          <el-button type="primary" @click="get" icon="el-icon-search">查询</el-button>
          <el-button @click="flushed" icon="el-icon-refresh">刷新</el-button>
        </div>
      </div>
    </div>

    <!-- 考勤卡片展示 -->
    <div class="card-container">
      <el-card class="kaoqin-card" v-if="kaoqin.kaoqinId">
        <div slot="header" class="card-header">
          <span class="header-text">{{ kaoqin.kaoqinTeachername || '教师' }} {{ month }} 考勤记录</span>
        </div>

        <div class="card-content">
          <div class="content-grid">
            <!-- 左侧：考勤信息 -->
            <div class="left-section">
              <div class="section-title">考勤天数</div>
              <div class="data-row">
                <span class="label">应上班天数:</span>
                <span class="value">{{ kaoqin.kaoqinYing || 0 }} 天</span>
              </div>
              <div class="data-row">
                <span class="label">实际上班天数:</span>
                <span class="value">{{ kaoqin.kaoqinDays || 0 }} 天</span>
              </div>

              <div class="section-title divider">考勤明细</div>
              <div class="data-row">
                <span class="label">迟到早退10分钟内:</span>
                <span class="value">{{ kaoqin.kaoqinTentime || 0 }} 次</span>
              </div>
              <div class="data-row">
                <span class="label">迟到早退1小时内:</span>
                <span class="value">{{ kaoqin.kaoqinOnehours || 0 }} 次</span>
              </div>
              <div class="data-row">
                <span class="label">迟到早退2小时内:</span>
                <span class="value">{{ kaoqin.kaoqinTwohours || 0 }} 次</span>
              </div>
              <div class="data-row">
                <span class="label">迟到早退3小时内:</span>
                <span class="value">{{ kaoqin.kaoqinThreehours || 0 }} 次</span>
              </div>
              <div class="data-row">
                <span class="label">请假半天:</span>
                <span class="value">{{ kaoqin.kaoqinBantian || 0 }} 次</span>
              </div>
              <div class="data-row">
                <span class="label">请假一天:</span>
                <span class="value">{{ kaoqin.kaoqinQingjia || 0 }} 天</span>
              </div>
            </div>

            <!-- 右侧：薪资信息 -->
            <div class="right-section">
              <div class="section-title">薪资信息</div>
              <div class="data-row">
                <span class="label">教师底薪:</span>
                <span class="value">{{ formatMoney(kaoqin.kaoqinTeachernum) }}</span>
              </div>
              <div class="data-row">
                <span class="label">全勤奖:</span>
                <span class="value">{{ formatMoney(kaoqin.kaoqinKaoqinnum) }}</span>
              </div>
              <div class="data-row highlight">
                <span class="label">考勤应发金额:</span>
                <span class="value salary-value">
                  {{ formatMoney(kaoqin.kaoqinNum) }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </el-card>

      <div class="empty-card" v-else>
        <el-empty description="暂无考勤数据"></el-empty>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "KaoqinTeacher",
  data() {
    return {
      kaoqin: {},
      teacherId: localStorage.getItem("teacherId"),
      month: this.getCurrentMonth(),
      isMobile: false
    };
  },
  created() {
    this.checkDevice();
    this.get();
  },
  mounted() {
    window.addEventListener('resize', this.checkDevice);
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.checkDevice);
  },
  methods: {
    checkDevice() {
      this.isMobile = window.innerWidth < 768;
    },

    getCurrentMonth () {
      const now = new Date();
      const year = now.getFullYear();
      const month = String(now.getMonth() + 1).padStart(2, "0");
      return `${year}-${month}`;
    },

    get () {
      this.request.get("/kaoqin/getteacher", {
        params: {
          teacherId: this.teacherId,
          date: this.month,
        }
      })
        .then((res) => {
          this.kaoqin = res.data || {};
        })
        .catch(error => {
          console.error('获取考勤数据失败:', error);
          this.$message.error("获取考勤数据失败");
        });
    },

    flushed () {
      this.get();
      this.$message.success("数据已刷新");
    },

    formatMoney (value) {
      if (value === null || value === undefined) return "0.00";
      return parseFloat(value).toFixed(2);
    }
  }
};
</script>

<style scoped>
.kaoqin-container {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.breadcrumb {
  margin-bottom: 20px;
}

.query-section {
  margin-bottom: 30px;
  padding: 15px;
  background-color: #f5f7fa;
  border-radius: 8px;
}

.query-controls {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  align-items: center;
}

.month-picker {
  width: 200px;
}

.button-group {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.card-container {
  display: flex;
  justify-content: center;
}

.kaoqin-card {
  width: 100%;
  max-width: 1000px;
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

.card-header {
  display: flex;
  justify-content: center;
}

.header-text {
  font-size: 16px;
  font-weight: bold;
  color: #303133;
}

.empty-card {
  width: 100%;
  padding: 40px 0;
  display: flex;
  justify-content: center;
}

.card-content {
  padding: 20px;
}

.content-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

.left-section,
.right-section {
  display: flex;
  flex-direction: column;
}

.section-title {
  font-weight: bold;
  color: #409EFF;
  margin: 15px 0 15px 0;
  font-size: 16px;
  padding-bottom: 5px;
  border-bottom: 2px solid #409EFF;
}

.section-title.divider {
  border-top: 1px dashed #e0e0e0;
  padding-top: 20px;
  margin-top: 20px;
  border-bottom: 2px solid #409EFF;
}

.data-row {
  display: flex;
  justify-content: space-between;
  padding: 12px 0;
  border-bottom: 1px solid #f0f0f0;
  align-items: center;
}

.data-row:last-child {
  border-bottom: none;
}

.data-row.highlight {
  background-color: #f0f9ff;
  padding: 15px;
  margin: 10px -15px;
  border-radius: 6px;
  border-bottom: none;
  border: 1px solid #b3d9ff;
}

.label {
  color: #606266;
  min-width: 140px;
  text-align: left;
  font-size: 14px;
}

.value {
  color: #303133;
  text-align: right;
  flex: 1;
  padding-left: 15px;
  font-size: 14px;
  font-weight: 500;
}

.salary-value {
  color: #67C23A;
  font-weight: bold;
  font-size: 16px;
}

/* 平板样式 */
@media (max-width: 1024px) {
  .kaoqin-container {
    padding: 15px;
  }

  .query-section {
    padding: 12px;
  }

  .query-controls {
    gap: 10px;
  }

  .month-picker {
    width: 180px;
  }

  .kaoqin-card {
    max-width: 90%;
  }

  .card-content {
    padding: 15px;
  }

  .content-grid {
    gap: 20px;
  }

  .section-title {
    font-size: 15px;
    margin: 12px 0;
  }

  .data-row {
    padding: 10px 0;
  }

  .label {
    min-width: 120px;
    font-size: 13px;
  }

  .value {
    font-size: 13px;
  }

  .salary-value {
    font-size: 15px;
  }
}

/* 手机样式 */
@media (max-width: 768px) {
  .kaoqin-container {
    padding: 12px;
  }

  .query-section {
    padding: 10px;
    margin-bottom: 20px;
  }

  .query-controls {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
  }

  .month-picker {
    width: 100%;
  }

  .button-group {
    width: 100%;
    justify-content: center;
  }

  .kaoqin-card {
    max-width: 100%;
  }

  .card-header {
    text-align: center;
  }

  .header-text {
    font-size: 15px;
  }

  .card-content {
    padding: 12px;
  }

  .content-grid {
    grid-template-columns: 1fr;
    gap: 15px;
  }

  .section-title {
    font-size: 15px;
    margin: 15px 0 10px 0;
  }

  .data-row {
    padding: 10px 0;
    flex-direction: column;
    align-items: flex-start;
  }

  .data-row.highlight {
    padding: 12px;
    margin: 8px -12px;
  }

  .label {
    min-width: auto;
    margin-bottom: 3px;
    font-size: 13px;
  }

  .value {
    padding-left: 0;
    text-align: left;
    font-size: 13px;
    width: 100%;
  }

  .salary-value {
    font-size: 14px;
    text-align: center;
  }
}

/* 小屏手机样式 */
@media (max-width: 480px) {
  .kaoqin-container {
    padding: 10px;
  }

  .query-section {
    padding: 8px;
    margin-bottom: 15px;
  }

  .kaoqin-card {
    border-radius: 6px;
  }

  .card-header {
    padding: 10px;
  }

  .header-text {
    font-size: 14px;
  }

  .card-content {
    padding: 10px;
  }

  .section-title {
    font-size: 14px;
    margin: 12px 0 8px 0;
  }

  .data-row {
    padding: 8px 0;
  }

  .data-row.highlight {
    padding: 10px;
    margin: 6px -10px;
  }

  .label {
    font-size: 12px;
  }

  .value {
    font-size: 12px;
  }

  .salary-value {
    font-size: 13px;
  }
}

/* 超小屏手机样式 */
@media (max-width: 360px) {
  .kaoqin-container {
    padding: 8px;
  }

  .section-title {
    font-size: 13px;
  }

  .label, .value {
    font-size: 11px;
  }

  .salary-value {
    font-size: 12px;
  }
}
</style>
