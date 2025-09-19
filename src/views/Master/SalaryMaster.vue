<template>
  <div class="salary-container">
    <!-- 面包屑导航 -->
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>工资管理</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 查询区域 -->
    <div class="query-section">
      <el-date-picker
        value-format="yyyy-MM"
        v-model="month"
        type="month"
        placeholder="选择月份"
        class="month-picker"
      ></el-date-picker>
      <div class="button-group">
        <el-button type="primary" @click="get" icon="el-icon-search">查询</el-button>
        <el-button @click="flushed" icon="el-icon-refresh">刷新</el-button>
        <el-button @click="add" icon="el-icon-refresh">保存</el-button>
      </div>
    </div>

    <!-- 桌面端表格视图 -->
    <div class="table-container" v-if="!isMobile">
      <el-table :data="SalaryData" border stripe :header-cell-class-name="'headerBG'">
        <el-table-column prop="salaryTeachername" label="老师姓名"></el-table-column>
        <el-table-column prop="salaryDixin" label="底薪"></el-table-column>
        <el-table-column prop="salaryKaoqin" label="考勤"></el-table-column>
        <el-table-column prop="salaryJixiao" label="绩效"></el-table-column>
        <el-table-column prop="salaryJixiaonum" label="绩效奖金"></el-table-column>
        <el-table-column prop="salaryTicheng" label="邀约提成"></el-table-column>
        <el-table-column prop="salaryBaoxian" label="保险扣除"></el-table-column>
        <el-table-column prop="salaryGongling" label="工龄"></el-table-column>
        <el-table-column prop="salaryGongsalary" label="工龄奖金"></el-table-column>
        <el-table-column prop="salaryGufen" label="股份分红"></el-table-column>
        <el-table-column prop="salaryExtra" label="其他奖罚"></el-table-column>
        <el-table-column prop="salaryNum" label="薪资"></el-table-column>
        <el-table-column prop="salaryEndnum" label="实发薪资"></el-table-column>
        <el-table-column prop="salaryRemake" label="备注"></el-table-column>
        <el-table-column label="操作" width="90">
          <template slot-scope="scope">
            <el-button type="warning" @click="upload(scope.row)">编辑<i class="el-icon-edit"></i></el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- 移动端卡片视图 -->
    <div class="cards-container" v-else>
      <div class="salary-card" v-for="item in SalaryData" :key="item.salaryId">
        <div class="card-header">
          <h3>{{ item.salaryTeachername }}</h3>
        </div>

        <div class="card-content">
          <div class="salary-summary">
            <div class="summary-item">
              <span class="label">薪资:</span>
              <span class="value salary-amount">{{ item.salaryNum }}</span>
            </div>
            <div class="summary-item">
              <span class="label">实发:</span>
              <span class="value final-amount">{{ item.salaryEndnum }}</span>
            </div>
          </div>

          <div class="salary-details">
            <div class="detail-row">
              <span class="label">底薪:</span>
              <span class="value">{{ item.salaryDixin }}</span>
            </div>
            <div class="detail-row">
              <span class="label">考勤:</span>
              <span class="value">{{ item.salaryKaoqin }}</span>
            </div>
            <div class="detail-row">
              <span class="label">绩效:</span>
              <span class="value">{{ item.salaryJixiao }}</span>
            </div>
            <div class="detail-row">
              <span class="label">绩效奖金:</span>
              <span class="value">{{ item.salaryJixiaonum }}</span>
            </div>
            <div class="detail-row">
              <span class="label">邀约提成:</span>
              <span class="value">{{ item.salaryTicheng }}</span>
            </div>
            <div class="detail-row">
              <span class="label">保险扣除:</span>
              <span class="value">{{ item.salaryBaoxian }}</span>
            </div>
            <div class="detail-row">
              <span class="label">工龄:</span>
              <span class="value">{{ item.salaryGongling }}</span>
            </div>
            <div class="detail-row">
              <span class="label">工龄奖金:</span>
              <span class="value">{{ item.salaryGongsalary }}</span>
            </div>
            <div class="detail-row">
              <span class="label">股份分红:</span>
              <span class="value">{{ item.salaryGufen }}</span>
            </div>
            <div class="detail-row">
              <span class="label">其他奖罚:</span>
              <span class="value">{{ item.salaryExtra }}</span>
            </div>
            <div class="detail-row" v-if="item.salaryRemake">
              <span class="label">备注:</span>
              <span class="value remark">{{ item.salaryRemake }}</span>
            </div>
          </div>
        </div>

        <div class="card-actions">
          <el-button type="warning" @click="upload(item)" icon="el-icon-edit" size="mini">编辑</el-button>
        </div>
      </div>
    </div>

    <!-- 分页栏 -->
    <div class="pagination-container">
      <el-pagination
        @size-change="handleSizeChange"
        @current-change="handleCurrentChange"
        :current-page="pageNum"
        :page-sizes="[6, 10, 15, 20]"
        :page-size="pageSize"
        layout="total, sizes, prev, pager, next, jumper"
        :total="total">
      </el-pagination>
    </div>

    <!-- 修改弹窗 -->
    <el-dialog
      title="工资信息编辑"
      :visible.sync="xiuwindows"
      width="90%"
      :fullscreen="isMobile"
    >
      <el-form label-width="80px" size="small">
        <el-form-item label="ID" style="display: none">
          <el-input v-model="form.salaryId" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="其他奖罚">
          <el-input v-model="form.salaryExtra" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="备注">
          <el-input
            v-model="form.salaryRemake"
            autocomplete="off"
            type="textarea"
            :rows="3"
          ></el-input>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="xiuwindows = false">取 消</el-button>
        <el-button type="primary" @click="savexiugai">确 定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: "SalaryMaster",
  data () {
    return {
      pageNum: 1,
      pageSize: 6,
      total: 0,
      masterId: localStorage.getItem("masterId"),
      month: this.getCurrentMonth(),
      SalaryData: [],
      form: {},
      xiuwindows: false,
      isMobile: false
    }
  },
  created () {
    this.checkDevice();
    this.flushed()
    this.get()
  },
  methods: {
    checkDevice() {
      this.isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) ||
        window.innerWidth <= 768;
    },
    getCurrentMonth () {
      const now = new Date();
      const year = now.getFullYear();
      const month = String(now.getMonth() + 1).padStart(2, '0');
      return `${year}-${month}`;
    },
    handleSizeChange(pageSize){
      this.pageSize = pageSize
      this.get()
    },
    handleCurrentChange(pageNum){
      this.pageNum = pageNum
      this.get()
    },
    get(){
      this.request.get("salary/pagemaster", {
        params: {
          pageNum: this.pageNum,
          pageSize: this.pageSize,
          masterId: this.masterId,
          date: this.month,
        }
      }).then(res => {
        this.SalaryData = res.records
        this.total = res.total
      })
    },
    upload(row){
      this.form = row
      this.xiuwindows = true
    },
    savexiugai(){
      this.request.post("salary/updata", this.form).then(res => {
        this.xiuwindows = false
        if (res.really){
          this.$message.success(res.data);
        } else {
          this.$message.error(res.data);
        }
        this.flushed()
      })
    },
    flushed(){
      this.request.get("salary/flushedmaster", {
        params:{
          masterId: this.masterId,
          date: this.month
        }
      }).then(res => {
        if (res.really){
          this.$message.success(res.data);
          this.get()
        }else {
          this.$message.success(res.data);
        }
      })
    },
    add(){
      this.request.get("salary/ctrls", {
        params:{
          masterId: this.masterId,
          date: this.month
        }
      }).then(res => {
        if (res.really){
          this.$message.success('数据已保存');
          this.get()
        }else {
          this.$message.error(res.data);
        }
      })
    }
  },
  components: {
  }
}
</script>

