<template>
  <div class="registration-container">
    <div class="registration-card">
      <div class="card-header">
        <h1>🇵🇭 Gold Calculator</h1>
        <p>Create an account to access the calculator</p>
      </div>

      <form class="registration-form" @submit.prevent="handleSubmit">
        <div class="input-group">
          <label for="fullName">Full Name</label>
          <input
            id="fullName"
            v-model.trim="form.fullName"
            type="text"
            placeholder="Enter your full name"
            required
          />
        </div>

        <div class="input-group">
          <label for="email">Email</label>
          <input
            id="email"
            v-model.trim="form.email"
            type="email"
            placeholder="Enter your email"
            required
          />
        </div>

        <div class="input-group">
          <label for="password">Password</label>
          <input
            id="password"
            v-model="form.password"
            type="password"
            placeholder="Create a password (min 6 characters)"
            required
            minlength="6"
          />
        </div>

        <div class="input-group">
          <label for="confirmPassword">Confirm Password</label>
          <input
            id="confirmPassword"
            v-model="form.confirmPassword"
            type="password"
            placeholder="Confirm your password"
            required
          />
          <span v-if="passwordMismatch" class="error-msg">Passwords do not match</span>
        </div>

        <button type="submit" class="register-btn" :disabled="passwordMismatch || submitting">
          {{ submitting ? 'Registering...' : 'Register & Continue' }}
        </button>
      </form>

      <p class="login-hint">
        Already have an account?
        <button type="button" class="link-btn" @click="$emit('showLogin')">Log in</button>
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const emit = defineEmits(['registered', 'showLogin']);

const form = ref({
  fullName: '',
  email: '',
  password: '',
  confirmPassword: ''
});

const submitting = ref(false);

const passwordMismatch = computed(() => {
  const { password, confirmPassword } = form.value;
  return confirmPassword.length > 0 && password !== confirmPassword;
});

const handleSubmit = async () => {
  if (passwordMismatch.value) return;
  submitting.value = true;
  // Simulate a short delay (e.g. API call)
  await new Promise(r => setTimeout(r, 500));
  submitting.value = false;
  emit('registered', { ...form.value });
};
</script>

<style scoped>
.registration-container {
  width: 100%;
  max-width: 440px;
  margin: 0 auto;
}

.registration-card {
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

.registration-form {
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

.register-btn {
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

.register-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(26, 95, 42, 0.35);
}

.register-btn:active:not(:disabled) {
  transform: translateY(0);
}

.register-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.login-hint {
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
