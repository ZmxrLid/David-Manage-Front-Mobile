<template>
  <div class="aside-container" :class="{ 'mobile': isMobile, 'collapsed': isCollapse }">
    <el-menu
      :default-openeds="defaultOpeneds"      style="height: 100%; overflow-x: hidden"
      background-color="#e58998"
      text-color="#fff"
      active-text-color="#837881"
      :collapse-transition="false"
      :collapse="isCollapse"
      router
      :unique-opened="isMobile"
    >
      <div style="height: 60px; line-height: 60px; text-align: center" class="logo-container">
        <!-- 完整 Logo - 在 PC 端展开或移动端展开时显示 -->
        <img
          class="logo-full"
          src="../assets/Logo.png"
          :style="{ height: logoHeight }"
          v-show="logo && !isCollapse && (!isMobile || (isMobile && !isCollapse))"
        >
        <!-- 折叠 Logo - 在 PC 端折叠时显示 -->
        <img
          class="logo-collapsed"
          src="../assets/Logo-s.png"
          :style="{ height: logoHeight }"
          v-show="(logo_s || (isCollapse && !isMobile))"
        >
        <!-- 移动端 Logo - 在移动端时显示 -->
        <img
          class="logo-mobile"
          src="../assets/Logo-s.png"          style="height: 40px"
          v-show="isMobile && isCollapse"
        >
      </div>

      <el-submenu index="1">
        <template slot="title">
          <i class="el-icon-s-promotion"></i>
          <span slot="title" v-show="!isCollapse || !isMobile">消课管理</span>
        </template>
        <el-menu-item-group>
          <el-menu-item index="/master/deleteall">全部消课</el-menu-item>
        </el-menu-item-group>
        <el-menu-item-group>
          <el-menu-item index="/master/delete">班级分类</el-menu-item>
        </el-menu-item-group>
      </el-submenu>

      <el-submenu index="2">
        <template slot="title">
          <i class="el-icon-user-solid"></i>
          <span slot="title" v-show="!isCollapse || !isMobile">人员管理</span>
        </template>
        <el-menu-item-group>
          <el-menu-item index="/master/student">学生管理</el-menu-item>
        </el-menu-item-group>
        <el-menu-item-group>
          <el-menu-item index="/master/teacher">老师管理</el-menu-item>
        </el-menu-item-group>
      </el-submenu>

      <el-submenu index="5">
        <template slot="title">
          <i class="el-icon-s-finance"></i>
          <span slot="title" v-show="!isCollapse || !isMobile">缴费记录</span>
        </template>
        <el-menu-item-group>
          <el-menu-item index="/master/finance">缴费记录</el-menu-item>
        </el-menu-item-group>
      </el-submenu>

      <el-submenu index="10">
        <template slot="title">
          <i class="el-icon-s-data"></i>
          <span slot="title" v-show="!isCollapse || !isMobile">资金管理</span>
        </template>
        <el-menu-item-group>
          <el-menu-item index="/master/kaoqin">考勤记录</el-menu-item>
        </el-menu-item-group>
        <el-menu-item-group>
          <el-menu-item index="/master/jixiaoremake">绩效详情</el-menu-item>
        </el-menu-item-group>
        <el-menu-item-group>
          <el-menu-item index="/master/othercoll">其他工资</el-menu-item>
        </el-menu-item-group>
        <el-menu-item-group>
          <el-menu-item index="/master/salary">老师工资</el-menu-item>
        </el-menu-item-group>
        <el-menu-item-group>
          <el-menu-item index="/master/shouzhi">收支情况</el-menu-item>
        </el-menu-item-group>
      </el-submenu>

      <el-submenu index="6">
        <template slot="title">
          <i class="el-icon-s-management"></i>
          <span slot="title" v-show="!isCollapse || !isMobile">课堂管理</span>
        </template>
        <el-menu-item-group>
          <el-menu-item index="/master/class">课堂管理</el-menu-item>
        </el-menu-item-group>
      </el-submenu>

      <el-submenu index="8">
        <template slot="title">
          <i class="el-icon-phone"></i>
          <span slot="title" v-show="!isCollapse || !isMobile">邀约记录</span>
        </template>
        <el-menu-item-group>
          <el-menu-item index="/master/latent">邀约记录</el-menu-item>
        </el-menu-item-group>
      </el-submenu>

      <el-submenu index="7">
        <template slot="title">
          <i class="el-icon-s-tools"></i>
          <span slot="title" v-show="!isCollapse || !isMobile">账号管理</span>
        </template>
        <el-menu-item-group>
          <el-menu-item index="/master/user">账号管理</el-menu-item>
        </el-menu-item-group>
      </el-submenu>
    </el-menu>
  </div>
