<script setup>
import { ref } from 'vue'
const shortenedLinks = ref([{original: "https://www.facebook.com", shortened: "https://www.face"}, {original: "https://www.instagram.com/", shortened: "https://www.ig"}, {original: "https://www.youtube.com/", shortened: "https://www.you"} ])
</script>

<template>
  <section class="bg-[#EFF1F7] px-6 pt-20 pb-16 lg:px-12 -mt-20">
    <div class="max-w-4xl mx-auto">
      <!-- Shorten form card -->
      <div class="relative rounded-xl p-6 md:p-10 mb-6 overflow-hidden bg-[#3A3054]">
        <!-- Background images -->
        <img
          src="../assets/bg-shorten-desktop.svg"
          alt=""
          aria-hidden="true"
          class="absolute inset-0 w-full h-full object-cover hidden md:block"
        />
        <img
          src="../assets/bg-shorten-mobile.svg"
          alt=""
          aria-hidden="true"
          class="absolute inset-0 w-full h-full object-cover md:hidden"
        />

        <!-- Form (above the bg images) -->
        <form @submit.prevent="handleShorten" class="relative z-10 flex flex-col md:flex-row gap-4">
          <!-- URL input -->
          <div class="flex-1 flex flex-col bg-white rounded-lg">
            <input
              v-model="url"
              type="text"
              placeholder="Shorten a link here..."
              class="w-full px-6 py-3 rounded-lg text-yellow-500 font-medium focus:outline-none text-base"
            />
          </div>
          <!-- Submit button -->
          <button
            type="submit"
            class="bg-[#2BD0D0] text-white font-bold text-base px-8 py-3 rounded-lg hover:opacity-80 transition-opacity whitespace-nowrap"
          >
            Shorten It!
          </button>
        </form>
      </div>

      <!-- Shortened link results -->
      <div class="flex flex-col gap-4">
        <div
          v-for="(item, index) in shortenedLinks"
          :key="index"
          class="bg-white rounded-lg overflow-hidden"
        >
          <div class="flex flex-col md:flex-row text-center md:text-left md:items-center md:justify-between gap-2 p-4">
            <!-- Original URL -->
            <p class="text-[#35323E] font-medium truncate md:flex-1 border-b border-gray-200 pb-3 md:border-b-0 md:pb-0">
              {{ item.original }}
            </p>
            <!-- Short URL + Copy button -->
            <div class="flex flex-col md:flex-row md:items-center gap-3 md:gap-4">
              <a href="#" class="text-[#2BD0D0] font-medium hover:opacity-80">{{ item.shortened }}</a>
              <button
                @click="copyLink(item, index)"
                class="w-full md:w-auto text-white font-bold text-sm px-6 py-2 rounded-lg transition-colors"
                :class="copiedIndex === index ? 'bg-[#3A3054]' : 'bg-[#2BD0D0] hover:opacity-80'"
              >
                {{ copiedIndex === index ? 'Copied!' : 'Copy' }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>


