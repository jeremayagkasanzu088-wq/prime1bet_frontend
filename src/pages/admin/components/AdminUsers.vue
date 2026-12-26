<!-- views/admin/AdminUsers.vue - Prime1Bet user management -->
<template>
  <div class="space-y-6">
    <!-- Stats Summary -->
    <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
      <div class="bg-[#1A1A1A] rounded-2xl border border-[#2A2A2A] p-4 hover:border-amber-500/30 transition-all duration-300">
        <p class="text-gray-400 text-sm">Total Users</p>
        <p class="text-2xl font-bold text-white">{{ manageUsersStore.totalUsers }}</p>
      </div>
      <div class="bg-[#1A1A1A] rounded-2xl border border-[#2A2A2A] p-4 hover:border-amber-500/30 transition-all duration-300">
        <p class="text-gray-400 text-sm">Active Today</p>
        <p class="text-2xl font-bold text-white">{{ activeToday }}</p>
      </div>
      <div class="bg-[#1A1A1A] rounded-2xl border border-[#2A2A2A] p-4 hover:border-amber-500/30 transition-all duration-300">
        <p class="text-gray-400 text-sm">Total Deposits</p>
        <p class="text-2xl font-bold text-amber-400">TZS {{ formatMoney(totalDeposits) }}</p>
      </div>
      <div class="bg-[#1A1A1A] rounded-2xl border border-[#2A2A2A] p-4 hover:border-amber-500/30 transition-all duration-300">
        <p class="text-gray-400 text-sm">Total Withdrawals</p>
        <p class="text-2xl font-bold text-gray-400">TZS {{ formatMoney(totalWithdrawals) }}</p>
      </div>
    </div>

    <!-- Loading State -->
    <div v-if="manageUsersStore.isLoading" class="flex justify-center py-8">
      <div class="flex items-center gap-3 text-gray-400">
        <div class="w-5 h-5 border-2 border-amber-500 border-t-transparent rounded-full animate-spin"></div>
        <span class="text-lg">Loading users...</span>
      </div>
    </div>

    <!-- Error State -->
    <div v-if="manageUsersStore.hasError" class="bg-red-500/10 border border-red-500/50 rounded-xl p-4 text-red-400">
      {{ manageUsersStore.errorMessage }}
    </div>

    <!-- Search and Filters -->
    <div class="bg-[#1A1A1A] rounded-2xl border border-[#2A2A2A] p-4">
      <div class="flex flex-wrap gap-4">
        <input 
          v-model="searchQuery"
          type="text" 
          placeholder="Search by phone number..."
          class="flex-1 px-4 py-2 rounded-lg bg-[#0D0D0D] border border-[#2A2A2A] text-white text-sm placeholder-gray-500 focus:border-amber-500/50 focus:outline-none transition-colors"
          @input="handleSearch"
        />
        <button @click="loadUsers" 
                class="px-6 py-2 bg-gradient-to-r from-amber-500 to-amber-600 text-white rounded-lg hover:from-amber-600 hover:to-amber-700 transition-all duration-300 shadow-lg shadow-amber-500/20">
          🔍 Search
        </button>
        <button @click="exportUsers" 
                class="px-6 py-2 bg-[#2A2A2A] text-gray-300 rounded-lg hover:bg-[#3A3A3A] hover:text-white transition-all duration-300">
          📊 Export CSV
        </button>
        <button @click="refreshUsers" 
                class="px-6 py-2 bg-[#2A2A2A] text-gray-300 rounded-lg hover:bg-[#3A3A3A] hover:text-white transition-all duration-300">
          🔄 Refresh
        </button>
      </div>
    </div>

    <!-- Users Table -->
    <div class="bg-[#1A1A1A] rounded-2xl border border-[#2A2A2A] overflow-hidden">
      <div class="overflow-x-auto">
        <table class="w-full min-w-[900px]">
          <thead class="bg-[#0D0D0D] sticky top-0 z-10">
            <tr>
              <th class="text-left px-6 py-4 text-gray-400 text-xs font-medium uppercase tracking-wider">User ID</th>
              <th class="text-left px-6 py-4 text-gray-400 text-xs font-medium uppercase tracking-wider">Phone Number</th>
              <th class="text-left px-6 py-4 text-gray-400 text-xs font-medium uppercase tracking-wider">Balance</th>
              <th class="text-left px-6 py-4 text-gray-400 text-xs font-medium uppercase tracking-wider">Role</th>
              <th class="text-left px-6 py-4 text-gray-400 text-xs font-medium uppercase tracking-wider">Total Bets</th>
              <th class="text-left px-6 py-4 text-gray-400 text-xs font-medium uppercase tracking-wider">Total Won</th>
              <th class="text-left px-6 py-4 text-gray-400 text-xs font-medium uppercase tracking-wider">Joined</th>
              <th class="text-left px-6 py-4 text-gray-400 text-xs font-medium uppercase tracking-wider">Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="manageUsersStore.allUsers.length === 0 && !manageUsersStore.isLoading">
              <td colspan="8" class="px-6 py-8 text-center text-gray-400">
                No users found
              </td>
            </tr>
            <tr v-for="user in manageUsersStore.allUsers" :key="user.id" 
                class="border-t border-[#2A2A2A] hover:bg-[#2A2A2A]/30 transition-all duration-200">
              <td class="px-6 py-4 text-white text-sm font-mono">{{ user.id?.slice(0, 8) }}...</td>
              <td class="px-6 py-4 text-gray-300 text-sm">{{ user.phone_number }}</td>
              <td class="px-6 py-4 text-amber-400 text-sm font-bold">TZS {{ formatMoney(user.balance) }}</td>
              <td class="px-6 py-4">
                <span class="px-3 py-1 rounded-full text-xs font-medium border"
                  :class="{
                    'bg-purple-500/15 text-purple-300 border-purple-400/30': user.role === 'SUPER_ADMIN',
                    'bg-[#168FC4]/15 text-[#35B8EA] border-[#168FC4]/30': user.role === 'ADMIN',
                    'bg-blue-500/10 text-blue-400 border-blue-500/20': user.role === 'AGENT',
                    'bg-gray-500/10 text-gray-400 border-gray-300': !user.role || user.role === 'USER'
                  }"
                >
                  {{ user.role || 'USER' }}
                </span>
              </td>
              <td class="px-6 py-4 text-white text-sm">{{ user.totalBets || 0 }}</td>
              <td class="px-6 py-4 text-amber-400 text-sm">TZS {{ formatMoney(user.totalWon || 0) }}</td>
              <td class="px-6 py-4 text-gray-500 text-sm">{{ formatDate(user.createdAt) }}</td>
              <td class="px-4 py-4 text-center">
                <button
                  @click="openActionsModal(user)"
                  class="inline-flex h-9 w-9 items-center justify-center rounded-lg text-gray-300 hover:text-white bg-[#1F1F1F] hover:bg-[#2A2A2A] border border-[#2A2A2A] transition-colors"
                  title="User actions"
                  aria-label="Open user actions"
                >
                  <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                    <circle cx="5" cy="12" r="1.8"/>
                    <circle cx="12" cy="12" r="1.8"/>
                    <circle cx="19" cy="12" r="1.8"/>
                  </svg>
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Pagination -->
    <div class="flex flex-wrap justify-between items-center gap-4">
      <p class="text-gray-500 text-sm">
        Showing {{ manageUsersStore.allUsers.length }} of {{ manageUsersStore.totalUsers }} users
      </p>
      <div class="flex gap-2">
        <button 
          @click="prevPage" 
          :disabled="manageUsersStore.pagination.offset === 0 || manageUsersStore.isLoading"
          class="px-4 py-2 bg-[#1A1A1A] border border-[#2A2A2A] rounded-lg text-gray-400 hover:text-white hover:border-amber-500/30 transition-all duration-200 disabled:opacity-50 disabled:cursor-not-allowed"
        >
          ← Previous
        </button>
        <button 
          @click="nextPage" 
          :disabled="!manageUsersStore.pagination.hasMore || manageUsersStore.isLoading"
          class="px-4 py-2 bg-[#1A1A1A] border border-[#2A2A2A] rounded-lg text-gray-400 hover:text-white hover:border-amber-500/30 transition-all duration-200 disabled:opacity-50 disabled:cursor-not-allowed"
        >
          Next →
        </button>
      </div>
    </div>

    <!-- User Actions Modal (three dots) -->
    <div
      v-if="showActionsModal && selectedUser"
      class="fixed inset-0 z-50 flex items-end sm:items-center justify-center bg-black/80 backdrop-blur-sm p-4"
      @click.self="closeActionsModal"
    >
      <div class="bg-[#1A1A1A] rounded-2xl border border-[#2A2A2A] p-5 sm:p-6 w-full max-w-sm max-h-[90vh] overflow-y-auto shadow-2xl shadow-black/50 animate-fadeIn">
        <div class="flex items-center justify-between gap-3 mb-4">
          <h3 class="text-lg font-bold text-white">User Actions</h3>
          <button @click="closeActionsModal" class="text-gray-500 hover:text-white transition-colors" aria-label="Close actions">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
            </svg>
          </button>
        </div>

        <!-- User summary -->
        <div class="bg-[#0D0D0D] border border-[#2A2A2A] rounded-xl p-3.5 mb-4">
          <div class="flex items-center justify-between gap-2">
            <p class="text-white text-sm font-semibold">{{ selectedUser.phone_number }}</p>
            <span
              class="px-2.5 py-0.5 rounded-full text-[10px] font-bold border"
              :class="{
                'bg-purple-500/15 text-purple-300 border-purple-400/30': selectedUser.role === 'SUPER_ADMIN',
                'bg-[#168FC4]/15 text-[#35B8EA] border-[#168FC4]/30': selectedUser.role === 'ADMIN',
                'bg-blue-500/10 text-blue-400 border-blue-500/20': selectedUser.role === 'AGENT',
                'bg-gray-500/10 text-gray-400 border-gray-300': !selectedUser.role || selectedUser.role === 'USER'
              }"
            >
              {{ selectedUser.role || 'USER' }}
            </span>
          </div>
          <p class="text-xs text-gray-400 mt-1.5">Balance: <span class="text-[#35B8EA] font-semibold">TZS {{ formatMoney(selectedUser.balance) }}</span></p>
        </div>

        <div class="space-y-2">
          <button
            type="button"
            @click="openDetailsFromActions(selectedUser)"
            class="w-full flex items-center gap-3 px-4 py-3 rounded-xl bg-[#0D0D0D] border border-[#2A2A2A] text-gray-200 text-sm font-semibold hover:border-[#168FC4] hover:text-white transition-colors"
          >
            <svg class="w-5 h-5 shrink-0 text-[#35B8EA]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>
            </svg>
            View Details
          </button>

          <button
            type="button"
            @click="openBalanceFromActions(selectedUser)"
            class="w-full flex items-center gap-3 px-4 py-3 rounded-xl bg-[#0D0D0D] border border-[#2A2A2A] text-gray-200 text-sm font-semibold hover:border-[#168FC4] hover:text-white transition-colors"
          >
            <svg class="w-5 h-5 shrink-0 text-[#35B8EA]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6"/>
            </svg>
            Adjust Balance
          </button>

          <template v-if="selectedUser.role === 'SUPER_ADMIN'">
            <div class="w-full flex items-center gap-3 px-4 py-3 rounded-xl bg-purple-500/10 border border-purple-400/30 text-purple-300 text-sm font-semibold cursor-not-allowed">
              <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <rect x="4" y="11" width="16" height="10" rx="2" stroke-width="2"/>
                <path stroke-linecap="round" stroke-width="2" d="M8 11V7a4 4 0 018 0v4"/>
              </svg>
              Super Admin — Protected
            </div>
          </template>
          <template v-else-if="selectedUser.id === authStore.userId">
            <div class="w-full flex items-center gap-3 px-4 py-3 rounded-xl bg-[#0D0D0D] border border-[#2A2A2A] text-gray-500 text-sm font-semibold italic cursor-not-allowed">
              This is your account
            </div>
          </template>
          <button
            v-else
            type="button"
            :disabled="roleUpdateUserId === selectedUser.id"
            @click="toggleAdminRoleFromActions(selectedUser)"
            class="w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
            :class="selectedUser.role === 'ADMIN'
              ? 'bg-amber-500/10 border border-amber-500/30 text-amber-300 hover:bg-amber-500/20 hover:text-white'
              : 'bg-[#168FC4]/10 border border-[#168FC4]/30 text-[#35B8EA] hover:bg-[#168FC4]/25 hover:text-white'"
          >
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3l7 3v5c0 4.5-3 8.2-7 10-4-1.8-7-5.5-7-10V6l7-3z"/>
            </svg>
            {{ roleUpdateUserId === selectedUser.id ? 'Saving...' : selectedUser.role === 'ADMIN' ? 'Revoke Admin Role' : 'Make Admin' }}
          </button>

          <button
            v-if="selectedUser.role !== 'SUPER_ADMIN' && selectedUser.id !== authStore.userId"
            type="button"
            @click="openDeleteFromActions(selectedUser)"
            class="w-full flex items-center gap-3 px-4 py-3 rounded-xl bg-red-500/10 border border-red-500/30 text-red-400 text-sm font-semibold hover:bg-red-500/20 hover:text-red-300 transition-colors"
          >
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/>
            </svg>
            Delete User
          </button>
        </div>
      </div>
    </div>

    <!-- User Details Modal -->
    <div v-if="showUserDetailsModal" 
         class="fixed inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-sm p-4" 
         @click.self="closeUserDetailsModal">
      <div class="bg-[#1A1A1A] rounded-2xl border border-[#2A2A2A] p-6 w-full max-w-2xl max-h-[90vh] overflow-y-auto shadow-2xl shadow-amber-500/10 animate-fadeIn">
        <!-- Header -->
        <div class="flex items-center justify-between mb-6 pb-4 border-b border-[#2A2A2A]">
          <div class="flex items-center gap-3">
            <div class="w-12 h-12 rounded-full bg-gradient-to-br from-amber-500 to-amber-600 flex items-center justify-center text-2xl">
              👤
            </div>
            <div>
              <h3 class="text-xl font-bold text-white">User Details</h3>
              <p class="text-sm text-gray-500">{{ selectedUser?.phone_number }}</p>
            </div>
          </div>
          <button @click="closeUserDetailsModal" class="text-gray-500 hover:text-amber-400 transition-colors">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
            </svg>
          </button>
        </div>

        <!-- User Info Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Left Column -->
          <div class="space-y-4">
            <div class="bg-[#0D0D0D] rounded-xl p-4 border border-[#2A2A2A]">
              <p class="text-xs text-gray-500 uppercase tracking-wider mb-1">User ID</p>
              <p class="text-white font-mono text-sm break-all">{{ selectedUser?.id }}</p>
            </div>
            
            <div class="bg-[#0D0D0D] rounded-xl p-4 border border-[#2A2A2A]">
              <p class="text-xs text-gray-500 uppercase tracking-wider mb-1">Phone Number</p>
              <p class="text-white text-sm">{{ selectedUser?.phone_number }}</p>
            </div>
            
            <div class="bg-[#0D0D0D] rounded-xl p-4 border border-[#2A2A2A]">
              <p class="text-xs text-gray-500 uppercase tracking-wider mb-1">Role</p>
              <span class="px-3 py-1 rounded-full text-xs font-medium border inline-block"
                :class="{
                  'bg-purple-500/15 text-purple-300 border-purple-400/30': selectedUser?.role === 'SUPER_ADMIN',
                  'bg-[#168FC4]/15 text-[#35B8EA] border-[#168FC4]/30': selectedUser?.role === 'ADMIN',
                  'bg-blue-500/10 text-blue-400 border-blue-500/20': selectedUser?.role === 'AGENT',
                  'bg-gray-500/10 text-gray-200 border-gray-300': !['SUPER_ADMIN', 'ADMIN', 'AGENT'].includes(selectedUser?.role)
                }"
              >
                {{ selectedUser?.role || 'USER' }}
              </span>
            </div>
            
            <div class="bg-[#0D0D0D] rounded-xl p-4 border border-[#2A2A2A]">
              <p class="text-xs text-gray-500 uppercase tracking-wider mb-1">Joined</p>
              <p class="text-white text-sm">{{ formatDate(selectedUser?.createdAt) }}</p>
            </div>
          </div>

          <!-- Right Column -->
          <div class="space-y-4">
            <div class="bg-[#0D0D0D] rounded-xl p-4 border border-[#2A2A2A]">
              <p class="text-xs text-gray-500 uppercase tracking-wider mb-1">Balance</p>
              <p class="text-2xl font-bold text-amber-400">TZS {{ formatMoney(selectedUser?.balance) }}</p>
            </div>
            
            <div class="bg-[#0D0D0D] rounded-xl p-4 border border-[#2A2A2A]">
              <p class="text-xs text-gray-500 uppercase tracking-wider mb-1">Total Bets</p>
              <p class="text-2xl font-bold text-white">{{ selectedUser?.totalBets || 0 }}</p>
            </div>
            
            <div class="bg-[#0D0D0D] rounded-xl p-4 border border-[#2A2A2A]">
              <p class="text-xs text-gray-500 uppercase tracking-wider mb-1">Total Won</p>
              <p class="text-2xl font-bold text-amber-400">TZS {{ formatMoney(selectedUser?.totalWon || 0) }}</p>
            </div>
            
            <div class="bg-[#0D0D0D] rounded-xl p-4 border border-[#2A2A2A]">
              <p class="text-xs text-gray-500 uppercase tracking-wider mb-1">Status</p>
              <span class="px-3 py-1 rounded-full text-xs font-medium border inline-block bg-amber-500/10 text-amber-400 border-amber-500/20">
                Active
              </span>
            </div>
          </div>
        </div>

        <!-- Actions -->
        <div class="mt-6 pt-4 border-t border-[#2A2A2A] flex flex-wrap gap-3">
          <button @click="openAdjustBalanceModal(selectedUser); closeUserDetailsModal()" 
                  class="flex-1 px-4 py-2 bg-gradient-to-r from-amber-500 to-amber-600 text-white rounded-lg hover:from-amber-600 hover:to-amber-700 transition-all duration-300 shadow-lg shadow-amber-500/20">
            💰 Adjust Balance
          </button>
          <button @click="closeUserDetailsModal" 
                  class="flex-1 px-4 py-2 bg-[#2A2A2A] text-gray-300 rounded-lg hover:bg-[#3A3A3A] hover:text-white transition-all duration-300">
            Close
          </button>
        </div>
      </div>
    </div>

    <!-- Adjust Balance Modal -->
    <div v-if="showBalanceModal" 
         class="fixed inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-sm" 
         @click.self="closeBalanceModal">
      <div class="bg-[#1A1A1A] rounded-2xl border border-[#2A2A2A] p-6 w-full max-w-md shadow-2xl shadow-amber-500/10 animate-fadeIn">
        <div class="flex items-center justify-between mb-4">
          <h3 class="text-xl font-bold text-white">Adjust Balance</h3>
          <button @click="closeBalanceModal" class="text-gray-500 hover:text-amber-400 transition-colors">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
            </svg>
          </button>
        </div>
        
        <p class="text-gray-400 mb-2">User: <span class="text-white">{{ selectedUser?.phone_number }}</span></p>
        <p class="text-gray-400 mb-4">Current Balance: <span class="text-amber-400 font-bold">TZS {{ formatMoney(selectedUser?.balance) }}</span></p>
        
        <div class="space-y-4">
          <select v-model="balanceAction" 
                  class="w-full px-4 py-2 rounded-lg bg-[#0D0D0D] border border-[#2A2A2A] text-white focus:border-amber-500/50 focus:outline-none transition-colors">
            <option value="add">➕ Add (Deposit)</option>
            <option value="deduct">➖ Deduct (Withdraw)</option>
            <option value="set">🎯 Set Exact Amount</option>
          </select>
          
          <input 
            v-model.number="balanceAmount"
            type="number" 
            placeholder="Enter amount..."
            class="w-full px-4 py-2 rounded-lg bg-[#0D0D0D] border border-[#2A2A2A] text-white placeholder-gray-500 focus:border-amber-500/50 focus:outline-none transition-colors"
          />
          
          <div class="flex gap-3">
            <button @click="confirmAdjustBalance" 
                    class="flex-1 py-3 bg-gradient-to-r from-amber-500 to-amber-600 text-white rounded-xl font-bold hover:from-amber-600 hover:to-amber-700 transition-all duration-300 shadow-lg shadow-amber-500/20">
              Confirm
            </button>
            <button @click="closeBalanceModal" 
                    class="flex-1 py-3 bg-[#2A2A2A] text-gray-400 rounded-xl font-bold hover:bg-[#3A3A3A] hover:text-white transition-all duration-300">
              Cancel
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Delete Confirmation Modal -->
    <div v-if="showDeleteModal" 
         class="fixed inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-sm" 
         @click.self="closeDeleteModal">
      <div class="bg-[#1A1A1A] rounded-2xl border border-red-500/30 p-6 w-full max-w-md shadow-2xl shadow-red-500/10 animate-fadeIn">
        <div class="flex items-center justify-between mb-4">
          <h3 class="text-xl font-bold text-red-400">Delete User</h3>
          <button @click="closeDeleteModal" class="text-gray-500 hover:text-red-400 transition-colors">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
            </svg>
          </button>
        </div>
        
        <p class="text-white mb-2">Are you sure you want to delete this user?</p>
        <p class="text-gray-400 mb-4">User: <span class="text-white">{{ selectedUser?.phone_number }}</span></p>
        <div class="bg-red-500/10 border border-red-500/20 rounded-lg p-3 mb-4">
          <p class="text-red-400 text-sm flex items-center gap-2">
            <span>⚠️</span> This action cannot be undone!
          </p>
        </div>
        
        <div class="flex gap-3">
          <button @click="confirmDeleteUser" 
                  class="flex-1 py-3 bg-gradient-to-r from-red-500 to-red-600 text-white rounded-xl font-bold hover:from-red-600 hover:to-red-700 transition-all duration-300 shadow-lg shadow-red-500/20">
            Delete
          </button>
          <button @click="closeDeleteModal" 
                  class="flex-1 py-3 bg-[#2A2A2A] text-gray-400 rounded-xl font-bold hover:bg-[#3A3A3A] hover:text-white transition-all duration-300">
            Cancel
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import { useManageUsersStore } from '../../../stores/manageUsersStore'
import { useAuthStore } from '../../../stores/auth/authStore'
import api from '../../../services/api'

