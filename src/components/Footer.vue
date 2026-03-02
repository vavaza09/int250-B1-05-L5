<template>
  <footer class="bg-[#232127] px-6 py-14 lg:px-12">
    <div class="mx-auto px-4 flex flex-col md:flex-row items-center md:items-start gap-2 justify-around">
      <!-- Logo -->
      <div class="flex-shrink-0">
        <img src="../assets/logo.svg" alt="Shortly" class="h-8" />
      </div>

      <!-- Nav columns -->
      <div class="flex flex-col md:flex-row gap-10 text-center lg:text-center justify-center">
        <!-- Features -->
        <div class="flex flex-col gap-3">
          <h3 class="text-white font-bold text-sm uppercase tracking-widest mb-1">Features</h3>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">Link Shortening</a>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">Branded Links</a>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">Analytics</a>
        </div>

        <!-- Resources -->
        <div class="flex flex-col gap-3">
          <h3 class="text-white font-bold text-sm uppercase tracking-widest mb-1">Resources</h3>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">Blog</a>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">Developers</a>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">Support</a>
        </div>

        <!-- Company -->
        <div class="flex flex-col gap-3">
          <h3 class="text-white font-bold text-sm uppercase tracking-widest mb-1">Company</h3>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">About</a>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">Our Team</a>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">Careers</a>
          <a href="#" class="text-[#9E9AA7] text-sm hover:text-[#2BD0D0] transition-colors">Contact</a>
        </div>
      </div>

      <!-- Social icons -->
      <div class="flex items-center gap-6 flex-shrink-0">
        <a href="#" aria-label="Facebook" class="hover:opacity-60 transition-opacity">
          <img src="../assets/icon-facebook.svg" alt="Facebook" class="w-5 h-5" />
        </a>
        <a href="#" aria-label="Twitter" class="hover:opacity-60 transition-opacity">
          <img src="../assets/icon-twitter.svg" alt="Twitter" class="w-5 h-5" />
        </a>
        <a href="#" aria-label="Pinterest" class="hover:opacity-60 transition-opacity">
          <img src="../assets/icon-pinterest.svg" alt="Pinterest" class="w-5 h-5" />
        </a>
        <a href="#" aria-label="Instagram" class="hover:opacity-60 transition-opacity">
          <img src="../assets/icon-instagram.svg" alt="Instagram" class="w-5 h-5" />
        </a>
      </div>
    </div>
  </footer>
</template>
