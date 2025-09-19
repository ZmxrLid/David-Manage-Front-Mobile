<template>
  <div class="salary-container">
    <!-- 面包屑导航 -->
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>薪资管理</el-breadcrumb-item>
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
        <el-button type="primary" @click="get" icon="el-icon-search">查询</el-button>
      </div>
    </div>

    <!-- 薪资卡片展示 -->
    <div class="card-container">
      <el-card class="salary-card" v-if="salary.salaryId">
        <div slot="header" class="card-header">
          <span class="header-text">{{ salary.salaryTeachername || '教师' }} {{ month }} 薪资明细</span>
        </div>

        <div class="card-content">
          <div class="content-grid">
            <!-- 左侧：基本薪资信息和备注 -->
            <div class="left-section">
              <div class="section-title">基本薪资</div>
              <div class="data-row">
                <span class="label">教师底薪:</span>
                <span class="value">{{ formatMoney(salary.salaryDixin) }}</span>
              </div>
              <div class="data-row">
                <span class="label">考勤薪资:</span>
                <span class="value">{{ formatMoney(salary.salaryKaoqin) }}</span>
              </div>
              <div class="data-row">
                <span class="label">绩效奖金:</span>
                <span class="value">{{ formatMoney(salary.salaryJixiaonum) }}</span>
              </div>
              <div class="data-row">
                <span class="label">邀约提成:</span>
                <span class="value">{{ formatMoney(salary.salaryTicheng) }}</span>
              </div>

              <div class="section-title divider">工龄信息</div>
              <div class="data-row">
                <span class="label">工龄:</span>
                <span class="value">{{ salary.salaryGongling || 0 }} 年</span>
              </div>
              <div class="data-row">
                <span class="label">工龄奖金:</span>
                <span class="value">{{ formatMoney(salary.salaryGongsalary) }}</span>
              </div>

              <div class="section-title divider">备注信息</div>
              <div class="remarks">
                {{ salary.salaryRemark || '无备注信息' }}
              </div>
            </div>

            <!-- 右侧：其他薪资信息和汇总 -->
            <div class="right-section">
              <div class="section-title">其他项目</div>
              <div class="data-row">
                <span class="label">股份分红:</span>
                <span class="value">{{ formatMoney(salary.salaryGufen) }}</span>
              </div>
              <div class="data-row">
                <span class="label">保险扣除:</span>
                <span class="value">{{ formatMoney(salary.salaryBaoxian) }}</span>
              </div>
              <div class="data-row">
                <span class="label">其他奖罚:</span>
                <span class="value">{{ formatMoney(salary.salaryExtra) }}</span>
              </div>

              <div class="section-title divider">薪资汇总</div>
              <div class="data-row highlight total-row">
                <span class="label">应发工资:</span>
                <span class="value">{{ formatMoney(salary.salaryNum) }}</span>
              </div>
              <div class="data-row highlight final-row">
                <span class="label">实发工资:</span>
                <span class="value salary-value">
                  {{ formatMoney(salary.salaryEndnum) }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </el-card>

      <div class="empty-card" v-else>
        <el-empty description="暂无薪资数据"></el-empty>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "SalaryView",
  data() {
    return {
      salary: {},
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

    getCurrentMonth() {
      const now = new Date();
      const year = now.getFullYear();
      const month = String(now.getMonth() + 1).padStart(2, "0");
      return `${year}-${month}`;
    },

    get() {
      this.request.get("/salary/getteacher", {
        params: {
          teacherId: this.teacherId,
          date: this.month,
        },
      })
        .then((res) => {
          this.salary = res.data || {};
        })
        .catch(error => {
          console.error('获取薪资数据失败:', error);
          this.$message.error("获取薪资数据失败");
        });
    },

    formatMoney(value) {
      if (value === null || value === undefined) return "0.00";
      return parseFloat(value).toFixed(2);
    },
  },
};
</script>

<style scoped>
.salary-container {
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

.card-container {
  display: flex;
  justify-content: center;
}

.salary-card {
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

.data-row.total-row {
  background-color: #fff7e6;
  border: 1px solid #ffd580;
}

.data-row.final-row {
  background-color: #f6ffed;
  border: 1px solid #b7eb8f;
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
  font-size: 18px;
}

.remarks {
  padding: 15px;
  background-color: #f8f8f8;
  border-radius: 6px;
  margin-top: 10px;
  color: #666;
  min-height: 60px;
  font-size: 14px;
}

/* 平板样式 */
@media (max-width: 1024px) {
  .salary-container {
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

  .salary-card {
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
    font-size: 16px;
  }

  .remarks {
    padding: 12px;
    font-size: 13px;
  }
}

/* 手机样式 */
@media (max-width: 768px) {
  .salary-container {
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

  .salary-card {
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
    font-size: 16px;
    text-align: center;
    margin-top: 5px;
  }

  .remarks {
    padding: 12px;
    font-size: 13px;
  }
}

/* 小屏手机样式 */
@media (max-width: 480px) {
  .salary-container {
    padding: 10px;
  }

  .query-section {
    padding: 8px;
    margin-bottom: 15px;
  }

  .salary-card {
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
    font-size: 15px;
  }

  .remarks {
    padding: 10px;
    font-size: 12px;
  }
}

/* 超小屏手机样式 */
@media (max-width: 360px) {
  .salary-container {
    padding: 8px;
  }

  .section-title {
    font-size: 13px;
  }

  .label, .value {
    font-size: 11px;
  }

  .salary-value {
    font-size: 14px;
  }

  .remarks {
    font-size: 11px;
  }
}
</style>
