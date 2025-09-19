<template>
  <div class="tax-management-container">
    <!-- 面包屑导航 -->
    <el-breadcrumb separator="/" class="breadcrumb">
      <el-breadcrumb-item>首页</el-breadcrumb-item>
      <el-breadcrumb-item :to="{ path: '/master/delete' }">消课管理</el-breadcrumb-item>
      <el-breadcrumb-item>{{ className }}</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 主要内容表格 (桌面端) -->
    <div class="table-container" v-if="screenWidth > 768">
      <el-table :data="tableData" border stripe :header-cell-class-name="'headerBG'">
        <el-table-column prop="taxesTime" label="申请时间" min-width="120">
        </el-table-column>
        <el-table-column prop="taxesDatetime" label="上课日期" min-width="120" :formatter="formatTime">
        </el-table-column>
        <el-table-column prop="taxesRemark" label="申请课时段" min-width="100">
        </el-table-column>
        <el-table-column prop="taxesTeachername" label="申请老师" min-width="100">
        </el-table-column>
        <el-table-column prop="taxesClassname" label="申请班级" min-width="100">
        </el-table-column>
        <el-table-column prop="taxesStunamelist" label="学生名字" min-width="150">
          <template slot-scope="scope">
            <div class="student-names-cell">
              <div
                :class="['student-names', { expanded: scope.row.showFullText }]"
              >
                {{ scope.row.taxesStunamelist }}
              </div>
              <el-button
                v-if="!scope.row.showFullText && isTextOverflow(scope.row.taxesStunamelist)"
                type="text"
                size="mini"
                @click="toggleText(scope.row)"
                class="show-more-btn"
              >
                全部
              </el-button>
            </div>
          </template>
        </el-table-column>
        <el-table-column prop="taxesState" label="状态" min-width="90">
          <template slot-scope="scope">
            <el-tag
              :type="getStateTagType(scope.row.taxesState)"
              size="small"
              effect="dark"
            >
              {{ getStateText(scope.row.taxesState) }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column label="操作" min-width="160" fixed="right">
          <template slot-scope="scope">
            <div class="action-buttons">
              <div v-if="scope.row.taxesState === 0">
                <!-- 未批准状态：显示批准和驳回按钮 -->
                <el-button type="primary" size="mini" @click="approve(scope.row.taxesId)">批准</el-button>
                <el-button type="danger" size="mini" @click="reject(scope.row.taxesId)">驳回</el-button>
              </div>
              <div v-else-if="scope.row.taxesState === 1">
                <!-- 已批准状态：禁用两个按钮 -->
                <el-button type="primary" size="mini" disabled>批准</el-button>
                <el-button type="danger" size="mini" disabled>驳回</el-button>
              </div>
              <div v-else-if="scope.row.taxesState === 2">
                <!-- 已驳回状态：显示批准和撤销按钮 -->
                <el-button type="primary" size="mini" @click="approve(scope.row.taxesId)">批准</el-button>
                <el-button type="warning" size="mini" @click="cancelReject(scope.row.taxesId)">撤销</el-button>
              </div>
              <div v-else>
                <!-- 其他状态：默认显示禁用按钮 -->
                <el-button type="primary" size="mini" disabled>批准</el-button>
                <el-button type="danger" size="mini" disabled>驳回</el-button>
              </div>
            </div>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- 移动端卡片视图 -->
    <div class="cards-container" v-else>
      <div
        class="tax-card"
        v-for="(item, index) in tableData"
        :key="index"
      >
        <div class="card-header">
          <div class="card-title">
            {{ item.taxesClassname }} - {{ item.taxesTeachername }}
          </div>
          <el-tag
            :type="getStateTagType(item.taxesState)"
            size="small"
            effect="dark"
          >
            {{ getStateText(item.taxesState) }}
          </el-tag>
        </div>

        <div class="card-content">
          <div class="card-row">
            <span class="card-label">申请时间:</span>
            <span class="card-value">{{ item.taxesTime }}</span>
          </div>

          <div class="card-row">
            <span class="card-label">上课日期:</span>
            <span class="card-value">{{ formatTime(null, null, item.taxesDatetime) }}</span>
          </div>

          <div class="card-row">
            <span class="card-label">课时段:</span>
            <span class="card-value">{{ item.taxesRemark }}</span>
          </div>

          <div class="card-row">
            <span class="card-label">学生:</span>
            <div class="student-names-cell">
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
            <!-- 未批准状态：显示批准和驳回按钮 -->
            <el-button type="primary" size="mini" @click="approve(item.taxesId)">批准</el-button>
            <el-button type="danger" size="mini" @click="reject(item.taxesId)">驳回</el-button>
          </div>
          <div v-else-if="item.taxesState === 1">
            <!-- 已批准状态：禁用两个按钮 -->
            <el-button type="primary" size="mini" disabled>批准</el-button>
            <el-button type="danger" size="mini" disabled>驳回</el-button>
          </div>
          <div v-else-if="item.taxesState === 2">
            <!-- 已驳回状态：显示批准和撤销按钮 -->
            <el-button type="primary" size="mini" @click="approve(item.taxesId)">批准</el-button>
            <el-button type="warning" size="mini" @click="cancelReject(item.taxesId)">撤销</el-button>
          </div>
          <div v-else>
            <!-- 其他状态：默认显示禁用按钮 -->
            <el-button type="primary" size="mini" disabled>批准</el-button>
            <el-button type="danger" size="mini" disabled>驳回</el-button>
          </div>
        </div>
      </div>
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
  </div>
</template>

<script>
export default {
  data () {
    return {
      classId: localStorage.getItem('classId'),
      className: '',
      tableData: [],
      pageNum: 1,
      pageSize: 6,
      total: 0,
      studentName: '',
      screenWidth: document.documentElement.clientWidth
    }
  },
  created () {
    if (localStorage.getItem('masterId') == null) {
      this.$router.push('/master/delete')
    }
    this.request.get('/class/getClassName', {
      params: {
        classId: this.classId
      }
    }).then(res => {
      this.className = res.data.className
    })
    this.load()
    window.addEventListener('resize', this.handleResize);
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.handleResize);
  },
  methods: {
    handleResize() {
      this.screenWidth = document.documentElement.clientWidth;
    },
    load () {
      if (this.classId === null || this.classId === '' || this.classId === undefined) {
        this.$router.push('/master/delete')
      }
      this.request.get('/taxes/getDeleteStudent', {
        params: {
          classId: this.classId,
          pageNum: this.pageNum,
          pageSize: this.pageSize,
          studentName: this.studentName
        }
      }).then(res => {
        this.tableData = res.records.map(item => ({
          ...item,
          showFullText: false
        }));
        this.total = res.total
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
    getStateTagType (state) {
      switch (state) {
        case 0:
          return 'warning'   // 未批准 - 黄色
        case 1:
          return 'success'   // 已批准 - 绿色
        case 2:
          return 'danger'    // 已驳回 - 红色
        default:
          return 'info'      // 默认 - 蓝色
      }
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
    // 切换文本显示状态
    toggleText (row) {
      this.$set(row, 'showFullText', !row.showFullText);
    },
    // 简单判断文本是否溢出
    isTextOverflow (text) {
      return text && text.length > 20;
    },
    approve (taxesId) {
      this.$confirm('此操作将不可撤销, 是否继续?', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.request.post("/taxes/approve?taxesId=" + taxesId).then(res => {
          if (res) {
            this.load()
            this.$message({
              type: 'success',
              message: '批准成功!'
            })
          } else {
            this.$message({
              type: "error",
              message: "批准失败"
            })
          }
        })
      }).catch(() => {
        this.$message({
          type: 'info',
          message: '已取消批准'
        });
      });
    },
    reject (taxesId) {
      this.$confirm('此操作将不可撤销, 是否继续?', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.request.post("/taxes/reject?taxesId=" + taxesId).then(res => {
          if (res) {
            this.load()
            this.$message({
              type: 'success',
              message: '驳回成功!'
            })
          }
        })
      }).catch(() => {
        this.$message({
          type: 'info',
          message: '已取消驳回'
        });
      });
    },
    cancelReject (taxesId) {
      this.$confirm('此操作将不可撤销, 是否继续?', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.request.post("/taxes/cancelReject?taxesId=" + taxesId).then(res => {
          if (res) {
            this.load()
            this.$message({
              type: 'success',
              message: '撤销驳回成功!'
            })
          }
        })
      }).catch(() => {
        this.$message({
          type: 'info',
          message: '已取消撤销驳回'
        });
      });
    }
  }
}
</script>

<style scoped>
.tax-management-container {
  padding: 0 16px 20px;
  max-width: 1400px;
  margin: 0 auto;
}

.breadcrumb {
  padding: 16px 0;
}

.search-section {
  padding: 16px 0;
  margin-bottom: 20px;
  display: flex;
  justify-content: flex-end;
}

.search-container {
  display: flex;
  gap: 10px;
}

.search-input {
  width: 250px;
}

.table-container {
  margin-bottom: 20px;
  overflow-x: auto;
}

/* 移动端卡片样式 */
.cards-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 20px;
}

