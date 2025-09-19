<template>
  <div class="mobile-login-container">
    <div class="login-card">
      <div class="card-header">
        <h1 class="welcome-title">欢迎登录</h1>
        <p class="subtitle">请选择您的身份</p>
      </div>

      <div class="switch-container">
        <div class="switch-toggle" :class="{ 'principal': !isTeacher }" @click="toggleLoginType">
          <div class="toggle-handle"></div>
          <span class="toggle-option teacher" :class="{ 'active': isTeacher }">教师</span>
          <span class="toggle-option principal" :class="{ 'active': !isTeacher }">校长</span>
        </div>
      </div>

      <div class="form-container">
        <transition name="slide" mode="out-in">
          <div v-if="isTeacher" key="teacher" class="login-form">
            <div class="input-group">
              <input
                type="text"
                placeholder="教师用户名"
                v-model="teacher.teacherName"
                class="login-input"
              >
              <input
                type="password"
                placeholder="密码"
                v-model="teacher.teacherPassword"
                class="login-input"
              >
            </div>
            <button @click="teacherLogin" class="login-button">教师登录</button>
          </div>

          <div v-else key="master" class="login-form">
            <div class="input-group">
              <input
                type="text"
                placeholder="校长用户名"
                v-model="master.masterName"
                class="login-input"
              >
              <input
                type="password"
                placeholder="密码"
                v-model="master.masterPassword"
                class="login-input"
              >
            </div>
            <button @click="masterLog" class="login-button">校长登录</button>
          </div>
        </transition>
      </div>

      <div class="animation-elements">
        <div class="bubble" v-for="i in 5" :key="i"></div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MobileLogin',
  data() {
    return {
      isTeacher: true,
      teacher: {
        teacherName: '',
        teacherPassword: ''
      },
      master: {
        masterName: '',
        masterPassword: ''
      }
    }
  },
  mounted() {
    this.checkLoggedIn();
  },
  methods: {
    checkLoggedIn() {
      if (JSON.parse(localStorage.getItem('teacherName')) != null && JSON.parse(localStorage.getItem('userLv')) === 0) {
        this.$router.push({ path: '/teacher' })
      } else if (JSON.parse(localStorage.getItem('masterName')) != null && JSON.parse(localStorage.getItem('userLv')) === 1) {
        this.$router.push({ path: '/master' })
      }
    },
    toggleLoginType() {
      this.isTeacher = !this.isTeacher;
    },
    teacherLogin() {
      // 教师登录逻辑保持不变
      localStorage.removeItem('teacherName')
      localStorage.removeItem('userLv')
      localStorage.removeItem('teacherId')
      if (this.teacher.teacherName == null) {
        this.$message.error('用户名为空')
      } else if (this.teacher.teacherPassword == null) {
        this.$message.error('密码为空')
      } else {
        this.login()
      }
    },
    login () {
      this.request.post('/teacher/login', this.teacher).then(res => {
        if (res.really) {
          console.log(res)
          if (res.data.teacherState === 0) {
            this.$message.error('您的账号已被封禁')
          } else {
            this.$message.success('登录成功')
            localStorage.setItem('teacherName', JSON.stringify(res.data.teacherName))
            localStorage.setItem('userLv', JSON.stringify(0))
            localStorage.setItem('teacherId', JSON.stringify(res.data.teacherId))
            this.$router.push('/teacher')
          }
        } else {
          this.$message.error('用户名或密码错误')
        }
      })
    },
    masterLog () {
      // 校长登录逻辑保持不变
      localStorage.removeItem('masterName')
      localStorage.removeItem('userLv')
      localStorage.removeItem('masterId')
      if (this.master.masterName == null) {
        this.$message.error('用户名为空')
      } else if (this.master.masterPassword == null) {
        this.$message.error('密码为空')
      } else {
        this.masterLogin()
      }
    },
    masterLogin () {
      this.request.post('/master/login', this.master).then(res => {
        console.log(res)
        if (res.really) {
          if (res.data.masterState === 0) {
            this.$message.error('您的账号已被封禁')
          } else {
            this.$message.success('登录成功')
            localStorage.setItem('masterName', JSON.stringify(res.data.masterName))
            localStorage.setItem('userLv', JSON.stringify(1))
            localStorage.setItem('masterId', JSON.stringify(res.data.masterId))
            this.$router.push('/master')
          }
        } else {
          this.$message.error('用户名或密码错误')
        }
      })
    }
  }
}
</script>

