<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-50 via-blue-50 to-indigo-100 p-4 md:p-6">
    <div class="max-w-7xl mx-auto space-y-6">

      <!-- HEADER -->
      <Header 
        :current-time="currentTime"
        :is-refreshing="isRefreshing"
        @refresh="refreshData"
      />

      <!-- KPI CARDS -->
      <KpiCards :kpi-data="kpiData" />

      <!-- FILTER BAR -->
      <FilterBar
        v-model:filters="filters"
        :filtered-count="filteredStudents.length"
        :available-subjects="availableSubjects"
        :has-active-filters="hasActiveFilters"
        @clear-filters="clearFilters"
      />

      <!-- ALERTS -->
      <Alerts
        v-if="alertStudents.length > 0"
        :alert-students="alertStudents"
        @select-student="selectedStudent = $event"
      />

      <!-- STUDENT SELECTION & DETAILS -->
      <div class="grid grid-cols-1 lg:grid-cols-4 gap-8">
        <div class="lg:col-span-1">
          <StudentSelector
            :students="filteredStudents"
            :selected-student="selectedStudent"
            @select-student="selectedStudent = $event"
          />
        </div>

        <div class="lg:col-span-3 space-y-8">
          <!-- Student Info -->
          <StudentInfo
            v-if="selectedStudent"
            :student="selectedStudent"
            @export="exportStudentData"
          >
          </StudentInfo>
          <div v-else class="text-gray-500">No student selected</div>

          <!-- Charts -->
          <Charts
            v-if="selectedStudent"
            :student="selectedStudent"
            :pie-chart-type="pieChartType"
            @export-chart="exportChart"
            @sort-subjects="sortSubjects"
            @toggle-chart-type="toggleChartType"
          >
          </Charts>
        </div>
      </div>

      <!-- NOTIFICATION -->
      <div
        v-if="notification.show"
        class="fixed bottom-4 right-4 bg-blue-500 text-white px-6 py-3 rounded-lg shadow-lg transition-all duration-300 z-50"
      >
        {{ notification.message }}
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import Header from '@/components/teacher/Dashboard/Header.vue'
import KpiCards from '@/components/teacher/Dashboard/KpiCards.vue'
import FilterBar from '@/components/teacher/Dashboard/FilterBar.vue'
import Alerts from '@/components/teacher/Dashboard/Alerts.vue'
import StudentSelector from '@/components/teacher/Dashboard/StudentSelector.vue'
import StudentInfo from '@/components/teacher/Dashboard/StudentInfo.vue'
import Charts from '@/components/teacher/Dashboard/Charts.vue'

// ============================
// STATE
// ============================
const studentsData = ref([
  { id: 1, name: 'Student 1', course: 'Class A', term: 'Term 1', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'Math' }, { name: 'Science' }], monthlyGrades: [] },
  { id: 2, name: 'Student 2', course: 'Class A', term: 'Term 1', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'Math' }, { name: 'English' }], monthlyGrades: [] },
  { id: 3, name: 'Student 3', course: 'Class B', term: 'Term 2', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'Science' }, { name: 'History' }], monthlyGrades: [] },
  { id: 4, name: 'Student 4', course: 'Class B', term: 'Term 2', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'English' }, { name: 'Art' }], monthlyGrades: [] },
  { id: 5, name: 'Student 5', course: 'Class C', term: 'Term 3', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'Math' }, { name: 'Physics' }], monthlyGrades: [] },
  { id: 6, name: 'Student 6', course: 'Class C', term: 'Term 3', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'History' }, { name: 'Chemistry' }], monthlyGrades: [] }
])
const currentTime = ref('')
const isRefreshing = ref(false)
const pieChartType = ref('doughnut')
const notification = ref({ show: false, message: '' })
const filters = ref({ name: '', subject: '', performance: '' })
const selectedStudent = ref(studentsData.value[0] || null)

// ============================
// API STATS
// ============================
const apiStats = ref({
  total_students: 6,
  avg_grade: 0,
  avg_attendance: 0,
  alerts: 0
})

const isNum = v => typeof v === 'number' && !Number.isNaN(v)
const pickNum = (obj, keys) => {
  for (const k of keys) {
    const v = obj?.[k]
    if (isNum(v)) return v
  }
  return null
}

const normalizeStats = (payload) => {
  let root = payload
  if (root?.data) root = root.data
  if (root?.stats) root = root.stats
  return {
    total_students: pickNum(root, ['total_students', 'totalStudents', 'total']),
    avg_grade: pickNum(root, ['avg_grade', 'avgGrade']),
    avg_attendance: pickNum(root, ['avg_attendance', 'avgAttendance', 'totalAttendance']),
    alerts: pickNum(root, ['alerts', 'alert_count'])
  }
}