.tax-card {
  border: 1px solid #ebeef5;
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  background-color: #fff;
  overflow: hidden;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  background-color: #f5f7fa;
  border-bottom: 1px solid #ebeef5;
}

.card-title {
  font-weight: 600;
  font-size: 16px;
  color: #303133;
}

.card-content {
  padding: 15px;
}

.card-row {
  display: flex;
  margin-bottom: 10px;
  font-size: 14px;
}

.card-row:last-child {
  margin-bottom: 0;
}

.card-label {
  width: 80px;
  color: #909399;
  flex-shrink: 0;
}

.card-value {
  flex: 1;
  color: #606266;
}

.student-names-cell {
  display: flex;
  align-items: center;
  flex: 1;
}

.student-names {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  flex: 1;
}

.student-names.expanded {
  white-space: normal;
  overflow: visible;
}

.show-more-btn {
  flex-shrink: 0;
  margin-left: 5px;
}

.card-actions {
  padding: 15px;
  border-top: 1px solid #ebeef5;
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}

.pagination-container {
  display: flex;
  justify-content: center;
}

/* 平板设备响应式 */
@media screen and (max-width: 1024px) {
  .tax-management-container {
    padding: 0 14px 16px;
  }

  .search-container {
    width: 100%;
    justify-content: flex-start;
  }

  .search-input {
    width: 200px;
  }
}