// ── Store ──────────────────────────────────────────────────────────────────
const manageUsersStore = useManageUsersStore()
const authStore = useAuthStore()

// ── Local State ────────────────────────────────────────────────────────────
const searchQuery = ref('')
const searchTimeout = ref(null)

const activeToday = ref(0)
const totalDeposits = ref(0)
const totalWithdrawals = ref(0)

const showBalanceModal = ref(false)
const showDeleteModal = ref(false)
const showUserDetailsModal = ref(false)
const showActionsModal = ref(false)
const selectedUser = ref(null)
const balanceAction = ref('add')
const balanceAmount = ref(0)
const roleUpdateUserId = ref(null)

// ── Format Helpers ──────────────────────────────────────────────────────────
function formatMoney(n) {
  return new Intl.NumberFormat('en-TZ').format(n || 0)
}

function formatDate(d) {
  if (!d) return 'N/A'
  return new Date(d).toLocaleDateString('en-US', { 
    year: 'numeric', 
    month: 'short', 
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}

// ── Load Users ──────────────────────────────────────────────────────────────
async function loadUsers() {
  await manageUsersStore.fetchUsers({ search: searchQuery.value })
}

async function refreshUsers() {
  searchQuery.value = ''
  await manageUsersStore.resetAndFetch()
}

function handleSearch() {
  clearTimeout(searchTimeout.value)
  searchTimeout.value = setTimeout(() => {
    loadUsers()
  }, 500)
}

// ── Pagination ─────────────────────────────────────────────────────────────
async function nextPage() {
  await manageUsersStore.loadNextPage()
}

async function prevPage() {
  if (manageUsersStore.pagination.offset > 0) {
    manageUsersStore.pagination.offset = manageUsersStore.pagination.offset - manageUsersStore.pagination.limit
    await loadUsers()
  }
}

// ── Export Users ────────────────────────────────────────────────────────────
async function exportUsers() {
  try {
    const response = await api.get('/admin/users/export', {
      params: { search: searchQuery.value },
      responseType: 'blob'
    })
    
    const blob = new Blob([response.data], { type: 'text/csv' })
    const url = URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = `users_export_${new Date().toISOString().split('T')[0]}.csv`
    a.click()
    URL.revokeObjectURL(url)
  } catch (error) {
    console.error('Failed to export users:', error)
    alert('Failed to export users')
  }
}

// ── User Actions Modal (three dots) ────────────────────────────────────────
function openActionsModal(user) {
  selectedUser.value = user
  showActionsModal.value = true
}

function closeActionsModal() {
  showActionsModal.value = false
}

function openDetailsFromActions(user) {
  closeActionsModal()
  viewUserDetails(user)
}

function openBalanceFromActions(user) {
  closeActionsModal()
  openAdjustBalanceModal(user)
}

function openDeleteFromActions(user) {
  closeActionsModal()
  openDeleteModal(user)
}

async function toggleAdminRoleFromActions(user) {
  await toggleAdminRole(user)
  closeActionsModal()
}

// ── User Details Modal ────────────────────────────────────────────────────
function viewUserDetails(user) {
  selectedUser.value = user
  showUserDetailsModal.value = true
}

function closeUserDetailsModal() {
  showUserDetailsModal.value = false
  // Don't clear selected user immediately to avoid flicker
  setTimeout(() => {
    if (!showUserDetailsModal.value) {
      // Keep user for other modals
    }
  }, 300)
}

// ── Balance Modal ───────────────────────────────────────────────────────────
function openAdjustBalanceModal(user) {
  selectedUser.value = user
  balanceAmount.value = 0
  balanceAction.value = 'add'
  showBalanceModal.value = true
}

async function confirmAdjustBalance() {
  if (!selectedUser.value || !balanceAmount.value || balanceAmount.value <= 0) {
    alert('Please enter a valid amount')
    return
  }
  
  const result = await manageUsersStore.updateUserBalance(
    selectedUser.value.id,
    balanceAction.value,
    balanceAmount.value
  )
  
  if (result.success) {
    closeBalanceModal()
    alert('Balance updated successfully!')
    // Refresh users to show updated balance
    await loadUsers()
  } else {
    alert(result.message || 'Failed to update balance')
  }
}

function closeBalanceModal() {
  showBalanceModal.value = false
  setTimeout(() => {
    if (!showBalanceModal.value && !showUserDetailsModal.value) {
      // Only clear if no other modal is open
    }
  }, 300)
}

// ── Delete Modal ───────────────────────────────────────────────────────────
function openDeleteModal(user) {
  if (!user || user.role === 'SUPER_ADMIN' || user.id === authStore.userId) return
  selectedUser.value = user
  showDeleteModal.value = true
}

async function confirmDeleteUser() {
  if (!selectedUser.value) return
  if (selectedUser.value.role === 'SUPER_ADMIN') {
    alert('Super Admin cannot be deleted')
    return
  }
  
  const result = await manageUsersStore.removeUser(selectedUser.value.id)
  
  if (result.success) {
    closeDeleteModal()
    alert('User deleted successfully!')
    await loadUsers()
  } else {
    alert(result.message || 'Failed to delete user')
  }
}

function closeDeleteModal() {
  showDeleteModal.value = false
  setTimeout(() => {
    if (!showDeleteModal.value) {
      // Clean up if needed
    }
  }, 300)
}

async function applyUserRole(user, role, actionText) {
  if (!user) return
  if (user.role === 'SUPER_ADMIN') {
    alert('Super Admin cannot be revoked or changed')
    return
  }
  if (user.id === authStore.userId) {
    alert('You cannot change your own admin role')
    return
  }
  if (!window.confirm(`Are you sure you want to ${actionText} ${user.phone_number}?`)) return

  roleUpdateUserId.value = user.id
  try {
    const result = await manageUsersStore.updateUserRole(user.id, role)
    if (result.success) {
      if (user.id === authStore.userId) {
        await authStore.fetchUserProfile()
      }
      alert(`User role updated to ${role}`)
    } else {
      alert(result.message || 'Failed to update user role')
    }
  } finally {
    roleUpdateUserId.value = null
  }
}

async function toggleAdminRole(user) {
  const role = user.role === 'ADMIN' ? 'USER' : 'ADMIN'
  const actionText = role === 'ADMIN' ? 'grant admin access to' : 'remove admin access from'
  await applyUserRole(user, role, actionText)
}

// ── Lifecycle ──────────────────────────────────────────────────────────────
onMounted(() => {
  loadUsers()
})
</script>

<style scoped>
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: scale(0.95) translateY(10px);
  }
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

.animate-fadeIn {
  animation: fadeIn 0.2s ease-out forwards;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.animate-spin {
  animation: spin 1s linear infinite;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-track {
  background: #0D0D0D;
}
::-webkit-scrollbar-thumb {
  background: #2A2A2A;
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: #3A3A3A;
}

/* Button hover effects */
button {
  position: relative;
  overflow: hidden;
}

button:active {
  transform: scale(0.97);
}

/* Input focus effects */
input:focus, select:focus {
  box-shadow: 0 0 0 2px rgba(244, 63, 94, 0.1);
}

/* Modal scroll */
.max-h-\[90vh\] {
  max-height: 90vh;
}

/* Mobile responsive */
@media (max-width: 640px) {
  .grid-cols-1.md\:grid-cols-2 {
    grid-template-columns: 1fr;
  }
}
</style>