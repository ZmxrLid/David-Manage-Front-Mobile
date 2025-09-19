<template>
  <div class="student-container">
    <el-breadcrumb separator="/">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>学生管理</el-breadcrumb-item>
    </el-breadcrumb>

    <div class="search-section">
      <div class="search-controls">
        <el-input
          placeholder="请输入学生姓名"
          suffix-icon="el-icon-search"
          v-model="studentName"
          class="search-input"
          @keyup.enter.native="load"
        ></el-input>
        <el-button type="primary" @click="load" class="search-btn">搜索</el-button>
      </div>
    </div>

    <!-- 桌面端表格视图 -->
    <div class="table-container" v-if="!isMobile">
      <el-table :data="tableData" border stripe :header-cell-class-name="'headerBG'">
        <el-table-column prop="studentName" label="学生姓名" min-width="100" width="100"></el-table-column>
        <el-table-column prop="studentSex" label="性别" width="50"></el-table-column>
<!--        <el-table-column prop="studentAge" label="年龄" width="50"></el-table-column>-->
<!--        <el-table-column prop="studentMatel" label="母亲电话" width="110"></el-table-column>-->
        <el-table-column prop="studentClassname" label="课程名称"></el-table-column>
        <el-table-column prop="studentTeachername" label="老师" width="110"></el-table-column>
        <el-table-column prop="studentHours" label="剩余课时" width="110">
          <template slot-scope="scope">
            <span :style="{color: scope.row.studentHours <= 2 ? 'red' : '',fontWeight: scope.row.studentHours <= 2 ? 'bold' : ''}">
              {{ scope.row.studentHours }}
            </span>
            <span v-if="scope.row.studentHours <= 2" style="color: red; font-weight: bold; margin-left: 5px;">
              (请及时续费)
            </span>
          </template>
        </el-table-column>
        <el-table-column prop="studentClasscoll" label="课时费" width="100"></el-table-column>
        <el-table-column prop="studentState" label="状态" width="50">
          <template slot-scope="scope">
            <span :style="{ color: scope.row.studentState === 1 ? 'green' : 'red' }">
              {{ scope.row.studentState === 1 ? '在读' : '离校' }}
            </span>
          </template>
        </el-table-column>
        <el-table-column prop="studentTime" label="入校时间" width="100" :formatter="formatTime"></el-table-column>
        <el-table-column prop="studentMa" label="母亲姓名" width="100"></el-table-column>
        <el-table-column label="缴费" width="90">
          <template slot-scope="scope">
            <el-button type="success" @click="collw(scope.row)">缴费<i class="el-icon-edit"></i></el-button>
          </template>
        </el-table-column>
        <el-table-column prop="studentFatel" label="父亲电话" width="110"></el-table-column>
        <el-table-column prop="studentOther" label="其他亲属"></el-table-column>
        <el-table-column prop="studentOthertel" label="其他亲属电话" width="130"></el-table-column>
      </el-table>
    </div>

    <!-- 移动端卡片视图 -->
    <div class="cards-container" v-else>
      <div class="student-card" v-for="student in tableData" :key="student.studentId">
        <div class="card-header">
          <div class="student-basic-info">
            <h3>{{ student.studentName }}</h3>
            <span :class="['status-badge', { 'active': student.studentState === 1, 'inactive': student.studentState === 0 }]">
              {{ student.studentState === 1 ? '在读' : '离校' }}
            </span>
          </div>
          <div class="student-meta">
            <span>{{ student.studentSex }}/{{ student.studentAge }}岁</span>
          </div>
        </div>

        <div class="card-content">
          <div class="info-row">
            <span class="label">课程:</span>
            <span class="value">{{ student.studentClassname }}</span>
          </div>
          <div class="info-row">
            <span class="label">老师:</span>
            <span class="value">{{ student.studentTeachername }}</span>
          </div>
          <div class="info-row">
            <span class="label">剩余课时:</span>
            <span
              :class="['value', 'hours', { 'low-hours': student.studentHours <= 2 }]"
            >
              {{ student.studentHours }}
              <span v-if="student.studentHours <= 2" class="warning-text">(请及时续费)</span>
            </span>
          </div>
          <div class="info-row">
            <span class="label">入校时间:</span>
            <span class="value">{{ formatTime(null, null, student.studentTime) }}</span>
          </div>
          <div class="info-row">
            <span class="label">母亲:</span>
            <span class="value">{{ student.studentMa }} ({{ student.studentMatel }})</span>
          </div>
          <div class="info-row" v-if="student.studentFa || student.studentFatel">
            <span class="label">父亲:</span>
            <span class="value">{{ student.studentFa }} ({{ student.studentFatel }})</span>
          </div>
          <div class="info-row" v-if="student.studentOther || student.studentOthertel">
            <span class="label">其他亲属:</span>
            <span class="value">{{ student.studentOther }} ({{ student.studentOthertel }})</span>
          </div>
        </div>

        <div class="card-actions">
          <el-button type="success" size="mini" @click="collw(student)">缴费</el-button>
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

    <!-- 学费弹窗 -->
    <el-dialog
      title="缴费信息"
      :visible.sync="jiaofeiw"
      width="90%"
      :fullscreen="isMobile"
    >
      <el-form label-width="80px" size="small">
        <el-form-item label="缴费详情">
          <div class="fee-details">
            <p>缴费课程：{{collform.collClassname}}</p>
            <p>缴费学员：{{collform.collStuname}}</p>
          </div>
        </el-form-item>
        <el-form-item label="缴费金额">
          <el-input v-model="collform.collShijinum" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="绩效金额">
          <el-input v-model="collform.collNum" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="缴费人">
          <el-input v-model="collform.collFromname" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="增加课时">
          <el-input v-model="collform.collHours" autocomplete="off"></el-input>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="jiaofeiw = false">取 消</el-button>
        <el-button type="primary" @click="jiaofeif">确 定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: 'StudentTeacher',
  data () {
    return {
      pageNum: 1,
      pageSize: 6,
      total: 0,
      tableData: [],
      studentName: '',
      form: {},
      collform: {},
      jiaofeiw: false,
      isMobile: false
    }
  },
  created () {
    this.checkDevice();
    if (localStorage.getItem('teacherId') == null) {
      this.$router.push('/login')
    }
    this.load()
  },
  methods: {
    checkDevice () {
      this.isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) ||
        window.innerWidth <= 768;
    },
    load () {
      this.request.get('student/pageteacher', {
        params: {
          teacherId: localStorage.getItem('teacherId'),
          studentName: this.studentName,
          pageNum: this.pageNum,
          pageSize: this.pageSize
        }
      }).then(res => {
        if (res) {
          this.tableData = res.records
          this.total = res.total
        }
      })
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
    handleSizeChange (pageSize) {
      this.pageSize = pageSize
      this.load()
    },
    handleCurrentChange (pageNum) {
      this.pageNum = pageNum
      this.load()
    },
    collw (row) {
      this.collform = {}
      this.collform.collStuname = row.studentName
      this.collform.collStuid = row.studentId
      this.collform.collCollid = localStorage.getItem('teacherId')
      this.collform.collClassid = row.studentClassid
      this.collform.collClassname = row.studentClassname
      this.request.get('/class/getbyteacherid?classId=' + row.studentClassid).then(res => {
        if (res.really == true) {
          this.collform.collMasterid = res.data.classMasterid
        }
      })
      this.request.get('/teacher/getByteacherId?teacherId=' + localStorage.getItem('teacherId')).then(res => {
        if (res.really == true) {
          this.collform.collCollname = res.data.teacherName
        }
      })
      this.jiaofeiw = true
    },
    jiaofeif () {
      console.log(this.collform)
      this.request.post('/coll/addteacher', this.collform).then(res => {
        if (res.really) {
          this.$message.success("缴费成功")
          this.jiaofeiw = false
          this.load()
        } else {
          this.$message.error("缴费失败")
        }
      })
    },
  },
  components: {}
}
</script>

