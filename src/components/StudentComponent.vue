<template>
  <div class="student-card" :class="{ expanded: isExpanded }">
    <div class="card-glow"></div>
    <div class="student-info">
      <div class="student-header">
        <div class="student-avatar">
          <span>{{ getInitials(studentName) }}</span>
        </div>
        <div class="student-details-header">
          <h3 
            class="student-name" 
            :class="{ 'clickable': studentName.includes('Leanne') }"
            @click="handleNameClick"
          >
            {{ studentName }}
          </h3>
          <p class="student-course">{{ course }}</p>
        </div>
      </div>
      <div class="student-meta">
        <span class="year-badge">{{ year }}</span>
        <button 
          class="remove-button"
          @click="handleRemove"
          title="Remove student"
        >
          🗑️
        </button>
      </div>
    </div>
    <button 
      class="toggle-button"
      @click="toggleDetails"
      :aria-expanded="isExpanded"
    >
      <span class="button-text">{{ isExpanded ? 'Hide Details' : 'Show Details' }}</span>
      <span class="button-icon" :class="{ rotated: isExpanded }">▼</span>
    </button>
    <transition name="slide-down">
      <div v-if="isExpanded" class="student-details">
        <div class="detail-item">
          <span class="detail-label">Full Name</span>
          <span class="detail-value">{{ studentName }}</span>
        </div>
        <div class="detail-item">
          <span class="detail-label">Course</span>
          <span class="detail-value">{{ course }}</span>
        </div>
        <div class="detail-item">
          <span class="detail-label">Academic Year</span>
          <span class="detail-value">{{ year }}</span>
        </div>
      </div>
    </transition>
  </div>
</template>

<script>
export default {
  name: 'StudentComponent',
  props: {
    studentName: {
      type: String,
      required: true
    },
    course: {
      type: String,
      required: true
    },
    year: {
      type: String,
      required: true
    },
    studentId: {
      type: [Number, String],
      default: null
    }
  },
  data() {
    return {
      isExpanded: false
    }
  },
  methods: {
    toggleDetails() {
      this.isExpanded = !this.isExpanded
    },
    getInitials(name) {
      return name
        .split(' ')
        .map(n => n[0])
        .join('')
        .toUpperCase()
        .slice(0, 2)
    },
    handleNameClick() {
      if (this.studentName.includes('Leanne')) {
        this.$emit('trigger-error')
      }
    },
    handleRemove() {
      if (confirm(`Are you sure you want to remove ${this.studentName}?`)) {
        this.$emit('remove-student', this.studentId)
      }
    }
  }
}
</script>

<style scoped>
.student-card {
  background: var(--bg-white);
  border: 2px solid var(--border-color);
  border-radius: 12px;
  padding: 2rem;
  margin-bottom: 1.5rem;
  position: relative;
  overflow: hidden;
  transition: all 0.3s ease;
  box-shadow: var(--shadow-card);
}

.student-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-hover);
  border-color: #28a745;
}

.student-card.expanded {
  border: 2px solid #28a745;
  box-shadow: 0 4px 16px rgba(40, 167, 69, 0.2);
}

.card-glow {
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(40, 167, 69, 0.1) 0%, transparent 70%);
  opacity: 0;
  transition: opacity 0.4s ease;
  pointer-events: none;
}

.student-card:hover .card-glow {
  opacity: 1;
}

.student-info {
  margin-bottom: 1.5rem;
}

.student-header {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 1rem;
}

.student-avatar {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: var(--primary-gradient);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 1.25rem;
  color: white;
  box-shadow: 0 4px 15px rgba(40, 167, 69, 0.3);
  flex-shrink: 0;
}

.student-details-header {
  flex: 1;
}

.student-name {
  color: var(--text-dark);
  margin: 0 0 0.5rem 0;
  font-size: 1.5rem;
  font-weight: 600;
  letter-spacing: -0.5px;
}

.student-name.clickable {
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.student-name.clickable:hover {
  background: var(--dark-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  transform: scale(1.05);
  text-decoration: underline;
}

.student-course {
  color: var(--text-gray);
  margin: 0;
  font-size: 1rem;
  font-weight: 400;
}

.student-meta {
  display: flex;
  gap: 0.75rem;
  align-items: center;
  justify-content: space-between;
}

.remove-button {
  background: linear-gradient(135deg, #dc3545 0%, #c82333 100%);
  color: white;
  border: none;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  box-shadow: 0 2px 6px rgba(220, 53, 69, 0.3);
  flex-shrink: 0;
}

.remove-button:hover {
  background: linear-gradient(135deg, #c82333 0%, #bd2130 100%);
  transform: scale(1.1);
  box-shadow: 0 4px 10px rgba(220, 53, 69, 0.4);
}

.remove-button:active {
  transform: scale(0.95);
}

.year-badge {
  display: inline-block;
  padding: 0.5rem 1rem;
  background: var(--light-gradient);
  color: #155724;
  border: 2px solid #28a745;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 600;
  position: relative;
  overflow: hidden;
}

.year-badge::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: var(--primary-gradient);
  opacity: 0.2;
  transition: left 0.3s ease;
}

.year-badge:hover::before {
  left: 0;
}

.toggle-button {
  width: 100%;
  background: var(--primary-gradient);
  color: white;
  border: none;
  padding: 1rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  box-shadow: 0 2px 8px rgba(40, 167, 69, 0.3);
}

.toggle-button:hover {
  background: var(--dark-gradient);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(40, 167, 69, 0.4);
}

.toggle-button:active {
  transform: translateY(0);
}

.button-icon {
  transition: transform 0.3s ease;
  font-size: 0.875rem;
}

.button-icon.rotated {
  transform: rotate(180deg);
}

.student-details {
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 2px solid var(--border-color);
}

.detail-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  margin-bottom: 0.75rem;
  background: var(--bg-light);
  border-radius: 8px;
  transition: all 0.3s ease;
  border: 1px solid var(--border-color);
}

.detail-item:hover {
  background: var(--light-gradient);
  border-color: #28a745;
  transform: translateX(5px);
}

.detail-label {
  color: var(--text-gray);
  font-weight: 500;
  font-size: 0.9rem;
}

.detail-value {
  color: var(--text-dark);
  font-weight: 600;
  font-size: 1rem;
}

/* Slide down animation */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  overflow: hidden;
}

.slide-down-enter-from {
  opacity: 0;
  max-height: 0;
  transform: translateY(-20px);
}

.slide-down-enter-to {
  opacity: 1;
  max-height: 500px;
  transform: translateY(0);
}

.slide-down-leave-from {
  opacity: 1;
  max-height: 500px;
  transform: translateY(0);
}

.slide-down-leave-to {
  opacity: 0;
  max-height: 0;
  transform: translateY(-20px);
}

@media (max-width: 768px) {
  .student-card {
    padding: 1.5rem;
  }
  
  .student-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
  
  .student-name {
    font-size: 1.25rem;
  }
}
</style>
