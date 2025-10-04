<!-- 
 一个.vue 文件里要写
 <template> -> html
 <script> -> JS 或者 TS
 <style> -> 样式
-->

<template>
  <!-- html -->
  <div class="app">
    <h1>你好啊!</h1>
  </div>
</template>

<script>
// JS 或者 TS
</script>

export default { name: "App" } // 组件名
<style>
.app {
  background-color: #ddd;
  box-shadow: 0 0 10px;
  border-radius: 10px;
  padding: 20px;
}
</style>
