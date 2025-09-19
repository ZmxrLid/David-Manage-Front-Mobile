<template>
  <div class="attendance-container">
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>考勤管理</el-breadcrumb-item>
    </el-breadcrumb>

    <el-row :gutter="15" class="filter-row">
      <el-col :xs="24" :sm="12" :md="8" :lg="6">
        <el-date-picker
          value-format="yyyy-MM"
          v-model="month"
          type="month"
          placeholder="选择月"
          style="width: 100%"
          class="date-picker"
        ></el-date-picker>
      </el-col>
      <el-col :xs="24" :sm="12" :md="4" :lg="3">
        <el-button type="primary" @click="load" style="width: 100%">查询</el-button>
      </el-col>
    </el-row>

    <div class="table-wrapper">
      <el-table
        :data="tableData"
        border
        stripe
        :header-cell-class-name="'headerBG'"
        style="width: 100%"
        v-if="!isMobile"
      >
        <el-table-column prop="kaoqinTeachername" label="老师姓名" min-width="100"></el-table-column>
        <el-table-column prop="kaoqinYing" label="应上天数" min-width="90"></el-table-column>
        <el-table-column prop="kaoqinDays" label="考勤天数" min-width="90"></el-table-column>
        <el-table-column prop="kaoqinQingjia" label="请假次数" min-width="90"></el-table-column>
        <el-table-column prop="kaoqinTentime" label="10分钟内" min-width="100" :show-overflow-tooltip="true">
          <template slot="header">
            <span>迟到早退<br>10分钟内次数</span>
          </template>
        </el-table-column>
        <el-table-column prop="kaoqinOnehours" label="1小时内" min-width="90" :show-overflow-tooltip="true">
          <template slot="header">
            <span>迟到早退<br>1小时内次数</span>
          </template>
        </el-table-column>
        <el-table-column prop="kaoqinTwohours" label="2小时内" min-width="90" :show-overflow-tooltip="true">
          <template slot="header">
            <span>迟到早退<br>2小时内次数</span>
          </template>
        </el-table-column>
        <el-table-column prop="kaoqinThreehours" label="3小时内" min-width="90" :show-overflow-tooltip="true">
          <template slot="header">
            <span>迟到早退<br>3小时内次数</span>
          </template>
        </el-table-column>
        <el-table-column prop="kaoqinBantian" label="请假半天次数" min-width="110"></el-table-column>
        <el-table-column prop="kaoqinTeachernum" label="底薪" min-width="80"></el-table-column>
        <el-table-column prop="kaoqinKaoqinnum" label="全勤奖" min-width="80"></el-table-column>
        <el-table-column prop="kaoqinNum" label="共计" min-width="80"></el-table-column>
        <el-table-column label="操作" min-width="168" fixed="right">
          <template slot-scope="scope">
            <el-button
              size="mini"
              type="warning"
              @click="userhandleEdit(scope.row)"
              :disabled="scope.row.kaoqinState === 1"
            >
              编辑<i class="el-icon-edit"></i>
            </el-button>
            <el-button
              size="mini"
              type="danger"
              @click="userdelzq(scope.row)"
              :disabled="scope.row.kaoqinState === 1"
            >
              保存
            </el-button>
          </template>
        </el-table-column>
      </el-table>

      <!-- 移动端卡片视图 -->
      <div v-else class="mobile-cards">
        <el-card v-for="(item, index) in tableData" :key="index" class="mobile-card">
          <div slot="header" class="clearfix">
            <span>{{ item.kaoqinTeachername }}</span>
            <el-tag :type="item.kaoqinState === 1 ? 'success' : 'warning'" size="mini" style="float: right">
              {{ item.kaoqinState === 1 ? '已确认' : '未确认' }}
            </el-tag>
          </div>
          <div class="card-content">
            <p>应上天数: {{ item.kaoqinYing }}</p>
            <p>考勤天数: {{ item.kaoqinDays }}</p>
            <p>请假次数: {{ item.kaoqinQingjia }}</p>
            <p>10分钟内迟到早退: {{ item.kaoqinTentime }}</p>
            <p>1小时内迟到早退: {{ item.kaoqinOnehours }}</p>
            <p>2小时内迟到早退: {{ item.kaoqinTwohours }}</p>
            <p>3小时内迟到早退: {{ item.kaoqinThreehours }}</p>
            <p>请假半天次数: {{ item.kaoqinBantian }}</p>
            <p>底薪: {{ item.kaoqinTeachernum }}</p>
            <p>全勤奖: {{ item.kaoqinKaoqinnum }}</p>
            <p>共计: {{ item.kaoqinNum }}</p>
          </div>
          <div class="card-actions">
            <el-button
              size="mini"
              type="warning"
              @click="userhandleEdit(item)"
              :disabled="item.kaoqinState === 1"
              style="margin-bottom: 10px; width: 100%"
            >
              编辑<i class="el-icon-edit"></i>
            </el-button>
            <el-button
              size="mini"
              type="danger"
              @click="userdelzq(item)"
              :disabled="item.kaoqinState === 1"
              style="width: 100%"
            >
              保存
            </el-button>
          </div>
        </el-card>
      </div>
    </div>

    <div style="padding: 10px 0">
      <el-pagination
        @size-change="handleSizeChange"
        @current-change="handleCurrentChange"
        :current-page="pageNum"
        :page-sizes="[6, 10, 15, 20]"
        :page-size="pageSize"
        layout="total, sizes, prev, pager, next, jumper"
        :total="total"
        :small="isMobile"
      ></el-pagination>
    </div>

    <!-- 修改弹窗 -->
    <el-dialog
      :title="'考勤信息 - ' + form.kaoqinTeachername"
      :visible.sync="dialogFormVisiblexiugai"
      :width="dialogWidth"
      top="5vh"
    >
      <el-form label-width="120px" size="big" :model="form">
        <el-form-item label="ID" style="display: none">
          <el-input v-model="form.kaoqinId" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="应上天数">
          <el-input v-model="form.kaoqinYing" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="考勤天数">
          <el-input v-model="form.kaoqinDays" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="请假次数">
          <el-input v-model="form.kaoqinQingjia" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="迟到早退10分钟内次数">
          <el-input v-model="form.kaoqinTentime" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="迟到早退1小时内次数">
          <el-input v-model="form.kaoqinOnehours" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="迟到早退2小时内次数">
          <el-input v-model="form.kaoqinTwohours" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="迟到早退3小时内次数">
          <el-input v-model="form.kaoqinThreehours" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="请假半天次数">
          <el-input v-model="form.kaoqinBantian" autocomplete="off"></el-input>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogFormVisiblexiugai = false">取 消</el-button>
        <el-button type="primary" @click="savexiugai">确 定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: "teachermaster",
  data(){
    return{
      tableData: [],
      total: 0,
      pageNum:1,
      pageSize:6,
      month:this.getCurrentMonth(),
      dialogFormVisiblexiugai: false,
      form:{},
      screenWidth: document.documentElement.clientWidth,
    }
  },
  computed: {
    isMobile() {
      return this.screenWidth < 768;
    },
    isTablet() {
      return this.screenWidth >= 768 && this.screenWidth < 992;
    },
    isDesktop() {
      return this.screenWidth >= 992;
    },
    dialogWidth() {
      if (this.isMobile) return '95%';
      if (this.isTablet) return '75%';
      return '50%';
    }
  },
  mounted() {
    window.addEventListener('resize', this.handleResize);
    this.handleResize();
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.handleResize);
  },
  created() {
    //请求分页查询数据
    this.load()
  },
  methods:{
    handleResize() {
      this.screenWidth = document.documentElement.clientWidth;
    },
    getCurrentMonth() {
      const now = new Date();
      const year = now.getFullYear();
      const month = String(now.getMonth() + 1).padStart(2, '0');
      return `${year}-${month}`;
    },
    load(){
      this.request.get('/kaoqin/pagemaster',{
        params:{
          pageNum:this.pageNum,
          pageSize:this.pageSize,
          masterId:localStorage.getItem("masterId"),
          date:this.month
        }
      }).then(res =>{
        console.log(res)
        this.tableData = res.records
        this.total = res.total
      })
    },
    //修改
    savexiugai(){
      this.request.post('/kaoqin/uploadmaster',this.form).then(res => {
        if(res.really){
          this.$message.success("保存成功")
          this.dialogFormVisiblexiugai = false
          this.load()
        }else{
          this.$message.error(res.data)
        }
      })
    },

    //编辑，传参
    userhandleEdit(row){
      this.form = JSON.parse(JSON.stringify(row))
      console.log(this.form)
      this.dialogFormVisiblexiugai = true
    },
    handleSizeChange(pageSize){//点击下方分页，请求查询
      this.pageSize = pageSize
      this.load()
    },
    handleCurrentChange(pageNum){//点击下方分页，请求查询
      this.pageNum = pageNum
      this.load()
    },
    userdelzq(row){
      this.request.post('/kaoqin/ctrls',row).then(res => {
        if(res.really){
          this.$message.success("保存成功")
          this.load()
        }else{
          this.$message.error(res.data)
        }
      })
    }
  }
}
</script>

<style scoped>
.attendance-container {
  padding: 15px;
  box-sizing: border-box;
}

.breadcrumb {
  margin-bottom: 20px;
}

.filter-row {
  margin-bottom: 20px;
}

.table-wrapper {
  overflow-x: auto;
  margin-bottom: 20px;
}

.mobile-cards {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.mobile-card {
  margin-bottom: 10px;
}

.card-content p {
  margin: 5px 0;
  font-size: 14px;
}

.card-actions {
  margin-top: 15px;
}

/* 响应式调整 */
@media screen and (max-width: 767px) {
  .attendance-container {
    padding: 10px;
  }

  .breadcrumb {
    font-size: 12px;
  }
}

@media screen and (min-width: 768px) and (max-width: 991px) {
  .attendance-container {
    padding: 15px;
  }
}

@media screen and (min-width: 992px) {
  .attendance-container {
    padding: 20px;
  }
}

/* 表格响应式样式 */
.headerBG {
  background-color: #f5f7fa !important;
}
</style>
