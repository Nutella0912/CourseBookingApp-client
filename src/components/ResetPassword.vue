<script setup>
import { ref } from "vue";
import api from "../api";
import { Notyf } from "notyf";

const password = ref("");
const confirmPassword = ref("");
const notyf = new Notyf();

const handleReset = async () => {
  if (password.value !== confirmPassword.value) {
    notyf.error("Passwords do not match");
    return;
  }

  try {
    await api.post("/reset-password", {
      password: password.value
    });

    notyf.success("Password reset successful!");
    password.value = "";
    confirmPassword.value = "";
  } catch (error) {
    notyf.error(
      error.response?.data?.message || "Reset failed. Please try again."
    );
  }
};
</script>
