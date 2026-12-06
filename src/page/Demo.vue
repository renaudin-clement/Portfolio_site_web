<script setup lang="ts">
import demo1 from '@/components/DemoCompo/demo1.vue';
import Demo2Monster from '@/components/DemoCompo/demo2Monster.vue';

</script>

<template>
      <h1> Zone Demonstration</h1>
      <demo1/>
      <div class="separateur"></div>
      <demo2-monster/>

</template>

<style scoped>

h1{
      text-align: center;
      width: 100%;
      color:#ffff;
      margin-bottom: 0;
}

.separateur{
      width: 100%;
      height: 2em;
      background-color: var(--mainOrange);
}

</style>