const fetchStats = async () => {
  try {
    const res = await fetch('http://127.0.0.1:8000/api/admin/stats', {
      method: 'GET',
      headers: { 'Accept': 'application/json' }
    })
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    const json = await res.json()
    apiStats.value = normalizeStats(json)
    showNotification('Stats loaded from API')
  } catch (err) {
    console.error('Failed to fetch stats:', err)
    showNotification('Could not reach stats API — fallback values used')
    // Use fallback values from database
    apiStats.value = {
      total_students: 6,
      avg_grade: 0,
      avg_attendance: 0,
      alerts: 0
    }
  }
}

// ============================
// FETCH STUDENTS
// ============================
const fetchStudents = async () => {
  try {
    const res = await fetch('http://127.0.0.1:8000/api/admin/students', {
      method: 'GET',
      headers: { 'Accept': 'application/json' }
    })
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    const json = await res.json()
    
    // Normalize keys to match dashboard expectations
    studentsData.value = (json.data || json).map(s => ({
      id: s.id,
      name: s.name,
      course: s.course,
      term: s.term,
      averageGrade: s.average_grade ?? s.avgGrade ?? 0,
      attendanceRate: s.attendance_rate ?? s.attendance ?? 0,
      subjects: s.subjects ?? [],
      monthlyGrades: s.monthly_grades ?? []
    }))
    
    selectedStudent.value = studentsData.value[0] || null
    showNotification('Students loaded from API')
  } catch (err) {
    console.error('Failed to fetch students:', err)
    showNotification('Could not fetch students API — using fallback data')
    // Use fallback data from database
    studentsData.value = [
      { id: 1, name: 'Student 1', course: 'Class A', term: 'Term 1', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'Math' }, { name: 'Science' }], monthlyGrades: [] },
      { id: 2, name: 'Student 2', course: 'Class A', term: 'Term 1', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'Math' }, { name: 'English' }], monthlyGrades: [] },
      { id: 3, name: 'Student 3', course: 'Class B', term: 'Term 2', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'Science' }, { name: 'History' }], monthlyGrades: [] },
      { id: 4, name: 'Student 4', course: 'Class B', term: 'Term 2', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'English' }, { name: 'Art' }], monthlyGrades: [] },
      { id: 5, name: 'Student 5', course: 'Class C', term: 'Term 3', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'Math' }, { name: 'Physics' }], monthlyGrades: [] },
      { id: 6, name: 'Student 6', course: 'Class C', term: 'Term 3', averageGrade: 0, attendanceRate: 0, subjects: [{ name: 'History' }, { name: 'Chemistry' }], monthlyGrades: [] }
    ]
    selectedStudent.value = studentsData.value[0] || null
  }
}

// ============================
// CHART CONFIGURATION
// ============================
const chartConfig = computed(() => ({
  type: pieChartType.value,
  data: {
    labels: ['Math', 'Science', 'English', 'History', 'Art', 'Physics', 'Chemistry'],
    datasets: [{
      label: 'Students per Subject',
      data: [3, 2, 2, 2, 1, 1, 1], // Based on class_subjects distribution
      backgroundColor: ['#3B82F6', '#10B981', '#8B5CF6', '#EF4444', '#F59E0B', '#EC4899', '#6B7280'],
      borderColor: ['#1E40AF', '#047857', '#5B21B6', '#B91C1C', '#B45309', '#BE185D', '#4B5563'],
      borderWidth: 1
    }]
  },
  options: {
    responsive: true,
    plugins: {
      legend: {
        position: 'top',
        labels: { color: '#1F2937' }
      },
      title: {
        display: true,
        text: 'Student Enrollment by Subject',
        color: '#1F2937',
        font: { size: 16 }
      }
    }
  }
}))

// ============================
// TIME
// ============================
const updateTime = () => {
  currentTime.value = new Date().toLocaleString('en-US', { timeZone: 'Asia/Bangkok' })
}

// ============================
// COMPUTED
// ============================
const filteredStudents = computed(() => {
  return studentsData.value.filter(student => {
    const nameMatch = !filters.value.name || student.name.toLowerCase().includes(filters.value.name.toLowerCase())
    const subjectMatch = !filters.value.subject || student.subjects.some(s =>
      s.name.toLowerCase().includes(filters.value.subject.toLowerCase())
    )
    const performanceMatch = !filters.value.performance || getPerformanceLevel(student) === filters.value.performance
    return nameMatch && subjectMatch && performanceMatch
  })
})

