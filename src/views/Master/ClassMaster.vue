<template>
  <div class="class-management-container">
    <!-- 面包屑导航 -->
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>班级管理</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 操作栏 -->
    <div class="action-bar">
      <el-button class="add-button" type="success" @click="handleAdd">
        新增<i class="el-icon-circle-plus-outline"></i>
      </el-button>
    </div>

    <!-- 新增弹窗 -->
    <el-dialog title="班级信息" :visible.sync="addWindows" width="90%" :style="dialogStyle">
      <el-form label-width="80px" size="big">
        <el-form-item label="班级名">
          <el-input v-model="from.className" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="选择老师">
          <el-select v-model="from.classTeacherid" placeholder="请选择老师">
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
        <el-button @click="addWindows = false">取 消</el-button>
        <el-button type="primary" @click="add">确 定</el-button>
      </div>
    </el-dialog>

    <!-- 班级卡片容器 -->
    <div class="classes-container">
      <div class="class-card" v-for="(item,index) in this.classfrom" :key="index" @click="tiaozhuan(item.classId)">
        <span class="class-name">{{item.className}}</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "ClasseMaster",
  data () {
    return {
      teacherfrom:[],
      classfrom:[],
      addWindows:false,
      from: {},
      optionsadd: [],
      valueAdd: '',
      screenWidth: document.documentElement.clientWidth
    }
  },
  created () {
    if (localStorage.getItem("masterId")==null){
      this.$router.push('/login')
    }
    this.fandteacher()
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
    fandteacher () {
      this.request.get('teacher/teaForClass', {
        params: {
          masterId: localStorage.getItem("masterId")
        }
      }).then(res => {
        if (res.really) {
          this.teacherfrom = res.data
          for (let i = 0; i < this.teacherfrom.length; i++) {
            this.optionsadd.push({
              valueAdd: this.teacherfrom[i].teacherId,
              labelAdd: this.teacherfrom[i].teacherName
            })
          }
        }
      })
    },
    load () {
      this.request.get('class/classByMaster', {
        params: {
          masterId: localStorage.getItem("masterId"),
        }
      }).then(res => {
        if (res.really) {
          this.classfrom = res.data
        }
      })
    },
    handleAdd () {
      this.addWindows = true;
      this.from = {}
    },
    add () {
      this.from.classMasterid = localStorage.getItem("masterId")
      if (this.from.className === '' || this.from.className === null || this.from.className === undefined || this.from.classTeacherid === '' || this.from.classTeacherid === null || this.from.classTeacherid === undefined) {
        this.$message.error('请填写完整信息！')
        return
      }
      this.request.post('/class/add', this.from).then(res => {
        if (res.really) {
          this.$message.success('添加成功！')
          this.addWindows = false
          this.load()
        } else {
          this.$message.error('添加失败！')
        }
      })
    },
    tiaozhuan (classId) {
      localStorage.removeItem('classId')
      localStorage.setItem('classId',classId)
      this.$router.push('/master/classstudent')
    }
  }
}
</script>

<style scoped>
.class-management-container {
  padding: 0 16px 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.breadcrumb {
  padding: 16px 0;
}

.action-bar {
  padding: 10px 0;
  margin-bottom: 24px;
  display: flex;
  justify-content: flex-end;
}

.add-button {
  margin-left: 0 !important;
}

.classes-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 16px;
  width: 100%;
}

.class-card {
  height: 200px;
  background-color: beige;
  text-align: center;
  border-radius: 12px;
  color: #333;
  font-size: 1.5rem;
  font-family: "华文彩云", sans-serif;
  font-weight: bolder;
  text-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  cursor: pointer;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.class-card:hover {
  background-color: bisque;
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
  transform: translateY(-4px);
}

.class-name {
  padding: 16px;
  word-break: break-word;
}

/* 平板设备响应式 */
@media screen and (max-width: 1024px) {
  .classes-container {
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  }

  .class-card {
    height: 180px;
    font-size: 1.3rem;
  }
}

/* 手机设备响应式 */
@media screen and (max-width: 768px) {
  .class-management-container {
    padding: 0 12px 16px;
  }

  .classes-container {
    grid-template-columns: 1fr;
    gap: 12px;
  }

  .class-card {
    height: 140px;
    font-size: 1.2rem;
    border-radius: 8px;
  }

  .action-bar {
    margin-bottom: 20px;
  }
}

/* 小屏手机响应式 */
@media screen and (max-width: 480px) {
  .class-card {
    height: 120px;
    font-size: 1.1rem;
  }

  .breadcrumb {
    font-size: 14px;
  }
}
</style>
