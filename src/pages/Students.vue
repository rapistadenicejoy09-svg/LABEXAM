<template>
  <div class="students-page-container">
    <div class="students-page-content">
      <div class="page-header">
        <h1 class="page-title">Students Directory</h1>
        <p class="page-description">
          Student data fetched from JSONPlaceholder API
        </p>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="loading-container">
        <div class="loading-spinner">
          <div class="spinner-ring"></div>
          <div class="spinner-ring"></div>
          <div class="spinner-ring"></div>
        </div>
        <p class="loading-text">Loading students...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="error-container">
        <div class="error-icon">⚠️</div>
        <div class="error-content">
          <h3 class="error-title">Oops! Something went wrong</h3>
          <p class="error-message">{{ error }}</p>
          <button @click="fetchUsers" class="retry-button">
            <span>🔄</span>
            <span>Try Again</span>
          </button>
        </div>
      </div>

      <!-- Success State -->
      <div v-else>
        <div class="stats-bar">
          <div class="stat-item">
            <span class="stat-value">{{ users.length }}</span>
            <span class="stat-label">Total Students</span>
          </div>
          <div class="stat-item">
            <span class="stat-value">{{ uniqueCourses.length }}</span>
            <span class="stat-label">Courses</span>
          </div>
        </div>

        <transition-group name="list" tag="div" class="students-grid">
          <StudentComponent
            v-for="student in users"
            :key="student.id"
            :student-id="student.id"
            :student-name="student.name"
            :course="student.course"
            :year="student.year"
            @trigger-error="handleError"
            @remove-student="removeStudent"
          />
        </transition-group>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'
import StudentComponent from '../components/StudentComponent.vue'

export default {
  name: 'Students',
  components: {
    StudentComponent
  },
  data() {
    return {
      users: [],
      loading: true,
      error: null
    }
  },
  computed: {
    uniqueCourses() {
      return [...new Set(this.users.map(u => u.course))]
    }
  },
  mounted() {
    this.fetchUsers()
  },
  methods: {
    handleError() {
      // Trigger error when Leanne's name is clicked
      this.loading = false
      this.error = 'Failed to fetch student data. Please check your internet connection and try again.'
    },
    removeStudent(studentId) {
      this.users = this.users.filter(user => user.id !== studentId)
    },
    async fetchUsers() {
      try {
        this.loading = true
        this.error = null
        const response = await axios.get('https://jsonplaceholder.typicode.com/users')
        
        // Transform API data to student format
        const courses = [
          'Computer Science',
          'Information Technology',
          'Software Engineering',
          'Data Science',
          'Cybersecurity',
          'Web Development',
          'Mobile Development',
          'Cloud Computing',
          'Artificial Intelligence',
          'Network Security'
        ]
        
        const years = ['2024', '2023', '2025', '2024', '2023', '2024', '2025', '2023', '2024', '2025']
        
        this.users = response.data.map((user, index) => ({
          id: user.id,
          name: user.name,
          course: courses[index % courses.length],
          year: years[index % years.length],
        }))
      } catch (err) {
        this.error = 'Failed to fetch student data. Please check your internet connection and try again.'
        console.error('Error fetching users:', err)
      } finally {
        this.loading = false
      }
    }
  }
}
</script>

<style scoped>
.students-page-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 2rem;
}

.students-page-content {
  animation: fadeInUp 0.6s ease-out;
}

.page-header {
  text-align: center;
  margin-bottom: 3rem;
  padding: 2rem 0;
}

.page-title {
  font-size: 3rem;
  font-weight: 800;
  margin-bottom: 1rem;
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -1px;
}

.page-description {
  color: var(--text-gray);
  font-size: 1.2rem;
}

/* Loading State */
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 6rem 2rem;
  min-height: 400px;
}

.loading-spinner {
  position: relative;
  width: 80px;
  height: 80px;
  margin-bottom: 2rem;
}

.spinner-ring {
  position: absolute;
  width: 100%;
  height: 100%;
  border: 4px solid transparent;
  border-top: 4px solid;
  border-top-color: #28a745;
  border-radius: 50%;
  animation: spin 1.5s linear infinite;
}

.spinner-ring:nth-child(2) {
  border-top-color: #20c997;
  animation-duration: 1s;
  animation-direction: reverse;
}

.spinner-ring:nth-child(3) {
  border-top-color: #ffc107;
  animation-duration: 0.75s;
  width: 60%;
  height: 60%;
  top: 20%;
  left: 20%;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.loading-text {
  color: var(--text-gray);
  font-size: 1.2rem;
  font-weight: 500;
}

/* Error State */
.error-container {
  background: #f8d7da;
  border: 2px solid #f5c6cb;
  border-radius: 12px;
  padding: 3rem;
  text-align: center;
  margin: 2rem 0;
  box-shadow: var(--shadow);
}

.error-icon {
  font-size: 4rem;
  margin-bottom: 1.5rem;
  animation: shake 0.5s ease-in-out;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-10px); }
  75% { transform: translateX(10px); }
}

.error-content {
  max-width: 500px;
  margin: 0 auto;
}

.error-title {
  font-size: 1.75rem;
  font-weight: 700;
  color: #721c24;
  margin-bottom: 1rem;
}

.error-message {
  color: #856404;
  font-size: 1.1rem;
  margin-bottom: 2rem;
  line-height: 1.6;
}

.retry-button {
  background: var(--primary-gradient);
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1.1rem;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  transition: all 0.3s ease;
  box-shadow: 0 2px 8px rgba(40, 167, 69, 0.3);
}

.retry-button:hover {
  background: var(--dark-gradient);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(40, 167, 69, 0.4);
}

.retry-button:active {
  transform: translateY(0);
}

/* Stats Bar */
.stats-bar {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
  justify-content: center;
  flex-wrap: wrap;
}

/* Test Error Button */

.stat-item {
  background: var(--bg-white);
  border: 2px solid var(--border-color);
  border-radius: 12px;
  padding: 1.5rem 2.5rem;
  text-align: center;
  min-width: 150px;
  transition: all 0.3s ease;
  box-shadow: var(--shadow-card);
}

.stat-item:hover {
  transform: translateY(-5px);
  border: 2px solid transparent;
  background: linear-gradient(var(--bg-white), var(--bg-white)) padding-box,
              var(--primary-gradient) border-box;
  box-shadow: var(--shadow-hover);
}

.stat-value {
  display: block;
  font-size: 2.5rem;
  font-weight: 800;
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 0.5rem;
}

.stat-label {
  display: block;
  color: var(--text-gray);
  font-size: 0.9rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Students Grid */
.students-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 2rem;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* List transition animations */
.list-enter-active,
.list-leave-active {
  transition: all 0.4s ease;
}

.list-enter-from {
  opacity: 0;
  transform: translateX(-30px);
}

.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

.list-move {
  transition: transform 0.4s ease;
}

@media (max-width: 768px) {
  .page-title {
    font-size: 2.25rem;
  }
  
  .page-description {
    font-size: 1rem;
  }
  
  .students-grid {
    grid-template-columns: 1fr;
  }
  
  .stats-bar {
    flex-direction: column;
    align-items: stretch;
  }
  
  .stat-item {
    width: 100%;
  }
}
</style>
