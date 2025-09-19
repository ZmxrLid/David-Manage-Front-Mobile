<template>
  <div class="delete-teacher">
    <el-breadcrumb separator="/">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>消课管理</el-breadcrumb-item>
    </el-breadcrumb>

    <div class="class-container">
      <div
        class="class-card"
        v-for="(item, index) in classfrom"
        :key="index"
        @click="tiao(item.classId)"
      >
        <span class="class-name">{{ item.className }}</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "DeleteTeacher",
  data () {
    return {
      classfrom: [],
    }
  },
  created () {
    if (localStorage.getItem("teacherId") == null) {
      this.$router.push('/login')
    }
    this.load()
  },
  methods: {
    load () {
      this.request.get('class/classByTeacher', {
        params: {
          teacherId: localStorage.getItem("teacherId"),
        }
      }).then(res => {
        if (res.really) {
          this.classfrom = res.data || []
        }
      }).catch(error => {
        console.error('加载班级数据失败:', error)
        this.$message.error('加载班级数据失败')
      })
    },
    tiao (classId) {
      localStorage.removeItem('classId')
      localStorage.setItem('classId', classId)
      this.$router.push('/teacher/deleteClass')
    }
  }
}
</script>

<style scoped>
.delete-teacher {
  padding: 20px;
}

.class-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.class-card {
  aspect-ratio: 1.5; /* 保持宽高比 */
  background-color: lightpink;
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
  font-size: 2.5rem;
  font-family: "华文彩云", Arial, sans-serif;
  font-weight: bolder;
  text-shadow: 0 8px 10px #cccccc;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  padding: 10px;
  text-align: center;
}

.class-card:hover {
  background-color: pink;
  transform: translateY(-5px);
  box-shadow: 8px 5px 15px rgba(0, 0, 0, 0.2);
}

/* 平板样式 */
@media (max-width: 1024px) {
  .delete-teacher {
    padding: 15px;
  }

  .class-container {
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 15px;
    margin-top: 15px;
  }

  .class-card {
    font-size: 2rem;
  }
}

/* 手机样式 */
@media (max-width: 768px) {
  .delete-teacher {
    padding: 10px;
  }

  .class-container {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    gap: 12px;
    margin-top: 10px;
  }

  .class-card {
    font-size: 1.5rem;
    border-radius: 15px;
  }
}

/* 小屏手机样式 */
@media (max-width: 480px) {
  .delete-teacher {
    padding: 8px;
  }

  .class-container {
    grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
    gap: 10px;
  }

  .class-card {
    font-size: 1.3rem;
    border-radius: 12px;
  }
}

/* 超小屏手机样式 */
@media (max-width: 360px) {
  .class-container {
    grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
    gap: 8px;
  }

  .class-card {
    font-size: 1.2rem;
  }
}
</style>
