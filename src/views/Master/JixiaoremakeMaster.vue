<template>
  <div class="performance-container">
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>绩效管理</el-breadcrumb-item>
    </el-breadcrumb>

    <div class="filter-container">
      <div class="date-filter">
        <el-date-picker
          value-format="yyyy-MM"
          v-model="month"
          type="month"
          placeholder="选择月"
          class="month-picker"
          :clearable="false"
        ></el-date-picker>
        <div class="button-group">
          <el-button type="primary" @click="begin" class="query-btn">查询</el-button>
          <el-button @click="flushed" icon="el-icon-refresh" class="refresh-btn">刷新</el-button>
        </div>
      </div>
    </div>

    <!-- 桌面端表格视图 -->
    <div class="table-container" v-if="!isMobile">
      <el-table
        :data="tableData"
        border
        stripe
        style="width: 100%"
        :header-cell-class-name="'headerBG'"
      >
        <el-table-column prop="jixiaoremakeTeachername" label="老师姓名" min-width="120"></el-table-column>
        <el-table-column prop="jixiaoremakeClassnum" label="本月上课数" min-width="120"></el-table-column>
        <el-table-column prop="jixiaoremakeStudentnum" label="本月所教学生数" min-width="140"></el-table-column>
        <el-table-column prop="jixiaoremakeKouchu" label="扣除绩效" min-width="100"></el-table-column>
        <el-table-column prop="jixiaoremakeJixiao" label="产生绩效" min-width="100"></el-table-column>
        <el-table-column prop="jixiaoremakeRemake" label="备注" min-width="150" show-overflow-tooltip></el-table-column>
        <el-table-column label="操作" min-width="180" fixed="right">
          <template slot-scope="scope">
            <div class="action-buttons">
              <el-button
                size="mini"
                type="warning"
                @click="userhandleEdit(scope.row)"
                :disabled="scope.row.jixiaoremakeState === 1"
                icon="el-icon-edit"
                class="edit-btn"
              >编辑</el-button>
              <el-button
                size="mini"
                type="danger"
                @click="userdelzq(scope.row)"
                :disabled="scope.row.jixiaoremakeState === 1"
                class="save-btn"
              >保存</el-button>
            </div>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- 移动端卡片视图 -->
    <div class="cards-container" v-else>
      <div class="performance-card" v-for="item in tableData" :key="item.jixiaoremakeId">
        <div class="card-header">
          <div class="teacher-info">
            <h3>{{ item.jixiaoremakeTeachername }}</h3>
            <span :class="['status-badge', { 'saved': item.jixiaoremakeState === 1 }]">
              {{ item.jixiaoremakeState === 1 ? '已保存' : '未保存' }}
            </span>
          </div>
        </div>

        <div class="card-content">
          <div class="info-row">
            <span class="label">本月上课数:</span>
            <span class="value">{{ item.jixiaoremakeClassnum }}</span>
          </div>
          <div class="info-row">
            <span class="label">所教学生数:</span>
            <span class="value">{{ item.jixiaoremakeStudentnum }}</span>
          </div>
          <div class="info-row">
            <span class="label">扣除绩效:</span>
            <span class="value">{{ item.jixiaoremakeKouchu }}</span>
          </div>
          <div class="info-row">
            <span class="label">产生绩效:</span>
            <span class="value">{{ item.jixiaoremakeJixiao }}</span>
          </div>
          <div class="info-row">
            <span class="label">备注:</span>
            <span class="value remark">{{ item.jixiaoremakeRemake || '无' }}</span>
          </div>
        </div>

        <div class="card-actions">
          <el-button
            size="mini"
            type="warning"
            @click="userhandleEdit(item)"
            :disabled="item.jixiaoremakeState === 1"
            icon="el-icon-edit"
            style="flex: 1"
          >编辑</el-button>
          <el-button
            size="mini"
            type="danger"
            @click="userdelzq(item)"
            :disabled="item.jixiaoremakeState === 1"
            style="flex: 1"
          >保存</el-button>
        </div>
      </div>
    </div>

    <div class="pagination-container">
      <el-pagination
        @size-change="handleSizeChange"
        @current-change="handleCurrentChange"
        :current-page="pageNum"
        :page-sizes="[6, 10, 15, 20]"
        :page-size="pageSize"
        layout="total, sizes, prev, pager, next, jumper"
        :total="total"
      ></el-pagination>
    </div>

    <!-- 修改弹窗 -->
    <el-dialog
      :title="`${this.form.jixiaoremakeTeachername} - 绩效编辑`"
      :visible.sync="dialogFormVisiblexiugai"
      width="90%"
      :fullscreen="isMobile"
      :lock-scroll="false"
    >
      <el-form label-width="80px" size="medium">
        <el-form-item label="ID" style="display: none">
          <el-input v-model="form.jixiaoremakeId" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="扣除绩效">
          <el-input
            v-model="form.jixiaoremakeKouchu"
            autocomplete="off"
            type="number"
            min="0"
          ></el-input>
        </el-form-item>
        <el-form-item label="备注">
          <el-input
            v-model="form.jixiaoremakeRemake"
            autocomplete="off"
            type="textarea"
            :rows="3"
          ></el-input>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogFormVisiblexiugai = false">取 消</el-button>
        <el-button type="primary" @click="savexiugai">确 定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: "JixiaoremakeMaster",
  data(){
    return{
      tableData: [],
      total: 0,
      pageNum:1,
      pageSize:6,
      month:this.getCurrentMonth(),
      dialogFormVisiblexiugai: false,
      form:{},
      isMobile: false
    }
  },
  created() {
    this.checkDevice();
    //请求分页查询数据
    this.begin()
  },
  methods:{
    checkDevice() {
      this.isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) ||
        window.innerWidth <= 768;
    },
    getCurrentMonth() {
      const now = new Date();
      const year = now.getFullYear();
      const month = String(now.getMonth() + 1).padStart(2, '0');
      return `${year}-${month}`;
    },
    begin(){
      this.request.get('/jixiaoremake/begin',{
        params:{
          masterId:localStorage.getItem("masterId"),
          date:this.month
        }
      }).then(res =>{
        if (res.really){
          this.load()
        }else {
          this.$message.error(res.data)
        }
      })
    },
    load(){
      this.request.get('/jixiaoremake/pagemaster',{
        params:{
          pageNum:this.pageNum,
          pageSize:this.pageSize,
          masterId:localStorage.getItem("masterId"),
          date:this.month
        }
      }).then(res =>{
        console.log(res)
        this.tableData = res.records
        this.total = res.total
      })
    },
    //修改

    savexiugai(){
      this.request.post('/jixiaoremake/uploadmaster',this.form).then(res => {
        if(res.really){
          this.$message.success("保存成功")
          this.dialogFormVisiblexiugai = false
          this.load()
        }else{
          this.$message.error(res.data)
        }
      })
    },

    //编辑，传参
    userhandleEdit(row){
      this.form = JSON.parse(JSON.stringify(row))
      console.log(this.form)
      this.dialogFormVisiblexiugai = true
    },
    handleSizeChange(pageSize){//点击下方分页，请求查询
      this.pageSize = pageSize
      this.load()
    },
    handleCurrentChange(pageNum){//点击下方分页，请求查询
      this.pageNum = pageNum
      this.load()
    },
    userdelzq(row){
      this.request.post('/jixiaoremake/ctrls',row).then(res => {
        if(res.really){
          this.$message.success("保存成功")
          this.load()
        }else{
          this.$message.error(res.data)
        }
      })
    },
    flushed(){
      this.request.get('/jixiaoremake/flushedmaster',{
        params:{
          masterId:localStorage.getItem("masterId"),
          date:this.month
        }
      }).then(res =>{
        this.load()
      })
    }
  }
}
</script>

