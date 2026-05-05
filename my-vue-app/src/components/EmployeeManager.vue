<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4 text-primary fw-bold">Employee Management System</h1>

    <!-- Form Section -->
    <div class="card shadow-sm mb-5">
      <div class="card-header bg-primary text-white">
        <h4 class="mb-0">{{ isEditing ? 'Edit Employee' : 'Add New Employee' }}</h4>
      </div>
      <div class="card-body">
        <form @submit.prevent="submitForm">
          <div class="row g-3">
            <div class="col-md-6">
              <label for="employeeId" class="form-label fw-bold">Employee ID</label>
              <input type="text" class="form-control" id="employeeId" v-model="form.employeeId" required placeholder="e.g., EMP001">
            </div>
            <div class="col-md-6">
              <label for="name" class="form-label fw-bold">Name</label>
              <input type="text" class="form-control" id="name" v-model="form.name" required placeholder="Full Name">
            </div>
            <div class="col-md-4">
              <label for="designation" class="form-label fw-bold">Designation</label>
              <input type="text" class="form-control" id="designation" v-model="form.designation" required placeholder="Job Title">
            </div>
            <div class="col-md-4">
              <label for="department" class="form-label fw-bold">Department</label>
              <input type="text" class="form-control" id="department" v-model="form.department" required placeholder="Department">
            </div>
            <div class="col-md-4">
              <label for="salary" class="form-label fw-bold">Salary</label>
              <div class="input-group">
                <span class="input-group-text">$</span>
                <input type="number" class="form-control" id="salary" v-model.number="form.salary" required min="0" step="0.01">
              </div>
            </div>
            <div class="col-12 mt-4 text-end">
              <button type="button" class="btn btn-secondary me-2" v-if="isEditing" @click="cancelEdit">Cancel</button>
              <button type="submit" class="btn" :class="isEditing ? 'btn-success' : 'btn-primary'">
                {{ isEditing ? 'Update Employee' : 'Save Employee' }}
              </button>
            </div>
          </div>
        </form>
      </div>
    </div>

    <!-- Table Section -->
    <div class="card shadow-sm">
      <div class="card-header bg-dark text-white d-flex justify-content-between align-items-center">
        <h4 class="mb-0">Employee Directory</h4>
        <span class="badge bg-light text-dark">{{ employees.length }} Employees</span>
      </div>
      <div class="card-body p-0">
        <div class="table-responsive">
          <table class="table table-hover table-striped mb-0 align-middle">
            <thead class="table-light">
              <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Designation</th>
                <th>Department</th>
                <th>Salary</th>
                <th class="text-center">Actions</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="loading">
                <td colspan="6" class="text-center py-4">
                  <div class="spinner-border text-primary" role="status">
                    <span class="visually-hidden">Loading...</span>
                  </div>
                </td>
              </tr>
              <tr v-else-if="employees.length === 0">
                <td colspan="6" class="text-center py-4 text-muted">No employees found. Add one above!</td>
              </tr>
              <tr v-for="emp in employees" :key="emp.id" v-else>
                <td class="fw-bold">{{ emp.employeeId }}</td>
                <td>{{ emp.name }}</td>
                <td>{{ emp.designation }}</td>
                <td><span class="badge bg-secondary">{{ emp.department }}</span></td>
                <td>${{ emp.salary.toLocaleString() }}</td>
                <td class="text-center">
                  <button class="btn btn-sm btn-outline-primary me-2" @click="editEmployee(emp)">
                    Edit
                  </button>
                  <button class="btn btn-sm btn-outline-danger" @click="deleteEmployee(emp.id)">
                    Delete
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const API_URL = 'https://69f9b5a5c509a40d3aa31e4d.mockapi.io/employeeId';

const employees = ref([]);
const loading = ref(false);
const isEditing = ref(false);
const editId = ref(null);

const initialFormState = {
  employeeId: '',
  name: '',
  designation: '',
  department: '',
  salary: null
};

const form = ref({ ...initialFormState });

// Fetch all employees
const fetchEmployees = async () => {
  loading.value = true;
  try {
    const response = await axios.get(API_URL);
    employees.value = response.data;
  } catch (error) {
    console.error('Error fetching employees:', error);
    alert('Failed to load employees. Ensure JSON server is running.');
  } finally {
    loading.value = false;
  }
};

// Handle form submission
const submitForm = async () => {
  try {
    if (isEditing.value) {
      // Update existing record
      await axios.put(`${API_URL}/${editId.value}`, form.value);
    } else {
      // Create new record
      await axios.post(API_URL, form.value);
    }
    await fetchEmployees();
    resetForm();
  } catch (error) {
    console.error('Error saving employee:', error);
    alert('Failed to save employee.');
  }
};

// Populate form for editing
const editEmployee = (emp) => {
  isEditing.value = true;
  editId.value = emp.id;
  form.value = {
    employeeId: emp.employeeId,
    name: emp.name,
    designation: emp.designation,
    department: emp.department,
    salary: emp.salary
  };
};

// Cancel editing
const cancelEdit = () => {
  resetForm();
};

// Reset form to initial state
const resetForm = () => {
  isEditing.value = false;
  editId.value = null;
  form.value = { ...initialFormState };
};

// Delete employee
const deleteEmployee = async (id) => {
  if (confirm('Are you sure you want to delete this employee?')) {
    try {
      await axios.delete(`${API_URL}/${id}`);
      await fetchEmployees();
    } catch (error) {
      console.error('Error deleting employee:', error);
      alert('Failed to delete employee.');
    }
  }
};

onMounted(() => {
  fetchEmployees();
});
</script>

<style scoped>
.container {
  max-width: 1000px;
}
</style>