<style scoped>
.student-container {
  padding: 16px;
  max-width: 1200px;
  margin: 0 auto;
}

.search-section {
  margin-bottom: 20px;
}

.search-controls {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.search-input {
  flex: 1;
  min-width: 200px;
}

.search-btn {
  flex-shrink: 0;
}

.table-container {
  margin-bottom: 20px;
  overflow-x: auto;
}

.pagination-container {
  display: flex;
  justify-content: center;
  padding: 10px 0;
}

/* 移动端卡片样式 */
.cards-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 20px;
}

.student-card {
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

.student-basic-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.student-basic-info h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}

.status-badge {
  padding: 3px 8px;
  border-radius: 10px;
  font-size: 12px;
  font-weight: bold;
}

.status-badge.active {
  background-color: #f0f9eb;
  color: #67c23a;
}

.status-badge.inactive {
  background-color: #fef0f0;
  color: #f56c6c;
}

.student-meta {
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

.hours.low-hours {
  color: #f56c6c;
  font-weight: bold;
}

.warning-text {
  color: #f56c6c;
  font-size: 12px;
  margin-left: 5px;
}

.card-actions {
  padding: 15px;
  border-top: 1px solid #ebeef5;
  text-align: right;
}

/* 弹窗样式 */
.fee-details p {
  margin: 5px 0;
}

/* 平板设备适配 */
@media (max-width: 1024px) {
  .student-container {
    padding: 12px;
  }

  .search-controls {
    flex-direction: column;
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
  .student-container {
    padding: 8px;
  }

  .info-row {
    flex-direction: column;
    gap: 3px;
  }

  .label {
    width: auto;
    font-weight: 500;
  }

  .student-basic-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .student-basic-info h3 {
    font-size: 16px;
  }
}

/* 小屏手机适配 */
@media (max-width: 480px) {
  .student-container {
    padding: 6px;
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
