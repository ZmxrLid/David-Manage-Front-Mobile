<template>
  <div class="delete-record-container">
    <el-breadcrumb separator="/">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>消课记录</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 桌面端表格视图 -->
    <div class="table-container" v-if="!isMobile">
      <el-table :data="tableData" border stripe :header-cell-class-name="'headerBG'">
        <el-table-column prop="taxesTime" label="申请时间" min-width="100" width="150"></el-table-column>
        <el-table-column prop="taxesDatetime" label="上课日期" min-width="100" width="150" :formatter="formatTime"></el-table-column>
        <el-table-column prop="taxesRemark" label="申请课时段" width="100"></el-table-column>
        <el-table-column prop="taxesTeachername" label="申请老师" min-width="100" width="100"></el-table-column>
        <el-table-column prop="taxesClassname" label="申请班级" width="100"></el-table-column>
        <el-table-column prop="taxesStunamelist" label="学生名字" max-width="500">
          <template slot-scope="scope">
            <div style="display: flex; align-items: center;">
              <div
                :style="{
                  overflow: scope.row.showFullText ? 'visible' : 'hidden',
                  textOverflow: scope.row.showFullText ? 'clip' : 'ellipsis',
                  whiteSpace: scope.row.showFullText ? 'normal' : 'nowrap',
                  flex: 1
                }"
              >
                {{ scope.row.taxesStunamelist }}
              </div>
              <el-button
                v-if="!scope.row.showFullText && isTextOverflow(scope.row.taxesStunamelist)"
                type="text"
                size="mini"
                @click="toggleText(scope.row)"
                style="margin-left: 5px;"
              >
                全部
              </el-button>
            </div>
          </template>
        </el-table-column>
        <el-table-column prop="taxesState" label="状态" width="100">
          <template slot-scope="scope">
            <span :style="getStateStyle(scope.row.taxesState)">
              {{ getStateText(scope.row.taxesState) }}
            </span>
          </template>
        </el-table-column>
        <el-table-column label="操作" width="168">
          <template slot-scope="scope">
            <div v-if="scope.row.taxesState === 0">
              <el-button type="primary" disabled>未批准</el-button>
            </div>
            <div v-else-if="scope.row.taxesState === 1">
              <el-button type="success" size="mini" disabled>已批准</el-button>
            </div>
            <div v-else-if="scope.row.taxesState === 2">
              <el-button type="warning" size="mini" @click="cancelReject(scope.row.taxesId)">再次提交</el-button>
            </div>
            <div v-else>
              <el-button type="primary" size="mini" disabled>处理中</el-button>
            </div>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- 移动端卡片视图 -->
    <div class="cards-container" v-else>
      <div class="record-card" v-for="item in tableData" :key="item.taxesId">
        <div class="card-header">
          <div class="class-info">
            <h3>{{ item.taxesClassname }}</h3>
            <span :style="getStateStyle(item.taxesState)" class="status-tag">
              {{ getStateText(item.taxesState) }}
            </span>
          </div>
          <div class="teacher-info">
            <span>{{ item.taxesTeachername }}</span>
            <span>{{ formatTime(null, null, item.taxesDatetime) }}</span>
          </div>
        </div>

        <div class="card-content">
          <div class="info-row">
            <span class="label">申请时间:</span>
            <span class="value">{{ item.taxesTime }}</span>
          </div>
          <div class="info-row">
            <span class="label">课时段:</span>
            <span class="value">{{ item.taxesRemark }}</span>
          </div>
          <div class="info-row">
            <span class="label">学生名单:</span>
            <div class="student-list">
              <div
                :class="['student-names', { expanded: item.showFullText }]"
              >
                {{ item.taxesStunamelist }}
              </div>
              <el-button
                v-if="!item.showFullText && isTextOverflow(item.taxesStunamelist)"
                type="text"
                size="mini"
                @click="toggleText(item)"
                class="show-more-btn"
              >
                全部
              </el-button>
            </div>
          </div>
        </div>

        <div class="card-actions">
          <div v-if="item.taxesState === 0">
            <el-button type="primary" disabled style="width: 100%">未批准</el-button>
          </div>
          <div v-else-if="item.taxesState === 1">
            <el-button type="success" disabled style="width: 100%">已批准</el-button>
          </div>
          <div v-else-if="item.taxesState === 2">
            <el-button type="warning" @click="cancelReject(item.taxesId)" style="width: 100%">再次提交</el-button>
          </div>
          <div v-else>
            <el-button type="primary" disabled style="width: 100%">处理中</el-button>
          </div>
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
  </div>