<style scoped>
.mobile-login-container {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #E58998, #cccccc);
  padding: 20px;
  position: relative;
  overflow: hidden;
}

.login-card {
  width: 100%;
  max-width: 350px;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 20px;
  padding: 30px 20px;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
  backdrop-filter: blur(10px);
  position: relative;
  z-index: 10;
  overflow: hidden;
}

.card-header {
  text-align: center;
  margin-bottom: 30px;
}

.welcome-title {
  font-size: 24px;
  font-weight: 600;
  color: #333;
  margin-bottom: 8px;
}

.subtitle {
  font-size: 14px;
  color: #666;
}

.switch-container {
  display: flex;
  justify-content: center;
  margin-bottom: 30px;
}

.switch-toggle {
  width: 200px;
  height: 45px;
  background: #e0e0e0;
  border-radius: 30px;
  position: relative;
  cursor: pointer;
  display: flex;
  align-items: center;
  padding: 0 10px;
  box-shadow: inset 0 2px 5px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.switch-toggle.principal {
  background: #f0d6d6;
}

.toggle-handle {
  position: absolute;
  width: 90px;
  height: 35px;
  background: linear-gradient(to right, #E58998, #d47a87);
  border-radius: 30px;
  transition: all 0.3s cubic-bezier(0.68, -0.55, 0.265, 1.55);
  left: 5px;
  z-index: 1;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
}

.switch-toggle.principal .toggle-handle {
  left: calc(100% - 95px);
  background: linear-gradient(to right, #cccccc, #bbbbbb);
}

.toggle-option {
  flex: 1;
  text-align: center;
  z-index: 2;
  font-size: 14px;
  font-weight: 500;
  transition: color 0.3s ease;
  user-select: none;
}

.toggle-option.teacher {
  color: #333;
}

.toggle-option.principal {
  color: #333;
}

.toggle-option.active {
  color: white;
}

.form-container {
  margin-bottom: 20px;
}

.login-form {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.input-group {
  width: 100%;
  margin-bottom: 20px;
}

.login-input {
  width: 100%;
  height: 50px;
  margin-bottom: 15px;
  padding: 0 20px;
  border: none;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 30px;
  font-size: 16px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
  outline: none;
  transition: all 0.3s ease;
}

.login-input:focus {
  box-shadow: 0 4px 15px rgba(229, 137, 152, 0.3);
  background: white;
}

.login-button {
  width: 100%;
  height: 50px;
  border: none;
  border-radius: 30px;
  background: linear-gradient(to right, #E58998, #cccccc);
  color: white;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 5px 15px rgba(229, 137, 152, 0.4);
  transition: all 0.3s ease;
}

.login-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(229, 137, 152, 0.6);
}

.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}

.slide-enter-from {
  transform: translateX(20px);
  opacity: 0;
}

.slide-leave-to {
  transform: translateX(-20px);
  opacity: 0;
}

.animation-elements {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

.bubble {
  position: absolute;
  border-radius: 50%;
  background: rgba(229, 137, 152, 0.2);
  animation: float 8s infinite ease-in-out;
}

.bubble:nth-child(1) {
  width: 30px;
  height: 30px;
  top: 10%;
  left: 15%;
  animation-delay: 0s;
}

.bubble:nth-child(2) {
  width: 20px;
  height: 20px;
  top: 20%;
  right: 20%;
  animation-delay: 1s;
}

.bubble:nth-child(3) {
  width: 25px;
  height: 25px;
  bottom: 30%;
  left: 20%;
  animation-delay: 2s;
}

.bubble:nth-child(4) {
  width: 15px;
  height: 15px;
  bottom: 20%;
  right: 25%;
  animation-delay: 3s;
}

.bubble:nth-child(5) {
  width: 35px;
  height: 35px;
  top: 40%;
  right: 10%;
  animation-delay: 4s;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0) translateX(0);
  }
  25% {
    transform: translateY(-20px) translateX(10px);
  }
  50% {
    transform: translateY(-40px) translateX(-10px);
  }
  75% {
    transform: translateY(-20px) translateX(-5px);
  }
}

@media (max-width: 400px) {
  .login-card {
    padding: 20px 15px;
  }

  .welcome-title {
    font-size: 22px;
  }

  .switch-toggle {
    width: 180px;
    height: 40px;
  }

  .toggle-handle {
    width: 80px;
    height: 32px;
  }
}
</style>
