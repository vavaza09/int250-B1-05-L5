<template>
  <section
    class="relative py-20 px-6 text-center overflow-hidden"
    style="background-color: #3A3054;"
  >
    <!-- Background image overlay -->
    <img
      src="../assets/bg-boost-desktop.svg"
      alt=""
      aria-hidden="true"
      class="absolute inset-0 w-full h-full object-cover hidden md:block"
    />
    <img
      src="../assets/bg-boost-mobile.svg"
      alt=""
      aria-hidden="true"
      class="absolute inset-0 w-full h-full object-cover md:hidden"
    />

    <!-- Content -->
    <div class="relative z-10 flex flex-col items-center gap-6">
      <h2 class="text-3xl lg:text-4xl font-bold text-white">
        Boost your links today
      </h2>
      <a
        href="#"
        class="inline-block bg-[#2BD0D0] text-white font-bold text-lg px-10 py-3 rounded-full hover:opacity-80 transition-opacity"
      >
        Get Started
      </a>
    </div>
  </section>
</template>
