<template>
  <div class="admin-app">
    <h1>Admin Dashboard</h1>
    <p>Server Status: {{ serverStatus }}</p>
    <p>User Count: {{ userCount }}</p>
    <p>Calculation: 100 - 45 = {{ subtractResult }}</p>
    <div class="button-group">
      <Button size="lg" type="primary" @click="refreshData">Refresh Data</Button>
      <Button type="danger" @click="showWarning">Show Warning</Button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { Button } from "@my-monorepo/ui";
import { subtract } from "@my-monorepo/utils";

const serverStatus = ref("Online");
const userCount = ref(428);
const subtractResult = ref(subtract(100, 45));

const refreshData = () => {
  // 模拟刷新数据
  userCount.value = Math.floor(Math.random() * 1000);
  console.log("Data refreshed!");
};

const showWarning = () => {
  console.log("This is a warning message!");
};
</script>

<style scoped>
.admin-app {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
}

h1 {
  color: #333;
  text-align: center;
  margin-bottom: 2rem;
}

.button-group {
  margin-top: 1rem;
  display: flex;
  gap: 1rem;
}
</style>
