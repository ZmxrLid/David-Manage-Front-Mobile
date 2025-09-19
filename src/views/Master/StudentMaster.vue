<template>
  <div class="student-management-container">
    <!-- 面包屑导航 -->
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>学生管理</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 搜索和操作栏 -->
    <div class="search-section">
      <div class="search-controls">
        <el-input
          placeholder="请输入学生姓名"
          v-model="studentName"
          suffix-icon="el-icon-search"
          class="search-input"
          @keyup.enter.native="load"
        >
        </el-input>
        <el-button type="primary" @click="load" class="search-btn">搜索</el-button>
        <el-button type="success" @click="add" class="add-btn">新增<i class="el-icon-circle-plus-outline"></i></el-button>
      </div>
    </div>

    <!-- 桌面端表格视图 -->
    <div class="table-view" v-if="!isMobile">
      <el-table :data="tableData" border stripe :header-cell-class-name="'headerBG'">
        <el-table-column prop="studentName" label="学生姓名" min-width="100" width="100"></el-table-column>
        <el-table-column prop="studentSex" label="性别" width="50"></el-table-column>
<!--        <el-table-column prop="studentAge" label="年龄" width="50"></el-table-column>-->
<!--        <el-table-column prop="studentMatel" label="母亲电话" width="110"></el-table-column>-->
        <el-table-column prop="studentClassname" label="课程名称"></el-table-column>
        <el-table-column prop="studentTeachername" label="老师" width="110"></el-table-column>
        <el-table-column prop="studentZhours" label="总课时" width="110"></el-table-column>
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
        <el-table-column prop="studentState" label="状态" width="50">
          <template slot-scope="scope">
            <span :style="{ color: scope.row.studentState === 1 ? 'green' : 'red' }">
              {{ scope.row.studentState === 1 ? '在读' : '离校' }}
            </span>
          </template>
        </el-table-column>
        <el-table-column prop="studentClasscoll" label="课时费" width="100"></el-table-column>
        <el-table-column prop="studentTime" label="入校时间" width="100" :formatter="formatTime"></el-table-column>
        <el-table-column prop="studentMa" label="母亲姓名" width="100"></el-table-column>
        <el-table-column label="缴费" width="90">
          <template slot-scope="scope">
            <el-button type="success" @click="collw(scope.row)">缴费<i class="el-icon-edit"></i></el-button>
          </template>
        </el-table-column>
        <el-table-column label="操作" width="168">
          <template slot-scope="scope">
            <el-button type="warning" @click="upload(scope.row)">编辑<i class="el-icon-edit"></i></el-button>
            <el-button type="danger" @click="deleteStudent(scope.row.studentId,scope.row.studentState)">结课<i class="el-icon-remove-outline"></i></el-button>
          </template>
        </el-table-column>
        <el-table-column prop="studentFatel" label="父亲电话" width="110"></el-table-column>
        <el-table-column prop="studentOther" label="其他亲属"></el-table-column>
        <el-table-column prop="studentOthertel" label="其他亲属电话" width="130"></el-table-column>
      </el-table>
    </div>

    <!-- 移动端卡片视图 -->
    <div class="cards-view" v-else>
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
            <span class="label">总课时:</span>
            <span class="value">{{ student.studentZhours }}</span>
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
          <el-button type="warning" size="mini" @click="upload(student)">编辑</el-button>
          <el-button
            type="danger"
            size="mini"
            @click="deleteStudent(student.studentId, student.studentState)"
            :disabled="student.studentState === 0"
          >
            {{ student.studentState === 0 ? '已结课' : '结课' }}
          </el-button>
        </div>
      </div>
    </div>

    <!-- 分页控件 -->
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

    <!-- 新增学生弹窗 -->
    <el-dialog title="新增学生" :visible.sync="addwindows" :fullscreen="isMobile" width="90%">
      <el-form label-width="80px" size="small">
        <div class="form-row">
          <el-form-item label="学生姓名">
            <el-input v-model="form.studentName" autocomplete="off"></el-input>
          </el-form-item>
          <el-form-item label="学生性别">
            <el-input v-model="form.studentSex" autocomplete="off"></el-input>
          </el-form-item>
        </div>
        <div class="form-row">
          <el-form-item label="学生年龄">
            <el-input v-model="form.studentAge" autocomplete="off"></el-input>
          </el-form-item>
          <el-form-item label="母亲姓名">
            <el-input v-model="form.studentMa" autocomplete="off"></el-input>
          </el-form-item>
        </div>
        <el-form-item label="母亲电话">
          <el-input v-model="form.studentMatel" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="选择班级">
          <el-select v-model="form.studentClassid" placeholder="请选择班级" style="width: 100%">
            <el-option
              v-for="item in optionsadd"
              :key="item.valueAdd"
              :label="item.labelAdd"
              :value="item.valueAdd">
            </el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="父亲姓名">
          <el-input v-model="form.studentFa" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="父亲电话">
          <el-input v-model="form.studentFatel" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="其他亲属">
          <el-input v-model="form.studentOther" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="亲属电话">
          <el-input v-model="form.studentOthertel" autocomplete="off"></el-input>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="addwindows = false">取 消</el-button>
        <el-button type="primary" @click="addfasong">确 定</el-button>
      </div>
    </el-dialog>

    <!-- 修改学生弹窗 -->
    <el-dialog title="修改学生信息" :visible.sync="xiuwindows" :fullscreen="isMobile" width="90%">
      <el-form label-width="80px" size="small">
        <el-form-item label="ID" style="display: none">
          <el-input v-model="form.studentId" autocomplete="off"></el-input>
        </el-form-item>
        <div class="form-row">
          <el-form-item label="学生姓名">
            <el-input v-model="form.studentName" autocomplete="off"></el-input>
          </el-form-item>
          <el-form-item label="学生性别">
            <el-input v-model="form.studentSex" autocomplete="off"></el-input>
          </el-form-item>
        </div>
        <div class="form-row">
          <el-form-item label="学生年龄">
            <el-input v-model="form.studentAge" autocomplete="off"></el-input>
          </el-form-item>
          <el-form-item label="母亲姓名">
            <el-input v-model="form.studentMa" autocomplete="off"></el-input>
          </el-form-item>
        </div>
        <el-form-item label="母亲电话">
          <el-input v-model="form.studentMatel" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="选择班级">
          <el-select v-model="form.studentClassid" placeholder="请选择班级" style="width: 100%">
            <el-option
              v-for="item in options"
              :key="item.value"
              :label="item.label"
              :value="item.value">
            </el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="父亲姓名">
          <el-input v-model="form.studentFa" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="父亲电话">
          <el-input v-model="form.studentFatel" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="其他亲属">
          <el-input v-model="form.studentOther" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="亲属电话">
          <el-input v-model="form.studentOthertel" autocomplete="off"></el-input>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="xiuwindows = false">取 消</el-button>
        <el-button type="primary" @click="savexiugai">确 定</el-button>
      </div>
    </el-dialog>

    <!-- 缴费弹窗 -->
    <el-dialog title="缴费信息" :visible.sync="jiaofeiw" :fullscreen="isMobile" width="90%">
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

    <!-- 缴费警告弹窗 -->
    <el-dialog title="缴费提醒" :visible.sync="jiaofeiwerror" :fullscreen="isMobile" width="90%">
      <p class="warning-message">
        本次缴费于往期不同，建议点击取消并新建一位同名学生，否则将影响老师的课时统计（如果是首次缴费请忽略，点击确认）
      </p>
      <div slot="footer" class="dialog-footer">
        <el-button @click="jiaofeiwerror = false">取 消</el-button>
        <el-button type="primary" @click="jiaofeiftrun">确 定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: 'StudentMaster',
  data () {
    return {
      pageNum: 1,
      pageSize: 6,
      total: 0,
      tableData: [],
      studentName: '',
      addwindows: false,
      xiuwindows: false,
      form: {},
      classfrom: [],
      optionsadd: [],
      valueAdd: '',
      options: [],
      value: '',
      collform: {},
      jiaofeiw: false,
      jiaofeiwerror: false,
      isMobile: false
    }
  },
  created () {
    if (localStorage.getItem('masterId') == null) {
      this.$router.push('/login')
    }
    this.checkDevice()
    this.load()
  },
  methods: {
    checkDevice () {
      this.isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) ||
        window.innerWidth <= 768;
    },
    load () {
      this.request.get('student/page', {
        params: {
          masterId: localStorage.getItem('masterId'),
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
    add () {
      this.addwindows = true
      this.form = {}
      this.request.get('class/classByMaster', {
        params: {
          masterId: localStorage.getItem('masterId'),
        }
      }).then(res => {
        if (res.really) {
          this.classfrom = res.data
          this.optionsadd = []
          for (let i = 0; i < this.classfrom.length; i++) {
            this.optionsadd.push({
              valueAdd: this.classfrom[i].classId,
              labelAdd: this.classfrom[i].className
            })
          }
        }
      })
    },
    addfasong () {
      console.log(this.form)
      this.form.studentMasterid = localStorage.getItem('masterId')
      this.request.post('/student/add', this.form).then(res => {
        if (res.really) {
          this.$message.success('保存成功')
          this.addwindows = false
          this.load()
        } else {
          this.$message.error('保存失败')
        }
      })
    },
    upload (row) {
      this.form = row
      this.xiuwindows = true
      this.request.get('class/classByMaster', {
        params: {
          masterId: localStorage.getItem('masterId'),
        }
      }).then(res => {
        if (res.really) {
          this.classfrom = res.data
          this.options = []
          for (let i = 0; i < this.classfrom.length; i++) {
            this.options.push({
              value: this.classfrom[i].classId,
              label: this.classfrom[i].className
            })
          }
        }
      })
    },
    savexiugai () {
      this.request.post('/student/update', this.form).then(res => {
        if (res) {
          this.$message.success("保存成功")
          this.xiuwindows = false
          this.load()
        } else {
          this.$message.error("保存失败")
        }
      })
    },
    deleteStudent (id, state) {
      if (state === 0) {
        this.$message.error("已经退课")
      } else {
        this.$confirm('此操作将不可撤销, 是否继续?', '提示', {
          confirmButtonText: '确定',
          cancelButtonText: '取消',
          type: 'warning'
        }).then(() => {
          this.request.post("/student/delect?studentId=" + id).then(res => {
            if (res) {
              this.load()
              this.$message({
                type: 'success',
                message: '删除成功!'
              })
            } else {
              this.$message({
                type: "error",
                message: "删除失败"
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
      this.collform.collCollid = localStorage.getItem('masterId')
      this.collform.collClassid = row.studentClassid
      this.collform.collClassname = row.studentClassname
      this.collform.collMasterid = localStorage.getItem('masterId')
      this.request.get('/master/get?masterId=' + localStorage.getItem('masterId')).then(res => {
        if (res.really == true) {
          this.collform.collCollname = res.data.masterName
        }
      })
      this.jiaofeiw = true
    },
    jiaofeif () {
      console.log(this.collform.collStuid)
      this.request.post('student/stuclasscollbyid?studentId=' + this.collform.collStuid).then(res => {
        const intValue = Number(res); // 假设res是int类型
        const bigDecimalValue = Number(this.collform.collNum); // 假设collNum是BigDecimal对应的值
        const collHoursValue = Number(this.collform.collHours)
        const result = parseFloat((bigDecimalValue / collHoursValue).toFixed(2));
        console.log(result, intValue, bigDecimalValue, collHoursValue)
        if (intValue === result) {
          this.request.post('/coll/add', this.collform).then(res => {
            if (res.really) {
              this.$message.success("缴费成功")
              this.jiaofeiw = false
              this.load()
            } else {
              this.$message.error("缴费失败")
            }
          })
        } else {
          this.jiaofeiwerror = true
        }
      })
    },
    jiaofeiftrun () {
      this.request.post('/coll/add', this.collform).then(res => {
        if (res.really) {
          this.$message.success("缴费成功")
          this.jiaofeiwerror = false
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
.student-management-container {
  padding: 20px;
  max-width: 1400px;
  margin: 0 auto;
}

.breadcrumb {
  margin-bottom: 20px;
}

.search-section {
  margin-bottom: 20px;
}

.search-controls {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.search-input {
  flex: 1;
  min-width: 200px;
}

.search-btn,
.add-btn {
  white-space: nowrap;
}

/* 桌面端表格样式保持不变 */
.table-view {
  margin-bottom: 20px;
}

/* 移动端卡片样式 */
.cards-view {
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
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}

.pagination-container {
  display: flex;
  justify-content: center;
  margin-top: 20px;
}

/* 弹窗样式 */
.form-row {
  display: flex;
  gap: 15px;
}

.form-row .el-form-item {
  flex: 1;
}

.fee-details p {
  margin: 5px 0;
}

.warning-message {
  line-height: 1.6;
  color: #606266;
}

.dialog-footer {
  text-align: right;
}

/* 移动端适配 */
@media (max-width: 768px) {
  .student-management-container {
    padding: 15px 10px;
  }

  .search-controls {
    flex-direction: column;
  }

  .search-input {
    width: 100%;
    margin-bottom: 10px;
  }

  .search-btn,
  .add-btn {
    width: 100%;
    margin-bottom: 10px;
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
    width: 100%;
    margin: 2px 0;
  }

  .form-row {
    flex-direction: column;
    gap: 0;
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

@media (max-width: 480px) {
  .student-management-container {
    padding: 10px 5px;
  }

  .card-content {
    padding: 12px;
  }

  .info-row {
    font-size: 13px;
  }

  .pagination-container ::v-deep .el-pagination__jump {
    display: none;
  }

  .pagination-container ::v-deep .el-pagination__sizes {
    display: none;
  }
}
</style>
