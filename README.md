<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ramaya World School — Student Portal</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* Full-page school building background (img 2) */
    body.school-bg {
      background-image: linear-gradient(rgba(15, 23, 42, 0.58), rgba(15, 23, 42, 0.68)), url('1000236500.png');
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      min-height: 100vh;
    }

    /* Crest watermark behind the registration form's fields (img 1) */
    .form-fields-watermark {
      position: relative;
      overflow: hidden;
      border-radius: 0.75rem;
    }

    .form-fields-watermark::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: url('1000236502.jpg');
      background-repeat: no-repeat;
      background-position: center;
      background-size: min(72%, 340px);
      opacity: 0.13;
      pointer-events: none;
      z-index: 0;
    }

    .form-fields-content {
      position: relative;
      z-index: 1;
    }

    /* Subtle translucent inputs so the watermark stays visible without hurting readability */
    .watermark-input {
      background-color: rgba(255, 255, 255, 0.88) !important;
      backdrop-filter: blur(2px);
    }
  </style>
</head>
<body class="school-bg font-sans text-slate-800 antialiased py-8 px-4 sm:px-6">
  <!-- Toast notification -->
  <div id="toast" class="fixed top-5 right-5 z-50 hidden max-w-sm rounded-xl px-4 py-3 text-sm font-medium text-white shadow-xl transition-all duration-300"></div>

  <div class="mx-auto max-w-2xl">
    <!-- Top Header Card with Img 1 as Logo -->
    <div class="mb-5 rounded-2xl bg-white/95 backdrop-blur-md p-5 sm:p-6 shadow-2xl border border-white/60 flex flex-col sm:flex-row items-center gap-4 text-center sm:text-left">
      <img
        src="1000236502.jpg"
        alt="Ramaya World School Logo"
        class="h-24 w-24 rounded-2xl object-contain bg-white p-1.5 shadow-md border border-slate-200 shrink-0"
      />
      <div class="flex-1">
        <p class="text-xs font-bold uppercase tracking-widest text-blue-700">Student Registration &amp; Profile Portal</p>
        <h1 class="text-2xl sm:text-3xl font-extrabold text-slate-900 tracking-tight">Ramaya World School</h1>
        <p class="text-xs sm:text-sm text-slate-600 mt-0.5">Dehra, Kangra (H.P.) • Student Details &amp; Interests Registration</p>
      </div>
    </div>

    <!-- Main Portal Card -->
    <div class="rounded-2xl bg-white/95 backdrop-blur-md shadow-2xl border border-white/60 overflow-hidden">
      <!-- Tabs -->
      <div class="grid grid-cols-2 border-b border-slate-200 bg-slate-50/90">
        <button
          type="button"
          id="tab-register"
          onclick="switchTab('register')"
          class="py-3.5 text-sm font-bold text-blue-800 border-b-2 border-blue-700 bg-white transition"
        >
          Student Registration
        </button>
        <button
          type="button"
          id="tab-login"
          onclick="switchTab('login')"
          class="py-3.5 text-sm font-semibold text-slate-600 border-b-2 border-transparent hover:text-slate-900 transition"
        >
          Student Login
        </button>
      </div>

      <!-- TAB 1: STUDENT REGISTRATION -->
      <div id="view-register" class="p-5 sm:p-7">
        <div class="mb-4">
          <h2 class="text-xl font-bold text-slate-900">New Student Registration</h2>
          <p class="text-sm text-slate-600">Fill in student details, parent information, and interests.</p>
        </div>

        <div id="register-alert" class="hidden mb-4 rounded-xl px-4 py-3 text-sm font-medium"></div>

        <!-- Crest watermark behind form fields -->
        <div class="form-fields-watermark p-3 sm:p-4 border border-slate-200/80 bg-white/60">
          <form id="register-form" onsubmit="handleRegister(event)" class="form-fields-content space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">Full Name *</label>
                <input
                  type="text"
                  id="reg-fullName"
                  required
                  placeholder="Enter student full name"
                  class="watermark-input w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
                />
              </div>

              <div>
                <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">Date of Birth *</label>
                <input
                  type="date"
                  id="reg-dob"
                  required
                  class="watermark-input w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
                />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">Gender *</label>
                <select
                  id="reg-gender"
                  required
                  class="watermark-input w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
                >
                  <option value="" disabled selected>Select gender</option>
                  <option value="Male">Male</option>
                  <option value="Female">Female</option>
                  <option value="Other">Other</option>
                </select>
              </div>

              <div>
                <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">Class / Grade *</label>
                <select
                  id="reg-grade"
                  required
                  class="watermark-input w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
                >
                  <option value="" disabled selected>Select class (1–12)</option>
                  <option value="Class 1">Class 1</option>
                  <option value="Class 2">Class 2</option>
                  <option value="Class 3">Class 3</option>
                  <option value="Class 4">Class 4</option>
                  <option value="Class 5">Class 5</option>
                  <option value="Class 6">Class 6</option>
                  <option value="Class 7">Class 7</option>
                  <option value="Class 8">Class 8</option>
                  <option value="Class 9">Class 9</option>
                  <option value="Class 10">Class 10</option>
                  <option value="Class 11">Class 11</option>
                  <option value="Class 12">Class 12</option>
                </select>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">Parent / Guardian Name *</label>
                <input
                  type="text"
                  id="reg-parentName"
                  required
                  placeholder="Enter parent or guardian name"
                  class="watermark-input w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
                />
              </div>

              <div>
                <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">Mobile Number *</label>
                <input
                  type="tel"
                  id="reg-phone"
                  required
                  placeholder="Enter 10-digit mobile number"
                  class="watermark-input w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
                />
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">Interests / Hobbies *</label>
              <input
                type="text"
                id="reg-interests"
                required
                placeholder="e.g., Cricket, Painting, Music, Reading, Coding"
                class="watermark-input w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
              />
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">E-mail *</label>
                <input
                  type="email"
                  id="reg-email"
                  required
                  placeholder="student@example.com"
                  class="watermark-input w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
                />
              </div>

              <div>
                <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">Password *</label>
                <input
                  type="password"
                  id="reg-password"
                  required
                  minlength="4"
                  placeholder="Create a password"
                  class="watermark-input w-full rounded-lg border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
                />
              </div>
            </div>

            <button
              type="submit"
              id="reg-submit-btn"
              class="w-full rounded-xl bg-blue-700 hover:bg-blue-800 active:scale-[0.99] py-3 px-5 text-sm font-bold text-white shadow-md transition flex items-center justify-center gap-2"
            >
              <span id="reg-btn-text">Submit Registration</span>
              <span id="reg-spinner" class="hidden h-4 w-4 animate-spin rounded-full border-2 border-white border-t-transparent"></span>
            </button>
          </form>
        </div>
      </div>

      <!-- TAB 2: STUDENT LOGIN & PROFILE -->
      <div id="view-login" class="hidden p-5 sm:p-7">
        <div id="login-form-box">
          <div class="mb-4">
            <h2 class="text-xl font-bold text-slate-900">Student Login</h2>
            <p class="text-sm text-slate-600">Sign in with your registered email and password to view your profile.</p>
          </div>

          <div id="login-alert" class="hidden mb-4 rounded-xl px-4 py-3 text-sm font-medium"></div>

          <form id="login-form" onsubmit="handleLogin(event)" class="space-y-4">
            <div>
              <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">E-mail *</label>
              <input
                type="email"
                id="login-email"
                required
                placeholder="student@example.com"
                class="w-full rounded-lg border border-slate-300 bg-white px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
              />
            </div>

            <div>
              <label class="block text-xs font-semibold uppercase tracking-wide text-slate-700 mb-1">Password *</label>
              <input
                type="password"
                id="login-password"
                required
                placeholder="Enter your password"
                class="w-full rounded-lg border border-slate-300 bg-white px-3.5 py-2.5 text-sm text-slate-900 focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
              />
            </div>

            <button
              type="submit"
              id="login-submit-btn"
              class="w-full rounded-xl bg-blue-700 hover:bg-blue-800 active:scale-[0.99] py-3 px-5 text-sm font-bold text-white shadow-md transition flex items-center justify-center gap-2"
            >
              <span id="login-btn-text">Sign In</span>
              <span id="login-spinner" class="hidden h-4 w-4 animate-spin rounded-full border-2 border-white border-t-transparent"></span>
            </button>
          </form>
        </div>

        <!-- Student Profile Card (shown after login) -->
        <div id="profile-card" class="hidden">
          <div class="flex items-center justify-between border-b border-slate-200 pb-4 mb-5">
            <div class="flex items-center gap-3">
              <img src="1000236502.jpg" alt="School Logo" class="h-12 w-12 rounded-lg object-contain border border-slate-200 bg-white p-0.5" />
              <div>
                <h2 id="prof-fullName" class="text-xl font-bold text-slate-900"></h2>
                <p id="prof-grade" class="text-xs font-semibold uppercase tracking-wider text-blue-700"></p>
              </div>
            </div>
            <button
              type="button"
              onclick="handleLogout()"
              class="rounded-lg border border-slate-300 bg-white px-3.5 py-2 text-xs font-bold text-slate-700 hover:bg-slate-100 transition"
            >
              Logout
            </button>
          </div>

          <dl class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 text-sm">
            <div class="rounded-xl bg-slate-50 p-3.5 border border-slate-200/80">
              <dt class="text-xs font-semibold uppercase text-slate-500">Date of Birth</dt>
              <dd id="prof-dob" class="mt-1 font-semibold text-slate-900"></dd>
            </div>
            <div class="rounded-xl bg-slate-50 p-3.5 border border-slate-200/80">
              <dt class="text-xs font-semibold uppercase text-slate-500">Gender</dt>
              <dd id="prof-gender" class="mt-1 font-semibold text-slate-900"></dd>
            </div>
            <div class="rounded-xl bg-slate-50 p-3.5 border border-slate-200/80">
              <dt class="text-xs font-semibold uppercase text-slate-500">Parent / Guardian Name</dt>
              <dd id="prof-parentName" class="mt-1 font-semibold text-slate-900"></dd>
            </div>
            <div class="rounded-xl bg-slate-50 p-3.5 border border-slate-200/80">
              <dt class="text-xs font-semibold uppercase text-slate-500">Mobile Number</dt>
              <dd id="prof-phone" class="mt-1 font-semibold text-slate-900"></dd>
            </div>
            <div class="rounded-xl bg-slate-50 p-3.5 border border-slate-200/80 sm:col-span-2">
              <dt class="text-xs font-semibold uppercase text-slate-500">Interests / Hobbies</dt>
              <dd id="prof-interests" class="mt-1 font-semibold text-slate-900"></dd>
            </div>
            <div class="rounded-xl bg-slate-50 p-3.5 border border-slate-200/80 sm:col-span-2">
              <dt class="text-xs font-semibold uppercase text-slate-500">E-mail</dt>
              <dd id="prof-email" class="mt-1 font-semibold text-slate-900"></dd>
            </div>
          </dl>
        </div>
      </div>
    </div>
  </div>

  <script>
    const SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbxRdC4bSL8JdBLIcDbLVzpABG-r7heh9OjssaDRHGGfUhfeH9cxi6CteE_gN1QoVVEN/exec';

    function showToast(message, isError = false) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.className = `fixed top-5 right-5 z-50 max-w-sm rounded-xl px-4 py-3 text-sm font-medium text-white shadow-xl transition-all duration-300 ${
        isError ? 'bg-red-600' : 'bg-emerald-600'
      }`;
      toast.classList.remove('hidden');
      setTimeout(() => {
        toast.classList.add('hidden');
      }, 3500);
    }

    function setAlert(elementId, message, type) {
      const el = document.getElementById(elementId);
      el.textContent = message;
      el.className = `mb-4 rounded-xl px-4 py-3 text-sm font-medium ${
        type === 'error'
          ? 'bg-red-50 text-red-700 border border-red-200'
          : 'bg-emerald-50 text-emerald-800 border border-emerald-200'
      }`;
      el.classList.remove('hidden');
    }

    function hideAlert(elementId) {
      const el = document.getElementById(elementId);
      el.classList.add('hidden');
    }

    function switchTab(tab) {
      const isRegister = tab === 'register';
      document.getElementById('view-register').classList.toggle('hidden', !isRegister);
      document.getElementById('view-login').classList.toggle('hidden', isRegister);

      const regBtn = document.getElementById('tab-register');
      const loginBtn = document.getElementById('tab-login');

      if (isRegister) {
        regBtn.className = 'py-3.5 text-sm font-bold text-blue-800 border-b-2 border-blue-700 bg-white transition';
        loginBtn.className = 'py-3.5 text-sm font-semibold text-slate-600 border-b-2 border-transparent hover:text-slate-900 transition';
      } else {
        loginBtn.className = 'py-3.5 text-sm font-bold text-blue-800 border-b-2 border-blue-700 bg-white transition';
        regBtn.className = 'py-3.5 text-sm font-semibold text-slate-600 border-b-2 border-transparent hover:text-slate-900 transition';
      }
    }

    function setLoading(prefix, loading) {
      document.getElementById(`${prefix}-submit-btn`).disabled = loading;
      document.getElementById(`${prefix}-spinner`).classList.toggle('hidden', !loading);
      document.getElementById(`${prefix}-btn-text`).textContent = loading
        ? (prefix === 'reg' ? 'Submitting...' : 'Signing in...')
        : (prefix === 'reg' ? 'Submit Registration' : 'Sign In');
    }

    async function postToScript(payload) {
      const response = await fetch(SCRIPT_URL, {
        method: 'POST',
        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
        body: JSON.stringify(payload)
      });
      return await response.json();
    }

    async function handleRegister(event) {
      event.preventDefault();
      hideAlert('register-alert');
      setLoading('reg', true);

      const payload = {
        action: 'register',
        fullName: document.getElementById('reg-fullName').value.trim(),
        dob: document.getElementById('reg-dob').value,
        gender: document.getElementById('reg-gender').value,
        grade: document.getElementById('reg-grade').value,
        parentName: document.getElementById('reg-parentName').value.trim(),
        phone: document.getElementById('reg-phone').value.trim(),
        interests: document.getElementById('reg-interests').value.trim(),
        email: document.getElementById('reg-email').value.trim(),
        password: document.getElementById('reg-password').value
      };

      try {
        const result = await postToScript(payload);
        if (result.status === 'success') {
          document.getElementById('register-form').reset();
          setAlert('register-alert', result.message || 'Registration successful!', 'success');
          showToast('Registration saved to Ramaya World School records!');
        } else {
          setAlert('register-alert', result.message || 'Could not complete registration.', 'error');
          showToast(result.message || 'Registration error', true);
        }
      } catch (err) {
        setAlert('register-alert', 'Network error while submitting form. Please try ag
