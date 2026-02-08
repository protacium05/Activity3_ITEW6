<template>
  <div class="login-container">
    <div class="login-card">
      <div class="card-header">
        <h1>🇵🇭 Gold Calculator</h1>
        <p>Log in to access the calculator</p>
      </div>

      <form class="login-form" @submit.prevent="handleSubmit">
        <div class="input-group">
          <label for="loginEmail">Email</label>
          <input
            id="loginEmail"
            v-model.trim="form.email"
            type="email"
            placeholder="Enter your email"
            required
          />
        </div>

        <div class="input-group">
          <label for="loginPassword">Password</label>
          <input
            id="loginPassword"
            v-model="form.password"
            type="password"
            placeholder="Enter your password"
            required
          />
          <span v-if="errorMsg || loginError" class="error-msg">{{ errorMsg || loginError }}</span>
        </div>

        <button type="submit" class="login-btn" :disabled="submitting">
          {{ submitting ? 'Logging in...' : 'Log In' }}
        </button>
      </form>

      <p class="register-link">
        Don't have an account?
        <button type="button" class="link-btn" @click="$emit('showRegister')">Register</button>
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

defineProps({
  loginError: { type: String, default: '' }
});

const emit = defineEmits(['login', 'showRegister']);

const form = ref({
  email: '',
  password: ''
});

const submitting = ref(false);
const errorMsg = ref('');

const handleSubmit = async () => {
  errorMsg.value = '';
  submitting.value = true;
  await new Promise(r => setTimeout(r, 300));
  submitting.value = false;
  emit('login', { email: form.value.email.trim(), password: form.value.password });
};
</script>

<style scoped>
.login-container {
  width: 100%;
  max-width: 440px;
  margin: 0 auto;
}

.login-card {
  background: white;
  border-radius: 20px;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.12);
  overflow: hidden;
  border: 2px solid rgba(218, 165, 32, 0.4);
}

.card-header {
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 50%, #1a5f2a 100%);
  color: #fff;
  padding: 28px 24px;
  text-align: center;
  border-bottom: 4px solid #DAA520;
}

.card-header h1 {
  font-size: 26px;
  margin-bottom: 6px;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}

.card-header p {
  font-size: 15px;
  opacity: 0.95;
}

.login-form {
  padding: 28px 24px;
}

.input-group {
  margin-bottom: 20px;
}

.input-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #1a5f2a;
  font-size: 15px;
}

.input-group input {
  width: 100%;
  padding: 14px 16px;
  border: 2px solid #c8e6c9;
  border-radius: 10px;
  font-size: 16px;
  background: #f1f8e9;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.input-group input:focus {
  outline: none;
  border-color: #DAA520;
  box-shadow: 0 0 0 3px rgba(218, 165, 32, 0.2);
}

.input-group input::placeholder {
  color: #81c784;
}

.error-msg {
  display: block;
  margin-top: 6px;
  font-size: 13px;
  color: #c62828;
}

.login-btn {
  width: 100%;
  padding: 16px;
  margin-top: 8px;
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 100%);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  border-bottom: 3px solid #DAA520;
}

.login-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(26, 95, 42, 0.35);
}

.login-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.register-link {
  text-align: center;
  padding: 16px 24px 24px;
  font-size: 14px;
  color: #1a5f2a;
}

.link-btn {
  background: none;
  border: none;
  color: #DAA520;
  font-weight: bold;
  cursor: pointer;
  text-decoration: underline;
  padding: 0 4px;
}

.link-btn:hover {
  color: #b8860b;
}
</style>