const availableSubjects = computed(() => {
  const subjects = new Set()
  studentsData.value.forEach(s => s.subjects.forEach(sub => subjects.add(sub.name)))
  return Array.from(subjects).sort()
})

const kpiData = computed(() => {
  const localTotal = filteredStudents.value.length
  const localAvgGrade = localTotal > 0 ? Math.round(filteredStudents.value.reduce((sum, s) => sum + s.averageGrade, 0) / localTotal) : 0
  const localAvgAttendance = localTotal > 0 ? Math.round(filteredStudents.value.reduce((sum, s) => sum + s.attendanceRate, 0) / localTotal) : 0
  const localAlerts = filteredStudents.value.filter(s => s.averageGrade < 75 || s.attendanceRate < 80).length

  return [
    {
      title: 'Total Students',
      value: isNum(apiStats.value.total_students) ? apiStats.value.total_students : localTotal,
      icon: 'Users',
      gradient: 'from-blue-500 to-blue-600',
      textColor: 'text-blue-600',
      badgeColor: 'bg-blue-100 text-blue-700',
      change: '+12%'
    },
    {
      title: 'Average Grade',
      value: `${isNum(apiStats.value.avg_grade) ? Math.round(apiStats.value.avg_grade) : localAvgGrade}%`,
      icon: 'TrendingUp',
      gradient: 'from-green-500 to-green-600',
      textColor: 'text-green-600',
      badgeColor: 'bg-green-100 text-green-700',
      change: '+5.2%'
    },
    {
      title: 'Attendance Rate',
      value: `${isNum(apiStats.value.avg_attendance) ? Math.round(apiStats.value.avg_attendance) : localAvgAttendance}%`,
      icon: 'Calendar',
      gradient: 'from-purple-500 to-purple-600',
      textColor: 'text-purple-600',
      badgeColor: 'bg-purple-100 text-purple-700',
      change: '-2.1%'
    },
    {
      title: 'Performance Alerts',
      value: isNum(apiStats.value.alerts) ? apiStats.value.alerts : localAlerts,
      icon: 'AlertTriangle',
      gradient: 'from-red-500 to-red-600',
      textColor: 'text-red-600',
      badgeColor: 'bg-red-100 text-red-700',
      change: '-15%'
    }
  ]
})

const alertStudents = computed(() =>
  filteredStudents.value.filter(s => s.averageGrade < 75 || s.attendanceRate < 80)
)

const hasActiveFilters = computed(() =>
  Object.values(filters.value).some(v => v !== '')
)

// ============================
// METHODS
// ============================
const refreshData = async () => {
  isRefreshing.value = true
  showNotification('Refreshing data...')
  await Promise.all([fetchStats(), fetchStudents()])
  isRefreshing.value = false
  showNotification('Data updated successfully')
}

const exportStudentData = () => {
  if (!selectedStudent.value) return
  const data = JSON.stringify(selectedStudent.value, null, 2)
  const blob = new Blob([data], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `${selectedStudent.value.name}_data.json`
  a.click()
  showNotification('Student data exported')
}

const exportChart = (chartType) => showNotification(`${chartType} chart exported`)

const sortSubjects = () => {
  if (!selectedStudent.value) return
  selectedStudent.value.subjects.sort((a, b) => (b.grade || 0) - (a.grade || 0))
  showNotification('Subjects sorted by grade')
}

const toggleChartType = () => {
  pieChartType.value = pieChartType.value === 'doughnut' ? 'pie' : 'doughnut'
  showNotification(`Switched to ${pieChartType.value} chart`)
}

const clearFilters = () => {
  filters.value = { name: '', subject: '', performance: '' }
  showNotification('Filters cleared')
}

const showNotification = (message) => {
  notification.value = { show: true, message }
  setTimeout(() => notification.value.show = false, 3000)
}

const getPerformanceLevel = (student) => {
  if (student.averageGrade < 75 || student.attendanceRate < 80) return 'at-risk'
  if (student.averageGrade >= 85 && student.attendanceRate >= 90) return 'excellent'
  return 'good'
}

// ============================
// LIFECYCLE
// ============================
onMounted(() => {
  updateTime()
  setInterval(updateTime, 1000)
  refreshData()
})

watch(filteredStudents, () => {
  if (selectedStudent.value && !filteredStudents.value.some(s => s.id === selectedStudent.value.id)) {
    selectedStudent.value = filteredStudents.value[0] || null
  }
})
</script>

<style scoped>
.bg-clip-text {
  -webkit-background-clip: text;
  background-clip: text;
}
</style>