<template>
  <el-form :model="form" inline class="ip-port-form">
    <el-form-item
        label="IP地址"
        prop="ip"
        :rules="[
            { required: true, message: '请输入IP地址', trigger: 'blur' },
             {
              pattern: /^(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$|^([0-9a-fA-F]{1,4}:){7}[0-9a-fA-F]{1,4}$|^([0-9a-fA-F]{1,4}:){1,7}:$|^([0-9a-fA-F]{1,4}:){1,6}:[0-9a-fA-F]{1,4}$|^([0-9a-fA-F]{1,4}:){1,5}(?::[0-9a-fA-F]{1,4}){1,2}$|^([0-9a-fA-F]{1,4}:){1,4}(?::[0-9a-fA-F]{1,4}){1,3}$|^([0-9a-fA-F]{1,4}:){1,3}(?::[0-9a-fA-F]{1,4}){1,4}$|^([0-9a-fA-F]{1,4}:){1,2}(?::[0-9a-fA-F]{1,4}){1,5}$|^[0-9a-fA-F]{1,4}:(?:(?::[0-9a-fA-F]{1,4}){1,6})$|^:(?:(?::[0-9a-fA-F]{1,4}){1,7}|:)$|^::(?:(?::[0-9a-fA-F]{1,4}){0,5}:[0-9a-fA-F]{1,4})$/,
              message: '请输入有效的IP地址 (IPv4或IPv6)',
              trigger: 'blur'
            }
            ]">
      <el-input v-model="form.ip" placeholder="请输入IP地址" style="width: 180px;"></el-input>
    </el-form-item>

    <el-form-item label="端口" prop="port"
                  :rules="[
                      { required: true, message: '请输入端口号', trigger: 'blur' },
                      { type: 'number', min: 1, max: 65535, message: '端口号范围应在1-65535之间', trigger: 'blur' }
                      ]">
      <el-input v-model.number="form.port" type="number" placeholder="请输入端口号" style="width: 120px;"></el-input>
    </el-form-item>
  </el-form>
</template>

<script setup>
import { ref, reactive } from 'vue';

const form = reactive({
  ip: '',
  port: null
});

// 暴露表单数据，供父组件访问
defineExpose({
  form
});
</script>

<style scoped>
.ip-port-form {
  display: flex;
  align-items: center;
  gap: 10px;
}
</style>
