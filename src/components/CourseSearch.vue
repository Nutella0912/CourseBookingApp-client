<script setup>
import { ref, computed, watch } from 'vue';
import CourseComponent from './CourseComponent.vue';
import { useGlobalStore } from '../stores/global.js';
import api from '../api.js';

// props: either fetch courses inside this component, or receive them from parent
// I'll make it self-contained here:
const courses = ref([]);

// search query
const query = ref('');

// fetch courses on mount
const fetchCourses = async () => {
  const { data } = await api.get('/courses');
  courses.value = data;
};
fetchCourses();

// filtered list computed reactively
const filteredCourses = computed(() => {
  if (!query.value) return courses.value;

  return courses.value.filter((c) =>
    c.name.toLowerCase().includes(query.value.toLowerCase())
  );
});
</script>

<template>
  <div class="my-5">
    <input
      type="text"
      v-model="query"
      class="form-control"
      placeholder="Search courses..."
    />
  </div>

  <div class="row g-4">
    <CourseComponent
      v-for="course in filteredCourses"
      :key="course.id"
      :courseData="course"
    />
    <p v-if="filteredCourses.length === 0" class="text-center text-muted mt-3">
      No courses found.
    </p>
  </div>
</template>