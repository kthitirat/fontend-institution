<template>
  <footer class="bg-gradient-to-b from-[#dca6b7] to-[#cf97aa] text-[#fffafc]">
    <div class="mx-auto max-w-6xl px-6 py-12 lg:px-8 lg:py-14">
      <div class="grid grid-cols-1 gap-12 lg:grid-cols-12 lg:gap-10">
        <!-- Left block -->
        <div class="lg:col-span-4">
          <div class="mb-7 flex items-start gap-4">
            <img
              src="../assets/images/logo.png"
              alt="logo"
              class="h-16 w-16 shrink-0 object-contain lg:h-20 lg:w-20"
            />

         <div class="leading-snug">
            <h2 class="text-base font-bold text-white md:text-lg lg:text-xl">
                มหาวิทยาลัยราชภัฏ
            </h2>
            <h2 class="text-base font-bold text-white md:text-lg lg:text-xl">
                พระนครศรีอยุธยา
            </h2>

            <p class="mt-1 text-sm font-semibold uppercase tracking-wide text-[#fff7fa] md:text-base">
                PHRANAKHON SI
            </p>
            <p class="text-sm font-semibold uppercase tracking-wide text-[#fff7fa] md:text-base">
                AYUTTHAYA RAJABHAT
            </p>
            <p class="text-sm font-semibold uppercase tracking-wide text-[#fff7fa] md:text-base">
                UNIVERSITY
            </p>
            </div>
          </div>

          <!-- Social -->
       <div class="mb-6 flex flex-wrap items-center gap-4">
  <a
    v-for="item in socialLinks"
    :key="item.name"
    :href="item.url"
    class="text-white transition hover:scale-105 hover:opacity-80"
    :aria-label="item.name"
    target="_blank"
    rel="noopener noreferrer"
  >
    <span class="flex h-8 w-8 items-center justify-center">
      <!-- Facebook -->
      <svg
        v-if="item.icon === 'facebook'"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="currentColor"
        class="h-7 w-7"
      >
        <path
          d="M24 12.073C24 5.405 18.627 0 12 0S0 5.405 0 12.073c0 6.019 4.388 11.01 10.125 11.927v-8.437H7.078v-3.49h3.047V9.41c0-3.022 1.792-4.693 4.533-4.693 1.312 0 2.686.236 2.686.236v2.97h-1.514c-1.491 0-1.956.93-1.956 1.885v2.265h3.328l-.532 3.49h-2.796V24C19.612 23.083 24 18.092 24 12.073z"
        />
      </svg>

      <!-- X -->
      <svg
        v-else-if="item.icon === 'x'"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="currentColor"
        class="h-7 w-7"
      >
        <path
          d="M18.901 1.153h3.68l-8.04 9.19L24 22.847h-7.406l-5.8-7.584-6.64 7.584H.474l8.6-9.83L0 1.153h7.594l5.243 6.932 6.064-6.932ZM17.61 20.644h2.039L6.486 3.24H4.298l13.312 17.404Z"
        />
      </svg>

      <!-- YouTube -->
      <svg
        v-else-if="item.icon === 'youtube'"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="currentColor"
        class="h-7 w-7"
      >
        <path
          d="M23.498 6.186a2.997 2.997 0 0 0-2.11-2.12C19.523 3.5 12 3.5 12 3.5s-7.523 0-9.388.566a2.997 2.997 0 0 0-2.11 2.12C0 8.06 0 12 0 12s0 3.94.502 5.814a2.997 2.997 0 0 0 2.11 2.12C4.477 20.5 12 20.5 12 20.5s7.523 0 9.388-.566a2.997 2.997 0 0 0 2.11-2.12C24 15.94 24 12 24 12s0-3.94-.502-5.814ZM9.75 15.568V8.432L15.818 12 9.75 15.568Z"
        />
      </svg>

      <!-- Instagram -->
      <svg
        v-else-if="item.icon === 'instagram'"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="currentColor"
        class="h-7 w-7"
      >
        <path
          d="M7.75 2h8.5A5.756 5.756 0 0 1 22 7.75v8.5A5.756 5.756 0 0 1 16.25 22h-8.5A5.756 5.756 0 0 1 2 16.25v-8.5A5.756 5.756 0 0 1 7.75 2Zm0 1.8A3.955 3.955 0 0 0 3.8 7.75v8.5a3.955 3.955 0 0 0 3.95 3.95h8.5a3.955 3.955 0 0 0 3.95-3.95v-8.5a3.955 3.955 0 0 0-3.95-3.95h-8.5Zm8.95 1.35a1.1 1.1 0 1 1 0 2.2 1.1 1.1 0 0 1 0-2.2ZM12 7a5 5 0 1 1 0 10 5 5 0 0 1 0-10Zm0 1.8A3.2 3.2 0 1 0 12 15.2 3.2 3.2 0 0 0 12 8.8Z"
        />
      </svg>

      <!-- TikTok -->
      <svg
        v-else-if="item.icon === 'tiktok'"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="currentColor"
        class="h-7 w-7"
      >
        <path
          d="M19.589 6.686a4.793 4.793 0 0 1-3.77-4.187V2h-3.193v12.138a2.727 2.727 0 1 1-2.727-2.727c.226 0 .447.028.658.08V8.261a5.938 5.938 0 0 0-.658-.036A5.92 5.92 0 1 0 15.82 14.14V8.01a7.937 7.937 0 0 0 4.658 1.5V6.686h-.889Z"
        />
      </svg>

      <!-- Mail -->
      <svg
        v-else-if="item.icon === 'mail'"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="currentColor"
        class="h-7 w-7"
      >
        <path
          d="M2.25 5.25A2.25 2.25 0 0 1 4.5 3h15A2.25 2.25 0 0 1 21.75 5.25v13.5A2.25 2.25 0 0 1 19.5 21h-15a2.25 2.25 0 0 1-2.25-2.25V5.25Zm2.318-.75 7.432 6.194 7.432-6.194H4.568Zm15.682 2.167-6.52 5.433a2.25 2.25 0 0 1-2.88 0L3.75 6.667V18.75c0 .414.336.75.75.75h15a.75.75 0 0 0 .75-.75V6.667Z"
        />
      </svg>
    </span>
  </a>