/* 手机设备响应式 */
@media screen and (max-width: 768px) {
  .tax-management-container {
    padding: 0 12px 14px;
  }

  .breadcrumb {
    font-size: 14px;
  }

  .search-section {
    justify-content: stretch;
  }

  .search-container {
    flex-direction: column;
    gap: 8px;
  }

  .search-input {
    width: 100%;
  }

  .card-row {
    flex-direction: column;
    gap: 3px;
  }

  .card-label {
    width: auto;
    font-weight: 500;
  }

  .card-actions {
    flex-direction: column;
  }

  .card-actions .el-button {
    margin: 2px 0;
    width: 100%;
  }
}

/* 小屏手机响应式 */
@media screen and (max-width: 480px) {
  .tax-management-container {
    padding: 0 10px 12px;
  }

  .breadcrumb {
    font-size: 13px;
    padding: 12px 0;
  }

  .search-section {
    margin-bottom: 16px;
  }

  .table-container {
    font-size: 13px;
  }

  .pagination-container ::v-deep .el-pagination__jump {
    display: none;
  }

  .card-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .card-title {
    font-size: 15px;
  }
}

/* 表格在小屏幕上的适配 */
@media screen and (max-width: 768px) {
  ::v-deep .el-table td,
  ::v-deep .el-table th {
    padding: 8px 5px;
  }

  ::v-deep .el-table .cell {
    font-size: 13px;
    line-height: 18px;
  }
}

/* 超小屏幕隐藏部分列 */
@media screen and (max-width: 600px) {
  ::v-deep .el-table__body-wrapper .el-table__row td:nth-child(1),
  ::v-deep .el-table__header-wrapper .el-table__row th:nth-child(1) {
    display: none;
  }
}

@media screen and (max-width: 480px) {
  ::v-deep .el-table__body-wrapper .el-table__row td:nth-child(3),
  ::v-deep .el-table__header-wrapper .el-table__row th:nth-child(3),
  ::v-deep .el-table__body-wrapper .el-table__row td:nth-child(4),
  ::v-deep .el-table__header-wrapper .el-table__row th:nth-child(4) {
    display: none;
  }
}
</style>
