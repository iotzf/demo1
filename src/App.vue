<script setup>
import { ref } from 'vue'; // Add this import

import IpPortInput from './components/IpPortInput.vue';

const ipPortRef = ref(null);

const getIpPort = () => {
  if (ipPortRef.value) {
    const { ip, port } = ipPortRef.value.form;
    alert(`IP: ${ip}, Port: ${port}`);
    // 这里可以添加你的业务逻辑，比如验证、提交等
  }
};
</script>

<template>
  <h1>IP+Port输入组件示例</h1>
  <IpPortInput ref="ipPortRef" />

  <!-- 可以添加一个按钮来获取输入的值 -->
  <el-button type="primary" @click="getIpPort" style="margin-top: 20px;">获取IP和端口</el-button>

</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
