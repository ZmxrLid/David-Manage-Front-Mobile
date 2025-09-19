<template>
  <div class="container">
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>消课管理</el-breadcrumb-item>
    </el-breadcrumb>

    <div class="spacer"></div>

    <div class="classes-grid">
      <div
        class="class-card"
        v-for="(item, index) in this.classfrom"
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
  name: "ClasseMaster",
  data () {
    return {
      classfrom: [],
    }
  },
  created () {
    if (localStorage.getItem("masterId") == null) {
      this.$router.push('/login')
    }
    this.load()
  },
  methods: {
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
    tiao (classId) {
      localStorage.removeItem('classId')
      localStorage.setItem('classId', classId)
      this.$router.push('/master/deleteClass')
    }
  }
}
</script>

<style scoped>
.container {
  padding: 16px;
  max-width: 1200px;
  margin: 0 auto;
}

.breadcrumb {
  padding: 0 8px;
}

.spacer {
  height: 40px;
}

.classes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
  padding: 0 8px;
}

.class-card {
  background-color: lightpink;
  text-align: center;
  border-radius: 20px;
  color: #ffffff;
  font-family: "华文彩云", sans-serif;
  font-weight: bolder;
  text-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 180px;
  transition: all 0.3s ease;
  aspect-ratio: 4/3;
  cursor: pointer;
  padding: 16px;
  box-sizing: border-box;
}

.class-name {
  font-size: 2rem;
  line-height: 1.2;
  word-break: break-word;
}

.class-card:hover {
  background-color: pink;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
  transform: translateY(-4px);
}

/* 平板设备适配 */
@media (max-width: 1024px) {
  .classes-grid {
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 16px;
  }

  .class-card {
    min-height: 160px;
    border-radius: 16px;
  }

  .class-name {
    font-size: 1.8rem;
  }

  .spacer {
    height: 32px;
  }
}

/* 手机设备适配 */
@media (max-width: 768px) {
  .container {
    padding: 12px;
  }

  .classes-grid {
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 12px;
  }

  .class-card {
    min-height: 120px;
    border-radius: 12px;
  }

  .class-name {
    font-size: 1.4rem;
  }

  .spacer {
    height: 24px;
  }
}

/* 小屏手机适配 */
@media (max-width: 480px) {
  .classes-grid {
    grid-template-columns: 1fr;
    gap: 12px;
  }

  .class-card {
    min-height: 100px;
    border-radius: 10px;
  }

  .class-name {
    font-size: 1.2rem;
  }

  .spacer {
    height: 20px;
  }

  .breadcrumb {
    font-size: 0.9rem;
  }
}
</style>