<style scoped>
.salary-container {
  padding: 16px;
  max-width: 1200px;
  margin: 0 auto;
}

.breadcrumb {
  margin-bottom: 20px;
}

.query-section {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-items: center;
  margin-bottom: 20px;
  padding: 12px;
  background-color: #f5f7fa;
  border-radius: 4px;
}

.month-picker {
  flex: 1;
  min-width: 200px;
}

.button-group {
  display: flex;
  gap: 10px;
  flex-shrink: 0;
}

.table-container {
  overflow-x: auto;
  margin-bottom: 20px;
}

.pagination-container {
  display: flex;
  justify-content: center;
  padding: 0 8px;
}

/* 移动端卡片样式 */
.cards-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 20px;
}

.salary-card {
  border: 1px solid #ebeef5;
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  background-color: #fff;
  overflow: hidden;
}

.card-header {
  padding: 15px;
  background-color: #f5f7fa;
  border-bottom: 1px solid #ebeef5;
}

.card-header h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}

.card-content {
  padding: 15px;
}

.salary-summary {
  display: flex;
  justify-content: space-between;
  margin-bottom: 15px;
  padding-bottom: 15px;
  border-bottom: 1px solid #eee;
}

.summary-item {
  text-align: center;
}

.summary-item .label {
  display: block;
  font-size: 14px;
  color: #909399;
  margin-bottom: 5px;
}

