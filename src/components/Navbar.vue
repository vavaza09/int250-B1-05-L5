<template>
  <nav class="relative bg-white px-6 py-6 lg:px-12">
    <div class="flex items-center justify-between mx-auto px-20">
      <!-- Logo -->
      <a href="#" class="flex-shrink-0">
        <img src="../assets/logo.svg" alt="Shortly" class="h-8" />
      </a>

      <!-- Desktop nav links (center) -->
      <div class="hidden lg:flex items-center gap-8 flex-1 ml-10">
        <a href="#" class="text-[#9E9AA7] font-medium hover:text-[#35323E] transition-colors text-sm">Features</a>
        <a href="#" class="text-[#9E9AA7] font-medium hover:text-[#35323E] transition-colors text-sm">Pricing</a>
        <a href="#" class="text-[#9E9AA7] font-medium hover:text-[#35323E] transition-colors text-sm">Resources</a>
      </div>

      <!-- Desktop auth buttons -->
      <div class="hidden lg:flex items-center gap-6">
        <a href="#" class="text-[#9E9AA7] font-medium hover:text-[#35323E] transition-colors text-sm">Login</a>
        <a
          href="#"
          class="bg-[#2BD0D0] text-white font-medium text-sm px-6 py-2 rounded-full hover:opacity-80 transition-opacity"
        >
          Sign Up
        </a>
      </div>

      <!-- Hamburger button (mobile/tablet only) -->
      <button
        class="lg:hidden flex flex-col justify-center items-center w-8 h-8 gap-1.5 focus:outline-none"
        @click="toggleMenu"
        aria-label="Toggle menu"
      >
        <!-- Hamburger lines with transition to X -->
        <span
          class="block w-6 h-0.5 bg-[#9E9AA7] transition-all duration-300 origin-center"
          :class="isOpen ? 'rotate-45 translate-y-2' : ''"
        ></span>
        <span
          class="block w-6 h-0.5 bg-[#9E9AA7] transition-all duration-300"
          :class="isOpen ? 'opacity-0 scale-x-0' : ''"
        ></span>
        <span
          class="block w-6 h-0.5 bg-[#9E9AA7] transition-all duration-300 origin-center"
          :class="isOpen ? '-rotate-45 -translate-y-2' : ''"
        ></span>
      </button>
    </div>

    <!-- Mobile menu panel -->
    <transition
      enter-active-class="transition-all duration-300 ease-out"
      enter-from-class="opacity-0 -translate-y-4"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition-all duration-200 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-4"
    >
      <div
        v-if="isOpen"
        class="lg:hidden absolute top-full left-4 right-4 bg-[#3A3054] rounded-xl z-50 p-8 flex flex-col items-center gap-6 mt-2"
      >
        <a href="#" class="text-white font-medium text-lg hover:text-[#2BD0D0] transition-colors" @click="isOpen = false">Features</a>
        <a href="#" class="text-white font-medium text-lg hover:text-[#2BD0D0] transition-colors" @click="isOpen = false">Pricing</a>
        <a href="#" class="text-white font-medium text-lg hover:text-[#2BD0D0] transition-colors" @click="isOpen = false">Resources</a>

        <hr class="w-full border-[#9E9AA7] opacity-30" />

        <a href="#" class="text-white font-medium text-lg hover:text-[#2BD0D0] transition-colors" @click="isOpen = false">Login</a>
        <a
          href="#"
          class="bg-[#2BD0D0] text-white font-medium text-lg px-10 py-3 rounded-full hover:opacity-80 transition-opacity w-full text-center"
          @click="isOpen = false"
        >
          Sign Up
        </a>
      </div>
    </transition>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const isOpen = ref(false)

function toggleMenu() {
  isOpen.value = !isOpen.value
}
</script>
