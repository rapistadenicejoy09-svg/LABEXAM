<template>
  <div class="home-container">
    <div class="home-content">
      <div class="hero-section">
        <h1 class="hero-title">
          Welcome to <span class="gradient-text">Student Info App</span>
        </h1>
      </div>

      <section class="students-section">
        <div class="section-header">
          <h2 class="section-title">Featured Students</h2>
          <p class="section-subtitle">Click on any card to view more details</p>
        </div>
        <transition-group name="list" tag="div" class="students-grid">
          <StudentComponent
            v-for="student in students"
            :key="student.id"
            :student-id="student.id"
            :student-name="student.name"
            :course="student.course"
            :year="student.year"
            @remove-student="removeStudent"
          />
        </transition-group>
      </section>

    </div>
  </div>
</template>

<script>
import StudentComponent from '../components/StudentComponent.vue'

export default {
  name: 'Home',
  components: {
    StudentComponent
  },
  data() {
    return {
      students: [
        { id: 1, name: 'John Doe', course: 'Computer Science', year: '2024' },
        { id: 2, name: 'Jane Smith', course: 'Information Technology', year: '2023' },
        { id: 3, name: 'Bob Johnson', course: 'Software Engineering', year: '2025' },
      ]
    }
  },
  methods: {
    removeStudent(studentId) {
      this.students = this.students.filter(student => student.id !== studentId)
    }
  }
}
</script>

<style scoped>
.home-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 2rem;
}

.home-content {
  animation: fadeInUp 0.6s ease-out;
}

.hero-section {
  text-align: center;
  padding: 4rem 2rem;
  margin-bottom: 4rem;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 800;
  margin-bottom: 1.5rem;
  line-height: 1.2;
  letter-spacing: -1px;
  color: var(--text-dark);
}

.gradient-text {
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-description {
  font-size: 1.25rem;
  color: var(--text-gray);
  max-width: 700px;
  margin: 0 auto;
  line-height: 1.8;
}

.students-section {
  margin-bottom: 4rem;
}

.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.section-title {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.section-subtitle {
  color: var(--text-gray);
  font-size: 1.1rem;
}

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
  .hero-title {
    font-size: 2.5rem;
  }
  
  .hero-description {
    font-size: 1.1rem;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .students-grid {
    grid-template-columns: 1fr;
  }
}
</style>
