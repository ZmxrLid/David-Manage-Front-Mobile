<template>
  <div class="payment-container">
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>缴费记录</el-breadcrumb-item>
    </el-breadcrumb>

    <div class="search-container">
      <div class="search-input">
        <el-input
          placeholder="请输入学生姓名"
          suffix-icon="el-icon-search"
          v-model="studentName"
          clearable
          @keyup.enter.native="load"
        ></el-input>
      </div>
      <el-button
        type="primary"
        icon="el-icon-search"
        @click="load"
        class="search-btn"
      >搜索</el-button>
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
        <el-table-column prop="collStuname" label="学生姓名" min-width="100"></el-table-column>
        <el-table-column prop="collTime" label="缴费时间" min-width="120" :formatter="formatTime"></el-table-column>
        <el-table-column prop="collCollname" label="收费人" min-width="100"></el-table-column>
        <el-table-column prop="collShijinum" label="缴费金额" min-width="100"></el-table-column>
        <el-table-column prop="collNum" label="绩效金额" min-width="100"></el-table-column>
        <el-table-column prop="collClassname" label="为缴班级" min-width="120"></el-table-column>
        <el-table-column prop="collFromname" label="缴费人" min-width="100"></el-table-column>
        <el-table-column prop="collHours" label="增加课时" min-width="100"></el-table-column>
        <el-table-column prop="collState" label="状态" min-width="100">
          <template slot-scope="scope">
            <el-tag
              :type="getStateTagType(scope.row.collState)"
              size="small"
            >
              {{ getStateText(scope.row.collState) }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column label="操作" min-width="180" fixed="right">
          <template slot-scope="scope">
            <div class="action-buttons">
              <div v-if="scope.row.collState === 0">
                <el-button size="mini" type="primary" @click="approve(scope.row)">批准</el-button>
                <el-button size="mini" type="danger" @click="reject(scope.row.collId)">驳回</el-button>
              </div>
              <div v-else-if="scope.row.collState === 1">
                <el-button size="mini" type="primary" disabled>批准</el-button>
                <el-button size="mini" type="danger" disabled>驳回</el-button>
              </div>
              <div v-else-if="scope.row.collState === 2">
                <el-button size="mini" type="primary" @click="approve(scope.row)">批准</el-button>
                <el-button size="mini" type="warning" @click="cancelReject(scope.row.collId)">撤销</el-button>
              </div>
              <div v-else>
                <el-button size="mini" type="primary" disabled>批准</el-button>
                <el-button size="mini" type="danger" disabled>驳回</el-button>
              </div>
            </div>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- 移动端卡片视图 -->
    <div class="cards-container" v-else>
      <div class="payment-card" v-for="item in tableData" :key="item.collId">
        <div class="card-header">
          <div class="student-info">
            <h3>{{ item.collStuname }}</h3>
            <el-tag :type="getStateTagType(item.collState)" size="mini">
              {{ getStateText(item.collState) }}
            </el-tag>
          </div>
          <div class="payment-time">
            {{ formatTime(null, null, item.collTime) }}
          </div>
        </div>

        <div class="card-content">
          <div class="info-row">
            <span class="label">缴费金额:</span>
            <span class="value">{{ item.collNum }}</span>
          </div>
          <div class="info-row">
            <span class="label">增加课时:</span>
            <span class="value">{{ item.collHours }}</span>
          </div>
          <div class="info-row">
            <span class="label">缴费人:</span>
            <span class="value">{{ item.collFromname }}</span>
          </div>
          <div class="info-row">
            <span class="label">收费人:</span>
            <span class="value">{{ item.collCollname }}</span>
          </div>
          <div class="info-row">
            <span class="label">缴费班级:</span>
            <span class="value">{{ item.collClassname }}</span>
          </div>
        </div>

        <div class="card-actions">
          <div v-if="item.collState === 0">
            <el-button size="mini" type="primary" @click="approve(item)" style="flex: 1">批准</el-button>
            <el-button size="mini" type="danger" @click="reject(item.collId)" style="flex: 1">驳回</el-button>
          </div>
          <div v-else-if="item.collState === 1">
            <el-button size="mini" type="primary" disabled style="flex: 1">已批准</el-button>
          </div>
          <div v-else-if="item.collState === 2">
            <el-button size="mini" type="primary" @click="approve(item)" style="flex: 1">批准</el-button>
            <el-button size="mini" type="warning" @click="cancelReject(item.collId)" style="flex: 1">撤销</el-button>
          </div>
          <div v-else>
            <el-button size="mini" type="primary" disabled style="flex: 1">批准</el-button>
            <el-button size="mini" type="danger" disabled style="flex: 1">驳回</el-button>
          </div>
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

    <!-- 学费课时错误弹窗 -->
    <el-dialog
      title="缴费信息"
      :visible.sync="jiaofeiwerror"
      width="90%"
      :fullscreen="isMobile"
      :lock-scroll="false"
    >
      <div class="dialog-content">
        本次缴费于往期不同，建议点击取消并新建一位同名学生，否则将影响老师的课时统计（如果是首次缴费请忽略，点击确认）
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button @click="jiaofeiwerror = false">取 消</el-button>
        <el-button type="primary" @click="jiaofeiftrun">确 定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: "FinanceMaster",
  data(){
    return{
      tableData: [],
      total: 0,
      pageNum:1,
      pageSize:6,
      visible: false,
      collapseBtnClass: 'el-icon-s-fold',
      isCollapse:false,
      sideWidth: 200,
      studentName:"",
      jiaofeiwerror :false,
      isMobile: false
    }
  },
  created() {
    this.checkDevice();
    //请求分页查询数据
    this.load()
  },
  methods:{
    checkDevice() {
      this.isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) ||
        window.innerWidth <= 768;
    },
    load(){
      this.request.get('/coll/pageMaster',{
        params:{
          pageNum:this.pageNum,
          pageSize:this.pageSize,
          masterId:localStorage.getItem("masterId"),
          studentName:this.studentName
        }
      }).then(res =>{
        console.log(res)
        this.tableData = res.records
        this.total = res.total
      })
    },
    handleSizeChange(pageSize){//点击下方分页，请求查询
      this.pageSize = pageSize
      this.load()
    },
    handleCurrentChange(pageNum){//点击下方分页，请求查询
      this.pageNum = pageNum
      this.load()
    },
    getStateText (state) {
      switch (state) {
        case 0:
          return '未批准'
        case 1:
          return '已批准'
        case 2:
          return '已驳回'
        default:
          return '未知状态'
      }
    },
    getStateTagType(state) {
      switch (state) {
        case 0:
          return 'danger'
        case 1:
          return 'success'
        case 2:
          return 'warning'
        default:
          return 'info'
      }
    },
    approve (coll) {
      this.$confirm('此操作将不可撤销, 是否继续?', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.request.post('student/stuclasscollbyid?studentId='+coll.collStuid).then(res => {
          const intValue = Number(res); // 假设res是int类型
          const bigDecimalValue = Number(coll.collNum); // 假设collNum是BigDecimal对应的值
          const collHoursValue = Number(coll.collHours)
          const result = parseFloat((bigDecimalValue / collHoursValue).toFixed(2));
          if (intValue === result){
            this.request.post("/coll/approve?collId="+coll.collId).then(res =>{
              if (res){ // 更新表格中对应行的状态
                const targetRow = this.tableData.find(item => item.collId === coll.collId);
                if (targetRow) {
                  targetRow.collState = 1; // 设置为已批准状态
                }
                this.load()
                this.$message({
                  type: 'success',
                  message: '批准成功!'
                })
              }else {
                this.$message({
                  type:"error",
                  message:"批准失败"
                })
              }
            })
          }else{
            this.$confirm('交费金额与往期不同，可能会影响老师考勤，建议取消并新建一位同名学生(新学员请忽略), 是否继续?', '提示', {
              confirmButtonText: '确定',
              cancelButtonText: '取消',
              type: 'warning'
            }).then(() => {
              this.request.post("/coll/approve?collId="+coll.collId).then(res =>{
                if (res){ // 更新表格中对应行的状态
                  const targetRow = this.tableData.find(item => item.collId === coll.collId);
                  if (targetRow) {
                    targetRow.collState = 1; // 设置为已批准状态
                  }
                  this.load()
                  this.$message({
                    type: 'success',
                    message: '批准成功!'
                  })
                }else {
                  this.$message({
                    type:"error",
                    message:"批准失败"
                  })
                }
              })
            }).catch(() => {
              this.$message({
                type: 'info',
                message: '已取消删除'
              });
            });
          }
        })
      })
        .catch(() => {
          this.$message({
            type: 'info',
            message: '已取消批准'
          });
        });
    },
    reject (collId) {
      this.$confirm('此操作将不可撤销, 是否继续?', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.request.post("/coll/reject?collId="+collId).then(res =>{
          if (res){
            // 更新表格中对应行的状态
            const targetRow = this.tableData.find(item => item.collId === collId);
            if (targetRow) {
              targetRow.collState = 2; // 设置为已驳回状态
            }
            this.load()
            this.$message({
              type: 'success',
              message: '驳回成功!'
            })
          }
        })
      }).catch(() => {
        this.$message({
          type: 'info',
          message: '已取消驳回'
        });
      });
    },
    formatTime (row, column, cellValue) {
      if (!cellValue) return ''
      // 如果是时间戳
      if (typeof cellValue === 'number') {
        return new Date(cellValue).toLocaleDateString('zh-CN')
      }
      // 如果是日期字符串
      if (typeof cellValue === 'string') {
        const date = new Date(cellValue)
        return `${date.getFullYear()}-${(date.getMonth() + 1).toString().padStart(2, '0')}-${date.getDate().toString().padStart(2, '0')}`
      }
      return cellValue
    },
    cancelReject (collId) {
      this.$confirm('此操作将不可撤销, 是否继续?', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.request.post("/coll/cancelReject?collId="+collId).then(res =>{
          if (res){// 更新表格中对应行的状态
            const targetRow = this.tableData.find(item => item.collId === collId);
            if (targetRow) {
              targetRow.collState = 0; // 设置为未批准状态
            }
            this.load()
            this.$message({
              type: 'success',
              message: '撤销驳回成功!'
            })
          }
        })
      }).catch(() => {
        this.$message({
          type: 'info',
          message: '已取消撤销驳回'
        });
      });
    },
    jiaofeiftrun() {
      // 这里应该是处理确认操作的逻辑
      this.jiaofeiwerror = false;
    }
  }
}
</script>

