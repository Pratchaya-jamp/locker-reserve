<script setup>
import { ref } from 'vue'

const lockers = ref([
  { id: 1, status: 'available' },
  { id: 2, status: 'available' },
  { id: 3, status: 'unavailable' },
  { id: 4, status: 'available' },
  { id: 5, status: 'available' },
  { id: 6, status: 'available' },
  { id: 7, status: 'unavailable' },
  { id: 8, status: 'available' },
  { id: 9, status: 'available' },
])

const selectedLocker = ref(null)
const studentId = ref('')

function selectLocker(locker) {
  if (locker.status === 'unavailable') return
  if (selectedLocker.value === locker.id) {
    selectedLocker.value = null
  } else {
    selectedLocker.value = locker.id
  }
}

function bookLocker() {
  if (!studentId.value || !selectedLocker.value) return
  alert(`จองตู้ที่ ${selectedLocker.value} สำหรับรหัส ${studentId.value} สำเร็จ!`)

  const bookedLocker = lockers.value.find(l => l.id === selectedLocker.value)
  if (bookedLocker) {
    bookedLocker.status = 'unavailable'
  }

  selectedLocker.value = null
  studentId.value = ''
}

function getLockerClass(locker) {
  if (selectedLocker.value === locker.id) {
    return 'bg-blue-600 text-white border-blue-700 scale-110 shadow-lg'
  }
  if (locker.status === 'unavailable') {
    return 'bg-gray-100 text-gray-400 border-gray-200 cursor-not-allowed' 
  }
  return 'border-gray-300 text-gray-500 hover:bg-blue-50 hover:border-blue-400 hover:text-blue-600 group-hover:scale-105'
}
</script>

<template>
  <div class="flex min-h-screen items-center justify-center bg-gray-50 p-4">
    <div class="w-full max-w-lg rounded-2xl bg-white p-8 shadow-xl transition-all">
      
      <h1 class="mb-8 text-center text-3xl font-bold text-gray-800">
        เลือกตู้ล็อกเกอร์
      </h1>

      <div class="grid grid-cols-3 gap-5">
        <button
          v-for="locker in lockers"
          :key="locker.id"
          @click="selectLocker(locker)"
          :disabled="locker.status === 'unavailable'"
          class="group relative aspect-square rounded-xl border-2 flex flex-col items-center justify-center text-xl transition-all duration-300 ease-in-out transform focus:outline-none overflow-hidden"
          :class="getLockerClass(locker)"
        >
          <svg class="w-10 h-10 mb-1" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect x="3" y="2" width="18" height="20" rx="4" stroke="currentColor" stroke-width="2"/>
            <circle cx="12" cy="11" r="3" stroke="currentColor" stroke-width="2"/>
            <circle cx="12" cy="11" r="0.5" fill="currentColor"/>
            <path d="M12 8V6C12 5.44772 12.4477 5 13 5H11C11.5523 5 12 5.44772 12 6V8Z" fill="currentColor"/>
          </svg>
          
          <span class="font-bold">{{ locker.id }}</span>
          
          <span v-if="locker.status === 'unavailable'" 
                class="absolute inset-0 flex items-center justify-center bg-gray-600 bg-opacity-70 text-white text-xs font-semibold rounded-xl">
            ไม่ว่าง
          </span>
        </button>
      </div>

      <Transition
        enter-active-class="transition-all duration-500 ease-out"
        enter-from-class="opacity-0 transform -translate-y-4 max-h-0"
        enter-to-class="opacity-100 transform translate-y-0 max-h-96"
        leave-active-class="transition-all duration-300 ease-in"
        leave-from-class="opacity-100 transform translate-y-0 max-h-96"
        leave-to-class="opacity-0 transform -translate-y-4 max-h-0"
      >
        <div v-if="selectedLocker" class="mt-8 overflow-hidden">
          
          <h2 class="mb-4 text-center text-xl font-semibold text-gray-700">
            คุณเลือกตู้ที่: <span class="text-blue-600">{{ selectedLocker }}</span>
          </h2>
          
          <div>
            <label for="studentId" class="mb-2 block text-sm font-medium text-gray-600">
              รหัสนักศึกษา
            </label>
            <input
              type="text"
              id="studentId"
              v-model="studentId"
              placeholder="กรอกรหัสนักศึกษา 10 หลัก"
              class="w-full rounded-lg border border-gray-300 px-4 py-3 text-gray-900 transition-all duration-200 focus:border-transparent focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <button
            @click="bookLocker"
            :disabled="!studentId"
            class="mt-6 w-full rounded-lg bg-blue-600 px-4 py-3 text-base font-bold text-white transition-all duration-300 ease-in-out transform hover:scale-[1.02] hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 disabled:cursor-not-allowed disabled:bg-gray-400 disabled:hover:scale-100"
          >
            ยืนยันการจอง
          </button>

        </div>
      </Transition>

    </div>
  </div>
</template>

<style scoped>
.group:hover .absolute {
  opacity: 1;
}
</style>
