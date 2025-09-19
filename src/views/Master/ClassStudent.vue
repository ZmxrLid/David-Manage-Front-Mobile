<template>
  <div class="class-student-container">
    <!-- 面包屑导航 -->
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item :to="{ path: '/master/class' }">班级管理</el-breadcrumb-item>
      <el-breadcrumb-item>{{className}}</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 班级信息栏 -->
    <div class="class-info-section">
      <div class="class-info">
        <span class="info-label">班级：</span>
        <span class="info-value">{{className}}</span>
        <span class="info-label">老师：</span>
        <span class="info-value">{{teacherName}}</span>
      </div>

      <div class="action-bar">
        <div class="search-container">
          <el-input
            placeholder="请输入学生姓名"
            v-model="studentName"
            class="search-input"
            suffix-icon="el-icon-search"
            @keyup.enter.native="begin"
          >
          </el-input>
          <el-button type="primary" @click="begin">搜索</el-button>
        </div>
        <el-button type="danger" @click="xgbjls" class="change-teacher-btn">
          更改老师<i class="el-icon-remove-outline"></i>
        </el-button>
      </div>
    </div>

    <!-- 学生表格 -->
    <div class="table-container">
      <el-table :data="classStudent" border stripe :header-cell-class-name="'headerBG'">
        <el-table-column prop="studentName" label="学生姓名" min-width="120">
        </el-table-column>
        <el-table-column prop="studentHours" label="所剩课时" width="120">
        </el-table-column>
      </el-table>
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

    <!-- 修改老师弹窗 -->
    <el-dialog title="更换老师" :visible.sync="xgbj" :style="dialogStyle">
      <el-form label-width="80px" size="big">
        <el-form-item label="ID" style="display: none">
          <el-input v-model="formteacher.classId" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="班级名">
          <el-input v-model="formteacher.className" autocomplete="off" :disabled="true"></el-input>
        </el-form-item>
        <el-form-item label="选择老师">
          <el-select v-model="formteacher.classTeacherid" placeholder="请选择老师">
            <el-option
              v-for="item in optionsadd"
              :key="item.valueAdd"
              :label="item.labelAdd"
              :value="item.valueAdd">
            </el-option>
          </el-select>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="xgbj = false">取 消</el-button>
        <el-button type="primary" @click="xiugaibanjilaoshi">确 定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: "ClassStudent",
  data () {
    return {
      classId: '',
      class:{},
      className: '',
      classStudent: [],
      pageNum: 1,
      pageSize: 6,
      total: 0,
      studentName: '',
      teacherName: '',
      form: {},
      xgbj: false,
      optionsadd: [],
      valueAdd: '',
      formteacher: {},
      screenWidth: document.documentElement.clientWidth
    }
  },
  created () {
    this.load()
    window.addEventListener('resize', this.handleResize);
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.handleResize);
  },
  computed: {
    dialogStyle() {
      return { maxWidth: this.screenWidth < 768 ? '90%' : '500px' };
    }
  },
  methods: {
    handleResize() {
      this.screenWidth = document.documentElement.clientWidth;
    },
    load () {
      this.classId = localStorage.getItem('classId')
      if (this.classId === null || this.classId === '' || this.classId === undefined){
        this.$router.push('/master/class')
      }
      this.request.get('/class/getClassName', {
        params: {
          classId: this.classId
        }
      }).then(res => {
        this.class = res.data
        this.className = res.data.className
        this.request.get('/teacher/getByteacherId', {
          params: {
            teacherId: res.data.classTeacherid
          }
        }).then(res => {
          this.teacherName = res.data.teacherName
        })
      })
      this.begin()
    },
    begin () {
      this.request.get('/student/getClassStudentPage', {
        params: {
          pageNum: this.pageNum,
          pageSize: this.pageSize,
          classId: this.classId,
          studentName: this.studentName
        }
      }).then(res => {
        this.classStudent = res.records
        this.total = res.total
      })
    },
    xgbjls () {
      this.xgbj = true
      this.formteacher = {...this.class}
      this.request.get('teacher/teaForClass', {
        params: {
          masterId: localStorage.getItem("masterId")
        }
      }).then(res => {
        if (res.really) {
          this.teacherfrom = res.data
          this.optionsadd = []
          for (let i = 0; i < this.teacherfrom.length; i++) {
            this.optionsadd.push({
              valueAdd: this.teacherfrom[i].teacherId,
              labelAdd: this.teacherfrom[i].teacherName
            })
          }
        }
      })
    },
    xiugaibanjilaoshi () {
      this.request.post('/class/updateClassTeacher', this.formteacher).then(res => {
        if (res.really) {
          this.$message.success('修改成功！')
          this.xgbj = false
          this.load()
        } else {
          this.$message.error('修改失败！')
        }
      })
    },
    handleSizeChange(pageSize){
      this.pageSize = pageSize
      this.begin()
    },
    handleCurrentChange(pageNum){
      this.pageNum = pageNum
      this.begin()
    }
  }
}
</script>

<style scoped>
.class-student-container {
  padding: 0 16px 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.breadcrumb {
  padding: 16px 0;
}

.class-info-section {
  padding: 16px 0;
  margin-bottom: 24px;
  border-bottom: 1px solid #ebeef5;
}

.class-info {
  margin-bottom: 16px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px 16px;
}

.info-label {
  color: #909399;
  font-size: 14px;
}

.info-value {
  font-weight: bold;
  color: #606266;
  margin-right: 16px;
}

.action-bar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
}

.search-container {
  display: flex;
  gap: 8px;
}

.search-input {
  width: 200px;
}

.change-teacher-btn {
  margin-left: auto;
}

.table-container {
  margin-bottom: 20px;
  overflow-x: auto;
}

.pagination-container {
  display: flex;
  justify-content: center;
}

/* 平板设备响应式 */
@media screen and (max-width: 1024px) {
  .class-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }
}

/* 手机设备响应式 */
@media screen and (max-width: 768px) {
  .class-student-container {
    padding: 0 12px 16px;
  }

  .action-bar {
    flex-direction: column;
    align-items: stretch;
    gap: 12px;
  }

  .search-container {
    width: 100%;
  }

  .search-input {
    flex: 1;
    min-width: 0;
  }

  .change-teacher-btn {
    margin-left: 0;
    width: 100%;
  }

  .class-info {
    font-size: 14px;
  }

  .info-label, .info-value {
    font-size: inherit;
  }
}

/* 小屏手机响应式 */
@media screen and (max-width: 480px) {
  .breadcrumb {
    font-size: 14px;
  }

  .class-info {
    font-size: 13px;
  }

  .search-container {
    flex-direction: column;
  }

  .search-input {
    width: 100%;
  }
}

/* 表格在小屏幕上的适配 */
@media screen and (max-width: 480px) {
  ::v-deep .el-table td,
  ::v-deep .el-table th {
    padding: 8px 4px;
  }

  ::v-deep .el-table .cell {
    font-size: 13px;
    line-height: 18px;
  }
}

/* 分页在小屏幕上的适配 */
@media screen and (max-width: 480px) {
  ::v-deep .el-pagination__jump {
    margin-left: 0;
    display: block;
    width: 100%;
    text-align: center;
    margin-top: 8px;
  }

  ::v-deep .el-pagination__editor {
    width: 40px;
  }
}
</style>