<style scoped>
.payment-container {
  padding: 16px;
  max-width: 1200px;
  margin: 0 auto;
}

.breadcrumb {
  padding: 0 8px;
  margin-bottom: 20px;
}

.search-container {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-items: center;
  margin-bottom: 20px;
  padding: 0 8px;
}

.search-input {
  flex: 1;
  min-width: 200px;
}

.search-btn {
  flex-shrink: 0;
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

.pagination-container {
  display: flex;
  justify-content: center;
  padding: 0 8px;
}

.dialog-content {
  line-height: 1.6;
}

/* 移动端卡片样式 */
.cards-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 20px;
}

.payment-card {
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

.student-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.student-info h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}

.payment-time {
  font-size: 14px;
  color: #909399;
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
  width: 80px;
  color: #909399;
  flex-shrink: 0;
}

.value {
  flex: 1;
  color: #606266;
}

.card-actions {
  padding: 15px;
  border-top: 1px solid #ebeef5;
}

.card-actions > div {
  display: flex;
  gap: 10px;
}

/* 平板设备适配 */
@media (max-width: 1024px) {
  .payment-container {
    padding: 12px;
  }

  .search-container {
    flex-direction: column;
    align-items: stretch;
  }

  .search-input {
    min-width: 100%;
  }

  .search-btn {
    width: 100%;
  }
}

/* 手机设备适配 */
@media (max-width: 768px) {
  .payment-container {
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

  .card-actions > div {
    flex-direction: column;
  }

  .card-actions .el-button {
    margin: 2px 0;
    width: 100%;
  }

  .student-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .student-info h3 {
    font-size: 16px;
  }
}

/* 小屏手机适配 */
@media (max-width: 480px) {
  .payment-container {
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
}
</style>
