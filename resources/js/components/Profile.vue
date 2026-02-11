<template>
    <div class="min-h-screen bg-gray-50">
        <nav class="bg-white shadow">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between h-16">
                    <div class="flex">
                        <div class="flex-shrink-0 flex items-center">
                            <h1 class="text-xl font-semibold text-gray-900">Auth Demo</h1>
                        </div>
                        <div class="hidden sm:ml-6 sm:flex sm:space-x-8">
                            <router-link
                                to="/dashboard"
                                class="border-transparent text-gray-500 hover:border-gray-300 hover:text-gray-700 inline-flex items-center px-1 pt-1 border-b-2 text-sm font-medium"
                            >
                                Dashboard
                            </router-link>
                            <router-link
                                to="/profile"
                                class="border-indigo-500 text-gray-900 inline-flex items-center px-1 pt-1 border-b-2 text-sm font-medium"
                            >
                                Profile
                            </router-link>
                        </div>
                    </div>
                    <div class="flex items-center">
                        <div class="flex-shrink-0">
                            <button
                                @click="handleLogout"
                                class="relative inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md text-white bg-indigo-600 shadow-sm hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500"
                            >
                                Logout
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </nav>

        <main class="max-w-7xl mx-auto py-6 sm:px-6 lg:px-8">
            <div class="px-4 py-6 sm:px-0">
                <div class="border-4 border-dashed border-gray-200 rounded-lg p-8">
                    <h2 class="text-2xl font-bold text-gray-900 mb-6">Profile Settings</h2>
                    
                    <div v-if="successMessage" class="bg-green-50 border border-green-200 rounded-md p-4 mb-6">
                        <p class="text-sm text-green-800">{{ successMessage }}</p>
                    </div>

                    <form @submit.prevent="handleUpdateProfile" class="space-y-6">
                        <div class="bg-white shadow rounded-lg p-6">
                            <h3 class="text-lg font-medium text-gray-900 mb-4">Personal Information</h3>
                            
                            <div v-if="user" class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                                <div>
                                    <label for="name" class="block text-sm font-medium text-gray-700">
                                        Full Name
                                    </label>
                                    <div class="mt-1">
                                        <input
                                            id="name"
                                            v-model="form.name"
                                            type="text"
                                            required
                                            class="appearance-none block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm placeholder-gray-400 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
                                            :class="{ 'border-red-500': errors.name }"
                                        />
                                        <p v-if="errors.name" class="mt-1 text-sm text-red-600">{{ errors.name[0] }}</p>
                                    </div>
                                </div>

                                <div>
                                    <label for="email" class="block text-sm font-medium text-gray-700">
                                        Email Address
                                    </label>
                                    <div class="mt-1">
                                        <input
                                            id="email"
                                            v-model="form.email"
                                            type="email"
                                            required
                                            class="appearance-none block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm placeholder-gray-400 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
                                            :class="{ 'border-red-500': errors.email }"
                                        />
                                        <p v-if="errors.email" class="mt-1 text-sm text-red-600">{{ errors.email[0] }}</p>
                                    </div>
                                </div>
                            </div>
                            <div v-else class="text-sm text-gray-500">
                                Loading form data...
                            </div>

                            <div class="mt-6">
                                <button
                                    type="submit"
                                    :disabled="loading || !user"
                                    class="w-full sm:w-auto flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 disabled:opacity-50"
                                >
                                    {{ loading ? 'Updating...' : 'Update Profile' }}
                                </button>
                            </div>
                        </div>
                    </form>

                    <div class="mt-6 bg-gray-50 border border-gray-200 rounded-lg p-6">
                        <h3 class="text-lg font-medium text-gray-900 mb-4">Account Information</h3>
                        <div v-if="user" class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                            <div>
                                <p class="text-sm font-medium text-gray-500">Account ID</p>
                                <p class="text-sm text-gray-900">{{ user.id }}</p>
                            </div>
                            <div>
                                <p class="text-sm font-medium text-gray-500">Member Since</p>
                                <p class="text-sm text-gray-900">{{ formatDate(user.created_at) }}</p>
                            </div>
                            <div>
                                <p class="text-sm font-medium text-gray-500">Last Updated</p>
                                <p class="text-sm text-gray-900">{{ formatDate(user.updated_at) }}</p>
                            </div>
                            <div>
                                <p class="text-sm font-medium text-gray-500">Email Verified</p>
                                <p class="text-sm text-gray-900">{{ user.email_verified_at ? 'Yes' : 'No' }}</p>
                            </div>
                        </div>
                        <div v-else class="text-sm text-gray-500">
                            Loading user data...
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>
</template>

<script>
import api from '../api.js';

export default {
    name: 'Profile',
    data() {
        return {
            user: null,
            form: {
                name: '',
                email: ''
            },
            errors: {},
            successMessage: '',
            loading: false
        };
    },
    mounted() {
        this.getUserData();
    },
    methods: {
        async getUserData() {
            try {
                const response = await api.get('/auth/me');
                this.user = response.data.user;
                this.form.name = this.user.name;
                this.form.email = this.user.email;
            } catch (error) {
                console.error('Failed to fetch user data:', error);
            }
        },
        async handleUpdateProfile() {
            this.loading = true;
            this.errors = {};
            this.successMessage = '';

            try {
                const response = await api.put('/users/profile', this.form);
                this.user = response.data.user;
                this.successMessage = 'Profile updated successfully!';
                
                localStorage.setItem('user', JSON.stringify(this.user));
            } catch (error) {
                if (error.response?.status === 422) {
                    this.errors = error.response.data.errors;
                } else {
                    this.successMessage = 'An error occurred. Please try again.';
                }
            } finally {
                this.loading = false;
            }
        },
        async handleLogout() {
            try {
                await api.post('/auth/logout');
            } catch (error) {
                console.error('Logout error:', error);
            } finally {
                localStorage.removeItem('token');
                localStorage.removeItem('user');
                this.$router.push('/login');
            }
        },
        formatDate(dateString) {
            return new Date(dateString).toLocaleDateString();
        }
    }
}
</script>
