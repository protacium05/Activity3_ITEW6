<template>
  <div id="app">
    <Login
      v-if="!currentUser && showLogin"
      :login-error="loginError"
      @login="onLogin"
      @show-register="showLogin = false"
    />
    <Registration
      v-else-if="!currentUser && !showLogin"
      @registered="onRegistered"
      @show-login="showLogin = true"
    />
    <GoldCalculator v-else @logout="onLogout" />
  </div>
</template>

<script>
import { ref, onMounted } from 'vue';
import Login from './components/Login.vue';
import Registration from './components/Registration.vue';
import GoldCalculator from './components/GoldCalculator.vue';

const STORAGE_KEY = 'gold-calc-users';

export default {
  name: 'App',
  components: {
    Login,
    Registration,
    GoldCalculator
  },
  setup() {
    const currentUser = ref(null);
    const showLogin = ref(true);
    const loginError = ref('');
    const users = ref([]);

    function loadUsers() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) users.value = JSON.parse(raw);
        else users.value = [];
      } catch {
        users.value = [];
      }
    }

    function saveUsers() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(users.value));
    }

    function onRegistered(user) {
      const existing = users.value.find(u => u.email.toLowerCase() === user.email.toLowerCase());
      if (existing) {
        existing.fullName = user.fullName;
        existing.password = user.password;
      } else {
        users.value.push({
          fullName: user.fullName,
          email: user.email.toLowerCase(),
          password: user.password
        });
      }
      saveUsers();
      currentUser.value = { fullName: user.fullName, email: user.email };
      loginError.value = '';
    }

    function onLogin({ email, password }) {
      loginError.value = '';
      const normalized = email.toLowerCase().trim();
      const user = users.value.find(u => u.email === normalized);
      if (!user || user.password !== password) {
        loginError.value = 'Invalid email or password.';
        return;
      }
      currentUser.value = { fullName: user.fullName, email: user.email };
      loginError.value = '';
    }

    function onLogout() {
      currentUser.value = null;
      showLogin.value = true;
      loginError.value = '';
    }

    onMounted(() => {
      loadUsers();
    });

    return {
      currentUser,
      showLogin,
      loginError,
      onRegistered,
      onLogin,
      onLogout
    };
  }
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
  background: linear-gradient(135deg, #e8f5e9 0%, #c8e6c9 50%, #fff9c4 100%);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}
</style>