.summary-item .value {
  display: block;
  font-size: 18px;
  font-weight: bold;
}

.salary-amount {
  color: #409eff;
}

.final-amount {
  color: #67c23a;
}

.salary-details {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.detail-row {
  display: flex;
  font-size: 14px;
}

.label {
  width: 80px;
  color: #909399;
  flex-shrink: 0;
}

.value {
  flex: 1;
  color: #606266;
}

.value.remark {
  word-break: break-word;
}

.card-actions {
  padding: 15px;
  border-top: 1px solid #ebeef5;
  text-align: right;
}

/* 平板设备适配 */
@media (max-width: 1024px) {
  .salary-container {
    padding: 12px;
  }

  .query-section {
    flex-direction: column;
    align-items: stretch;
  }

  .month-picker {
    min-width: 100%;
    margin-right: 0;
  }

  .button-group {
    width: 100%;
  }

  .button-group .el-button {
    flex: 1;
  }
}

/* 手机设备适配 */
@media (max-width: 768px) {
  .salary-container {
    padding: 8px;
  }

  .breadcrumb {
    font-size: 0.9rem;
  }

  .salary-details {
    grid-template-columns: 1fr;
  }

  .detail-row {
    flex-direction: column;
    gap: 3px;
  }

  .label {
    width: auto;
    font-weight: 500;
  }

  .button-group {
    flex-direction: column;
  }

  .button-group .el-button {
    width: 100%;
    margin: 2px 0;
  }

  .salary-summary {
    flex-direction: column;
    gap: 10px;
  }

  .summary-item .value {
    font-size: 16px;
  }
}

/* 小屏手机适配 */
@media (max-width: 480px) {
  .salary-container {
    padding: 6px;
  }

  .breadcrumb {
    font-size: 0.8rem;
    padding: 0 4px;
  }

  .card-content {
    padding: 12px;
  }

  .detail-row {
    font-size: 13px;
  }

  .el-pagination {
    padding: 4px 0;
  }

  .el-pagination__jump {
    margin-left: 8px;
  }

  .el-pagination__editor {
    width: 40px;
  }
}

/* 表格响应式样式 */
@media (max-width: 1024px) {
  .el-table {
    min-width: 800px;
  }

  .table-container {
    overflow-x: auto;
  }
}

/* 弹窗响应式样式 */
@media (max-width: 768px) {
  .el-dialog {
    width: 90% !important;
    max-width: 400px;
  }

  .el-form-item__label {
    width: 70px !important;
  }

  .el-form-item__content {
    margin-left: 70px !important;
  }
}
</style>