</template>

<script>
export default {
  name: 'DeleteRecord',
  data () {
    return {
      pageNum: 1,
      pageSize: 6,
      total: 0,
      tableData: [],
      xiuwindows: false,
      form: {},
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
    checkDevice() {
      this.isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) ||
        window.innerWidth <= 768;
    },
    load () {
      this.request.get('taxes/deletepageteacher', {
        params: {
          teacherId: localStorage.getItem('teacherId'),
          pageNum: this.pageNum,
          pageSize: this.pageSize
        }
      }).then(res => {
        if (res) {
          // 为每条记录添加showFullText属性
          this.tableData = res.records.map(item => ({
            ...item,
            showFullText: false
          }));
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
    cancelReject(taxesId){
      this.request.post('taxes/cancelrejectteacher?taxesId='+taxesId).then(res=>{
        if(res){
          this.$message.success('提交成功')
          this.load()
        }
      })
    },
    handleSizeChange(pageSize){
      this.pageSize = pageSize
      this.load()
    },
    handleCurrentChange(pageNum){
      this.pageNum = pageNum
      this.load()
    },
    // 切换文本显示状态
    toggleText(row) {
      row.showFullText = !row.showFullText;
    },
    // 简单判断文本是否溢出
    isTextOverflow(text) {
      return text && text.length > 20;
    },
    getStateText (state) {
      switch (state) {
        case 0:
          return '未批准'
        case 1:
          return '已批准'
        case 2:
          return '已驳回'
        default:
          return '未知状态'
      }
    },
    // 获取状态样式
    getStateStyle (state) {
      const baseStyle = 'font-weight: bold;'
      switch (state) {
        case 0:
          return baseStyle + 'color: #f56c6c;'   // 未批准 - 红色
        case 1:
          return baseStyle + 'color: #67c23a;'   // 已批准 - 绿色
        case 2:
          return baseStyle + 'color: #e6a23c;'   // 已驳回 - 橙色
        default:
          return baseStyle + 'color: #909399;'   // 默认 - 灰色
      }
    },
  }
}
</script>

<style scoped>
.delete-record-container {
  padding: 16px;
  max-width: 1200px;
  margin: 0 auto;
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

.record-card {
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

.class-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.class-info h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}

.status-tag {
  padding: 3px 8px;
  border-radius: 10px;
  font-size: 12px;
  font-weight: bold;
}

.teacher-info {
  display: flex;
  justify-content: space-between;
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

.student-list {
  flex: 1;
}

.student-names {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.student-names.expanded {
  white-space: normal;
  overflow: visible;
}

.show-more-btn {
  margin-top: 5px;
  padding: 0;
}

.card-actions {
  padding: 15px;
  border-top: 1px solid #ebeef5;
}

/* 平板设备适配 */
@media (max-width: 1024px) {
  .delete-record-container {
    padding: 12px;
  }
}

/* 手机设备适配 */
@media (max-width: 768px) {
  .delete-record-container {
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

  .class-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .class-info h3 {
    font-size: 16px;
  }

  .teacher-info {
    width: 100%;
  }
}

/* 小屏手机适配 */
@media (max-width: 480px) {
  .delete-record-container {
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
</style>
