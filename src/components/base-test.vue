<template>
  <div class="jupyter-cell">
    <h2>Jupyter Lab 控制台</h2>

    <ul class="config-list">
      <li>
        <span class="label">启动命令:</span>
        <code
          >jupyter lab --NotebookApp.allow_origin='http://localhost:5173'
          --no-browser</code
        >
      </li>
      <li>
        <span class="label">服务器地址</span>
        <input
          type="text"
          v-model="baseUrl"
          placeholder="请输入 Jupyter 服务器地址"
        />
      </li>
      <li>
        <span class="label">Token</span>
        <input type="text" v-model="token" placeholder="请输入 Jupyter 令牌" />
      </li>
      <li>
        <span class="label">使用内核</span>
        <input type="text" v-model="target" placeholder="请输入 使用内核" />
      </li>
      <li style="display: flex; align-items: center; justify-content: center">
        <button @click="connect" :disabled="isInitializing">
          {{ isInitializing ? "连接中..." : "开始连接" }}
        </button>
        <div v-if="statusMessage" class="status">
          {{ statusMessage }}
        </div>
      </li>
    </ul>

    <h2 style="text-align: left">input</h2>
    <textarea
      v-model="code"
      placeholder="输入 Python 代码"
      :disabled="isInitializing"
    ></textarea>

    <button @click="runCode" :disabled="!kernel || isExecuting">
      {{ isExecuting ? "执行中..." : "运行" }}
    </button>

    <h2 style="text-align: left">output</h2>
    <pre class="output">{{ output }}</pre>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import {
  KernelManager,
  ServerConnection,
  type KernelMessage,
} from "@jupyterlab/services";
import type { IKernelConnection } from "@jupyterlab/services/lib/kernel/kernel";

const baseUrl = ref("http://127.0.0.1:8888");
const token = ref("d1c844fa383919b0e016d84ccb2566c0332023ca6891dc44");
const code = ref(`print("Hello JupyterLab!")`);
const output = ref("");
const statusMessage = ref("等待连接...");
const target = ref("python3");
const isInitializing = ref(false);
const isExecuting = ref(false);

let kernel: IKernelConnection;

async function connect() {
  try {
    statusMessage.value = "正在连接...";
    const settings = ServerConnection.makeSettings({
      baseUrl: baseUrl.value,
      token: token.value,
    });
    const kernelManager = new KernelManager({ serverSettings: settings });
    kernel = await kernelManager.startNew({ name: target.value });
    statusMessage.value = "连接成功！";
  } catch (error) {
    statusMessage.value = `连接失败: ${
      error instanceof Error ? error.message : String(error)
    }`;
    console.error("初始化失败:", error);
  } finally {
    isInitializing.value = false;
  }
}

async function runCode() {
  if (!kernel) {
    statusMessage.value = "错误: 内核未连接";
    return;
  }

  isExecuting.value = true;
  output.value = "";
  statusMessage.value = "执行中...";

  try {
    const future = kernel.requestExecute({ code: code.value });

    future.onIOPub = (msg: KernelMessage.IIOPubMessage | any) => {
      const msgType = msg.header.msg_type;
      if (msgType === "stream") {
        output.value += msg.content.text;
      } else if (msgType === "execute_result" || msgType === "display_data") {
        output.value += msg.content.data["text/plain"] + "\n";
      } else if (msgType === "error") {
        output.value += `${msg.content.ename}: ${msg.content.evalue}\n`;
        statusMessage.value = "执行出错";
      }
    };

    await future.done;
    statusMessage.value = "执行完成";
  } catch (error) {
    statusMessage.value = `执行错误: ${
      error instanceof Error ? error.message : String(error)
    }`;
    console.error("执行失败:", error);
  } finally {
    isExecuting.value = false;
  }
}
</script>

<style scoped>
.jupyter-cell {
  background: #fff;
  border-radius: 12px;
  padding: 20px;
  width: 720px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

h2 {
  margin: 0;
  color: #333;
  font-weight: 600;
  text-align: center;
}

.config-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.config-list li {
  display: flex;
  align-items: center;
  gap: 10px;
}

.label {
  min-width: 80px;
  font-weight: 500;
}

input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
  transition: all 0.2s;
}
input:focus {
  outline: none;
  border-color: #4caf50;
  box-shadow: 0 0 6px rgba(76, 175, 80, 0.3);
}

textarea {
  font-family: monospace;
  font-size: 14px;
  padding: 12px;
  border-radius: 8px;
  border: 1px solid #ccc;
  min-height: 120px;
  resize: vertical;
  transition: all 0.2s;
}
textarea:focus {
  outline: none;
  border-color: #4caf50;
  box-shadow: 0 0 6px rgba(76, 175, 80, 0.3);
}

button {
  padding: 10px 20px;
  font-size: 15px;
  font-weight: 500;
  color: #fff;
  background: linear-gradient(90deg, #4caf50, #43a047);
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
}
button:hover:not(:disabled) {
  background: linear-gradient(90deg, #43a047, #388e3c);
}
button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.status {
  font-size: 14px;
  color: #666;
}

.output {
  background: #f9f9f9;
  padding: 12px;
  border-radius: 8px;
  font-family: monospace;
  font-size: 14px;
  max-height: 200px;
  overflow-y: auto;
  white-space: pre-wrap;
  border: 1px solid #e0e0e0;
}
</style>