<style scoped>
.performance-container {
  padding: 16px;
  max-width: 1200px;
  margin: 0 auto;
}

.breadcrumb {
  padding: 0 8px;
  margin-bottom: 20px;
}

.filter-container {
  margin-bottom: 20px;
  padding: 0 8px;
}

.date-filter {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-items: center;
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

.query-btn, .refresh-btn {
  white-space: nowrap;
}

.table-container {
  overflow-x: auto;
  margin-bottom: 20px;
}

.action-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.edit-btn, .save-btn {
  flex: 1;
  min-width: 70px;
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

.performance-card {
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

.teacher-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.teacher-info h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}

.status-badge {
  padding: 3px 8px;
  border-radius: 10px;
  font-size: 12px;
  font-weight: bold;
  background-color: #fdf6ec;
  color: #e6a23c;
}

.status-badge.saved {
  background-color: #f0f9eb;
  color: #67c23a;
}

.card-content {
  padding: 15px;
}

.info-row {
  display: flex;
  margin-bottom: 10px;
  font-size: 14px;
}

.info-row:last-child {
  margin-bottom: 0;
}

.label {
  width: 100px;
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
  display: flex;
  gap: 10px;
}

/* 平板设备适配 */
@media (max-width: 1024px) {
  .performance-container {
    padding: 12px;
  }

  .date-filter {
    flex-direction: column;
    align-items: stretch;
  }

  .month-picker {
    min-width: 100%;
  }

  .button-group {
    width: 100%;
  }

  .query-btn, .refresh-btn {
    flex: 1;
  }
}

/* 手机设备适配 */
@media (max-width: 768px) {
  .performance-container {
    padding: 8px;
  }

  .breadcrumb {
    font-size: 0.9rem;
  }

  .info-row {
    flex-direction: column;
    gap: 3px;
  }

  .label {
    width: auto;
    font-weight: 500;
  }

  .card-actions {
    flex-direction: column;
  }

  .card-actions .el-button {
    margin: 2px 0;
    width: 100%;
  }

  .button-group {
    flex-direction: column;
  }

  .query-btn, .refresh-btn {
    width: 100%;
  }

  .teacher-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .teacher-info h3 {
    font-size: 16px;
  }
}

/* 小屏手机适配 */
@media (max-width: 480px) {
  .performance-container {
    padding: 6px;
  }

  .breadcrumb {
    font-size: 0.8rem;
    padding: 0 4px;
  }

  .card-content {
    padding: 12px;
  }

  .info-row {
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