</template>

<script>
export default {
  name: 'AsideMaster',
  props: {
    isCollapse: {
      type: Boolean,
      default: false
    },
    logo: {
      type: Boolean,
      default: true
    },
    logo_s: {
      type: Boolean,
      default: false
    }
  },
  data() {
    return {
      isMobile: false,
      windowWidth: 0
    }
  },
  computed: {
    logoHeight() {
      return this.isMobile ? '40px' : '60px';
    },
    defaultOpeneds() {
      // 移动端默认不展开菜单，PC端默认展开
      return this.isMobile ? [] : ['1', '2', '5', '10', '6', '8', '7'];
    }
  },
  mounted() {
    this.checkDevice();
    window.addEventListener('resize', this.checkDevice);
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.checkDevice);
  },
  methods: {
    checkDevice() {
      this.windowWidth = window.innerWidth;
      this.isMobile = this.windowWidth < 768;

      // 在移动端自动折叠侧边栏
      if (this.isMobile && !this.isCollapse) {
        this.$emit('update:isCollapse', true);
      }
    }
  }
}
</script>

<style scoped>
.aside-container {
  height: 100%;
  transition: width 0.3s ease;
}

.aside-container.mobile {
  height: 100%;
}

.aside-container.collapsed .logo-full,
.aside-container.collapsed .logo-mobile {
  display: none;
}

.logo-container {
  transition: height 0.3s ease;
}

/* 移动端特殊样式 */
.aside-container.mobile ::v-deep .el-menu {
  width: 100%;
}

.aside-container.mobile ::v-deep .el-submenu .el-submenu__title {
  font-size: 14px;
  padding-left: 20px !important;
}

.aside-container.mobile ::v-deep .el-menu-item {
  font-size: 13px;
  padding-left: 40px !important;
  height: 40px;
  line-height: 40px;
}

.aside-container.mobile ::v-deep .el-submenu .el-submenu__icon-arrow {
  right: 10px;
}

/* 折叠状态下的样式 */
.aside-container.collapsed ::v-deep .el-submenu .el-submenu__title span {
  display: none;
}

.aside-container.collapsed ::v-deep .el-submenu .el-submenu__title {
  padding-left: 20px !important;
}

/* 图标居中 */
.aside-container.collapsed ::v-deep .el-submenu .el-submenu__title i {
  margin-right: 0;
}

/* PC端样式优化 */
.aside-container:not(.mobile) ::v-deep .el-submenu .el-submenu__title {
  font-size: 14px;
}

.aside-container:not(.mobile) ::v-deep .el-menu-item {
  font-size: 14px;
}

/* 响应式调整 */
@media (max-width: 1024px) {
  .aside-container:not(.mobile) ::v-deep .el-submenu .el-submenu__title {
    font-size: 13px;
    padding-left: 20px !important;
  }

  .aside-container:not(.mobile) ::v-deep .el-menu-item {
    font-size: 13px;
    padding-left: 40px !important;
  }
}

@media (max-width: 768px) {
  .aside-container {
    position: fixed;
    top: 0;
    left: 0;
    z-index: 1000;
    box-shadow: 2px 0 8px rgba(0, 0, 0, 0.15);
  }

  .aside-container ::v-deep .el-menu {
    min-height: 100vh;
  }
}
</style>
