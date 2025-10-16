<template>
  <div class="app">
    <h1>Welcome to My Web App</h1>
    <p>Today's date: {{ formattedDate }}</p>
    <p>Calculation result: {{ sumResult }}</p>
    <div class="button-group">
      <Button type="primary" @click="handleClick">Primary Button</Button>
      <Button type="secondary">Secondary Button</Button>
    </div>
  </div>
</template>
 
<script setup lang="ts">
import { ref, onMounted } from "vue";
import { Button } from "@my-monorepo/ui";
import { formatDate, sum } from "@my-monorepo/utils";

const formattedDate = ref("");
const sumResult = ref(0);
 
onMounted(() => {
  formattedDate.value = formatDate(new Date());
  sumResult.value = sum(25, 35);
});

const handleClick = () => {
  console.log("Button clicked");
};
</script>
<style scoped>
.app {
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
