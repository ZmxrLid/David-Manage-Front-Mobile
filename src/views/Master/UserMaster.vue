<template>
  <div class="main">
    <el-breadcrumb separator="/">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>账号管理</el-breadcrumb-item>
    </el-breadcrumb>

    <div class="user-info-container">
      <div class="user-card">
        <div class="user-header">
          <h2>账号信息</h2>
        </div>
        <div class="user-content">
          <div class="info-item">
            <span class="label">用户名:</span>
            <span class="value">{{ masterName }}</span>
          </div>
        </div>
        <div class="user-actions">
          <el-button
            type="primary"
            @click="dialog = true"
            icon="el-icon-edit"
            class="edit-btn"
          >
            修改信息
          </el-button>
        </div>
      </div>
    </div>

    <el-drawer
      title="请修改信息!"
      :before-close="handleClose"
      :visible.sync="dialog"
      direction="rtl"
      custom-class="demo-drawer"
      ref="drawer"
      :size="isMobile ? '90%' : '30%'"
    >
      <div class="demo-drawer__content">
        <el-form :model="masterForm" label-position="top">
          <el-form-item label="用户名">
            <el-input
              v-model="masterForm.masterName"
              autocomplete="off"
              placeholder="请输入用户名"
            ></el-input>
          </el-form-item>
          <el-form-item label="新密码">
            <el-input
              v-model="masterForm.masterPassword"
              type="password"
              autocomplete="off"
              placeholder="请输入新密码"
            ></el-input>
          </el-form-item>
          <el-form-item label="确认密码">
            <el-input
              v-model="masterGenPassword"
              type="password"
              autocomplete="off"
              placeholder="请再次输入新密码"
            ></el-input>
          </el-form-item>
        </el-form>
        <div class="demo-drawer__footer">
          <el-button @click="cancelForm()" class="cancel-btn">取 消</el-button>
          <el-button type="primary" @click="closeDrawer()" class="confirm-btn">确 定</el-button>
        </div>
      </div>
    </el-drawer>
  </div>
</template>

<script>
export default {
  name: "UserMaster",
  data () {
    return {
      masterName: "",
      masterPassword: "",
      masterTime: "",
      masterState: "",
      masterId: "",
      masterForm: {
        masterName: "",
        masterPassword: "",
        masterId: ""
      },
      masterGenPassword: "",
      dialog: false,
      formLabelWidth: '80px',
      isMobile: false
    }
  },
  mounted () {
    this.checkDevice();
    this.kaishi()
  },
  methods: {
    checkDevice() {
      this.isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) ||
        window.innerWidth <= 768;
    },
    kaishi () {
      this.request.get('/master/get?masterId=' + localStorage.getItem("masterId")).then(res => {
        if (res.really == true) {
          this.masterName = res.data.masterName
          this.masterPassword = res.data.masterPassword
          this.masterId = res.data.masterId
          // 初始化表单数据
          this.masterForm.masterName = res.data.masterName
        }
      })
    },
    handleClose(done) {
      this.$confirm('确认关闭？')
        .then(_ => {
          done();
        })
        .catch(_ => {});
    },
    cancelForm () {
      this.dialog = false;
      // 重置表单数据
      this.masterForm.masterPassword = "";
      this.masterGenPassword = "";
    },
    closeDrawer () {
      if (this.masterForm.masterPassword == "") {
        this.$message({
          type: 'error',
          message: '密码不能为空'
        })
      } else if (this.masterForm.masterPassword != this.masterGenPassword) {
        this.$message({
          type: 'error',
          message: '两次密码不一致'
        })
      } else {
        this.masterForm.masterId = this.masterId
        this.request.post('/master/update', this.masterForm).then(res => {
          if (res.really == true) {
            this.$message({
              type: 'success',
              message: '修改成功'
            })
            this.kaishi()
          } else {
            this.$message({
              type: 'error',
              message: res.msg
            })
          }
        })
      }
      this.dialog = false;
    }
  }
}
</script>

<style scoped>
.main {
  padding: 16px;
  max-width: 1200px;
  margin: 0 auto;
}

.user-info-container {
  display: flex;
  justify-content: center;
  margin-top: 40px;
}

.user-card {
  width: 100%;
  max-width: 500px;
  border: 1px solid #ebeef5;
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  background-color: #fff;
  overflow: hidden;
}

.user-header {
  padding: 20px;
  background-color: #f5f7fa;
  border-bottom: 1px solid #ebeef5;
  text-align: center;
}

.user-header h2 {
  margin: 0;
  font-size: 20px;
  font-weight: 600;
  color: #303133;
}

.user-content {
  padding: 30px 20px;
}

.info-item {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
}

.info-item:last-child {
  margin-bottom: 0;
}

.label {
  width: 100px;
  font-weight: 500;
  color: #606266;
  flex-shrink: 0;
}

.value {
  flex: 1;
  color: #303133;
  font-size: 16px;
}

.user-actions {
  padding: 20px;
  border-top: 1px solid #ebeef5;
  text-align: center;
}

.edit-btn {
  width: 100%;
  max-width: 200px;
  padding: 12px 20px;
}

/* 抽屉样式 */
.demo-drawer__content {
  padding: 20px;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.demo-drawer__footer {
  margin-top: auto;
  display: flex;
  gap: 10px;
}

.cancel-btn, .confirm-btn {
  flex: 1;
  padding: 12px;
}

/* 移动端适配 */
@media (max-width: 768px) {
  .main {
    padding: 12px;
  }

  .user-info-container {
    margin-top: 20px;
  }

  .user-card {
    max-width: 100%;
  }

  .user-header h2 {
    font-size: 18px;
  }

  .user-content {
    padding: 20px 15px;
  }

  .info-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 5px;
    margin-bottom: 25px;
  }

  .label {
    width: auto;
    font-size: 14px;
  }

  .value {
    font-size: 16px;
    font-weight: 500;
  }

  .edit-btn {
    max-width: 100%;
  }

  .demo-drawer__content {
    padding: 15px;
  }

  .demo-drawer__footer {
    flex-direction: column;
  }

  .cancel-btn, .confirm-btn {
    width: 100%;
  }
}

@media (max-width: 480px) {
  .main {
    padding: 8px;
  }

  .user-header {
    padding: 15px;
  }

  .user-header h2 {
    font-size: 16px;
  }

  .user-content {
    padding: 15px 12px;
  }

  .info-item {
    margin-bottom: 20px;
  }

  .label, .value {
    font-size: 14px;
  }

  .el-form-item__label {
    font-size: 14px;
  }

  .el-input__inner {
    font-size: 14px;
  }
}
</style>