</div>

          <div class="space-y-2 text-sm font-medium leading-7 text-white/95 md:text-base">
            <p>
              Email :
              <a href="mailto:eservice@tu.ac.th" class="hover:text-[#fff1b8]">
                xxxx@aru.ac.th
              </a>
              หรือ
            </p>
            <p>
              <a href="mailto:saraban_rangsit@tu.ac.th" class="hover:text-[#fff1b8]">
                xxxx@aru.ac.th
              </a>
            </p>
          </div>
        </div>

        <!-- Right columns -->
        <div class="grid grid-cols-1 gap-8 sm:grid-cols-2 lg:col-span-8 lg:grid-cols-3 lg:gap-8">
          <div
            v-for="column in footerColumns"
            :key="column.title"
          >
            <h3 class="mb-4 text-lg font-bold text-[#f3d77c] md:text-xl">
              {{ column.title }}
            </h3>

            <ul class="space-y-3 text-sm font-medium leading-7 text-[#fffafc] md:text-base">
              <li
                v-for="link in column.links"
                :key="link.label"
              >
                <a
                  :href="link.url"
                  class="transition hover:text-[#fff1b8]"
                >
                  {{ link.label }}
                </a>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom bar -->
    <div class="bg-[#7a6670]">
      <div
        class="mx-auto flex max-w-6xl flex-col gap-3 px-6 py-4 text-sm text-white/90 lg:flex-row lg:items-center lg:justify-between lg:px-8"
      >
        <p>© {{ currentYear }} มหาวิทยาลัยราชภัฏพระนครศรีอยุธยา</p>

        <div class="flex flex-wrap gap-x-5 gap-y-2">
          <a href="#" class="transition hover:text-white">นโยบายคุ้มครองข้อมูลส่วนบุคคล</a>
          <a href="#" class="transition hover:text-white">PDPA</a>
          <a href="#" class="transition hover:text-white">ความปลอดภัยทางไซเบอร์</a>
          <a href="#" class="transition hover:text-white">แผนผังเว็บไซต์</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
const socialLinks = [
  { name: 'Facebook', icon: 'facebook', url: '#' },
  { name: 'X', icon: 'x', url: '#' },
  { name: 'YouTube', icon: 'youtube', url: '#' },
  { name: 'Instagram', icon: 'instagram', url: '#' },
  { name: 'TikTok', icon: 'tiktok', url: '#' },
  { name: 'Email', icon: 'mail', url: 'mailto:eservice@tu.ac.th' },
]

const footerColumns = [
  {
    title: 'ข้อมูลมหาวิทยาลัย',
    links: [
      { label: 'สัญลักษณ์มหาวิทยาลัย', url: '#' },
      { label: 'แผนที่และการเดินทางภายใน', url: '#' },
      { label: 'ติดต่อ', url: '#' },
     
     
    ],
  },
  {
    title: 'บริการ',
    links: [
      { label: 'นักศึกษา', url: '#' },
      { label: 'บุคลากร', url: '#' },
      { label: 'ศิษย์เก่า', url: '#' },
      { label: 'บริการประชาชน', url: '#' },
    ],
  },
  {
    title: 'ความคิดเห็นและข้อร้องเรียน',
    links: [
      { label: 'แจ้งเรื่องร้องเรียนทั่วไป', url: '#' },
      { label: 'แจ้งเรื่องร้องเรียนการทุจริตและประพฤติมิชอบ', url: '#' },
      { label: 'ช่องทางการรับฟังความคิดเห็น', url: '#' },
      { label: 'เรื่องร้องเรียน', url: '#' },
      { label: 'xxxx', url: '#' },
    ],
  },
]

const currentYear = new Date().getFullYear()
</script>