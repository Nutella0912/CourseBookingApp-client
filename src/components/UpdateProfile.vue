<template>
  <div class="container mt-5">

    <h1 class="text-primary mb-4">Courses</h1>

    <!-- Search Input -->
    <div class="mb-4">
      <input
        type="text"
        class="form-control"
        placeholder="Search course name..."
        v-model="searchTerm"
      />
    </div>

    <!-- Courses List -->
    <div class="row">
      <div
        class="col-md-4 mb-4"
        v-for="course in filteredCourses"
        :key="course._id"
      >
        <div class="card p-3 shadow-sm">
          <h5>{{ course.name }}</h5>
          <p>{{ course.description }}</p>
          <p><strong>Price:</strong> ₱{{ course.price }}</p>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import api from "@/api";

const courses = ref([]);
const searchTerm = ref("");

const fetchCourses = async () => {
  const response = await api.get("/courses");
  courses.value = response.data;
};

onMounted(fetchCourses);

// 🔥 Computed search filter
const filteredCourses = computed(() => {
  return courses.value.filter(course =>
    course.name.toLowerCase().includes(searchTerm.value.toLowerCase())
  );
});
</script>
