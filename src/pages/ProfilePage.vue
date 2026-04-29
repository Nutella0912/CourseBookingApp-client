<template>
  <div class="container mt-5 col-md-8">
    <h1 class="text-primary text-center mb-4">Profile Page</h1>

    <!-- ================= PROFILE CARD ================= -->
    <div class="card shadow-sm mb-4">
      <div class="card-body">

        <!-- Loading State -->
        <div v-if="loading" class="text-center">
          <div class="spinner-border text-primary"></div>
          <p class="mt-2">Loading profile...</p>
        </div>

        <!-- Profile Display -->
        <div v-else>
          <div class="d-flex justify-content-between align-items-center">
            <h3>
              {{ user.firstName }} {{ user.lastName }}
            </h3>

            <button
              class="btn btn-outline-primary btn-sm"
              @click="enableEdit"
            >
              Edit Profile
            </button>
          </div>

          <hr />

          <p><strong>Email:</strong> {{ user.email }}</p>
          <p><strong>Mobile:</strong> {{ user.mobileNo }}</p>
        </div>

      </div>
    </div>

    <!-- ================= EDIT PROFILE FORM ================= -->
    <div v-if="editMode" class="card shadow-sm mb-4">
      <div class="card-body">
        <h4 class="mb-3">Edit Profile</h4>

        <form @submit.prevent="updateProfile">
          <div class="mb-3">
            <label class="form-label">First Name</label>
            <input
              type="text"
              class="form-control"
              v-model="editForm.firstName"
              required
            />
          </div>

          <div class="mb-3">
            <label class="form-label">Last Name</label>
            <input
              type="text"
              class="form-control"
              v-model="editForm.lastName"
              required
            />
          </div>

          <div class="mb-3">
            <label class="form-label">Mobile No</label>
            <input
              type="text"
              class="form-control"
              v-model="editForm.mobileNo"
              required
            />
          </div>

          <button class="btn btn-success me-2">
            Save Changes
          </button>

          <button
            type="button"
            class="btn btn-secondary"
            @click="editMode = false"
          >
            Cancel
          </button>
        </form>
      </div>
    </div>

    <!-- ================= RESET PASSWORD ================= -->
    <div class="card shadow-sm">
      <div class="card-body">
        <h4 class="mb-3">Reset Password</h4>

        <form @submit.prevent="handleReset">
          <div class="mb-3">
            <input
              type="password"
              class="form-control"
              placeholder="New Password"
              v-model="password"
              required
            />
          </div>

          <div class="mb-3">
            <input
              type="password"
              class="form-control"
              placeholder="Confirm Password"
              v-model="confirmPassword"
              required
            />
          </div>

          <button class="btn btn-primary">
            Update Password
          </button>
        </form>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import api from "../api";
import { Notyf } from "notyf";

const notyf = new Notyf();

const user = ref({});
const loading = ref(true);
const editMode = ref(false);

const editForm = ref({
  firstName: "",
  lastName: "",
  mobileNo: "",
});

const password = ref("");
const confirmPassword = ref("");

// ================= FETCH PROFILE =================
const fetchProfile = async () => {
  try {
    const response = await api.get("/users/details");
    user.value = response.data;
  } catch (error) {
    notyf.error("Failed to load profile.");
  } finally {
    loading.value = false;
  }
};

onMounted(fetchProfile);

// ================= ENABLE EDIT =================
const enableEdit = () => {
  editForm.value = { ...user.value };
  editMode.value = true;
};

// ================= UPDATE PROFILE =================
const updateProfile = async () => {
  try {
    const response = await api.put(
      "/users/profile",
      editForm.value
    );

    user.value = response.data;
    editMode.value = false;

    notyf.success("Profile updated successfully!");
  } catch (error) {
    notyf.error(
      error.response?.data?.message || "Failed to update profile."
    );
  }
};

// ================= RESET PASSWORD =================
const handleReset = async () => {
  if (password.value !== confirmPassword.value) {
    notyf.error("Passwords do not match");
    return;
  }

  try {
    await api.put("/users/reset-password", {
      newPassword: password.value,
    });

    notyf.success("Password updated successfully!");
    password.value = "";
    confirmPassword.value = "";
  } catch (error) {
    notyf.error(
      error.response?.data?.message || "Failed to update password."
    );
  }
};
</script>
