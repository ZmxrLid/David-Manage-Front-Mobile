<template>
  <div class="finance-container">
    <el-breadcrumb separator="/">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item>消课记录</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 桌面端表格视图 -->
    <div class="table-container" v-if="!isMobile">
      <el-table :data="tableData" border stripe :header-cell-class-name="'headerBG'">
        <el-table-column prop="collTime" label="缴费时间" min-width="100" width="150" :formatter="formatTime">
        </el-table-column>
        <el-table-column prop="collStuname" label="缴费学生">
        </el-table-column>
        <el-table-column prop="collCollname" label="收费人">
        </el-table-column>
        <el-table-column prop="collNum" label="收款金额" width="100">
        </el-table-column>
        <el-table-column prop="collShijinum" label="绩效金额">
        </el-table-column>
        <el-table-column prop="collClassname" label="为缴班级">
        </el-table-column>
        <el-table-column prop="collFromname" label="缴费人">
        </el-table-column>
        <el-table-column prop="collHours" label="增加课时">
        </el-table-column>
        <el-table-column prop="collState" label="状态">
          <template slot-scope="scope">
            <span :style="getStateStyle(scope.row.collState)">
              {{ getStateText(scope.row.collState) }}
            </span>
          </template>
        </el-table-column>
        <el-table-column label="操作" width="168">
          <template slot-scope="scope">
            <div v-if="scope.row.collState === 0">
              <el-button type="primary" disabled>未批准</el-button>
            </div>
            <div v-else-if="scope.row.collState === 1">
              <el-button type="success" size="mini" disabled>已批准</el-button>
            </div>
            <div v-else-if="scope.row.collState === 2">
              <el-button type="warning" size="mini" @click="cancelReject(scope.row.collId)">再次提交</el-button>
            </div>
            <div v-else>
              <el-button type="primary" size="mini" disabled>批准</el-button>
            </div>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- 移动端卡片视图 -->
    <div class="cards-container" v-else>
      <div class="finance-card" v-for="item in tableData" :key="item.collId">
        <div class="card-header">
          <div class="student-info">
            <h3>{{ item.collStuname }}</h3>
            <span :style="getStateStyle(item.collState)" class="status-tag">
              {{ getStateText(item.collState) }}
            </span>
          </div>
          <div class="payment-time">
            {{ formatTime(null, null, item.collTime) }}
          </div>
        </div>

        <div class="card-content">
          <div class="info-row">
            <span class="label">收款金额:</span>
            <span class="value">{{ item.collNum }}</span>
          </div>
          <div class="info-row">
            <span class="label">增加课时:</span>
            <span class="value">{{ item.collHours }}</span>
          </div>
          <div class="info-row">
            <span class="label">缴费人:</span>
            <span class="value">{{ item.collFromname }}</span>
          </div>
          <div class="info-row">
            <span class="label">收费人:</span>
            <span class="value">{{ item.collCollname }}</span>
          </div>
          <div class="info-row">
            <span class="label">缴费班级:</span>
            <span class="value">{{ item.collClassname }}</span>
          </div>
        </div>

        <div class="card-actions">
          <div v-if="item.collState === 0">
            <el-button type="primary" disabled style="width: 100%">未批准</el-button>
          </div>
          <div v-else-if="item.collState === 1">
            <el-button type="success" disabled style="width: 100%">已批准</el-button>
          </div>
          <div v-else-if="item.collState === 2">
            <el-button type="warning" @click="cancelReject(item.collId)" style="width: 100%">再次提交</el-button>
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
  name: 'FinanceTeacher',
  data () {
    return {
      pageNum: 1,
      pageSize: 6,
      total: 0,
      tableData: [],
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
    checkDevice () {
      this.isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) ||
        window.innerWidth <= 768;
    },
    load () {
      this.request.get('coll/collpageteacher', {
        params: {
          teacherId: localStorage.getItem('teacherId'),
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
    cancelReject (collId) {
      this.request.post('coll/cancelrejectteacher?collId=' + collId).then(res => {
        if (res) {
          this.$message.success('提交成功')
          this.load()
        }
      })
    },
    handleSizeChange (pageSize) {
      this.pageSize = pageSize
      this.load()
    },
    handleCurrentChange (pageNum) {
      this.pageNum = pageNum
      this.load()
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
.finance-container {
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

.finance-card {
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

.student-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.student-info h3 {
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

.payment-time {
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

.card-actions {
  padding: 15px;
  border-top: 1px solid #ebeef5;
}

/* 平板设备适配 */
@media (max-width: 1024px) {
  .finance-container {
    padding: 12px;
  }
}

/* 手机设备适配 */
@media (max-width: 768px) {
  .finance-container {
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

  .student-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .student-info h3 {
    font-size: 16px;
  }
}

/* 小屏手机适配 */
@media (max-width: 480px) {
  .finance-container {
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
