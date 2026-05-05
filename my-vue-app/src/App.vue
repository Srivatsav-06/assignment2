<template>
  <div id="app">
    <EmployeeManager />
  </div>
</template>

<script>
import EmployeeManager from './components/EmployeeManager.vue'

export default {
  name: 'App',
  components: {
    EmployeeManager
  }
}
</script>

<style>
/* We are using Bootstrap for styling */
body {
  background-color: #f8f9fa;
}
</style>
