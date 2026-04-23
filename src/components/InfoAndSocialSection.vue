<template>
  <section class="mt-10 px-4 pb-10 lg:px-8">
    <div class="mx-auto max-w-7xl">
      <!-- <div class="mb-4">
        <h2 class="text-2xl font-bold text-[#7c3f59]">แบนเนอร์ประชาสัมพันธ์</h2>
        <p class="mt-1 text-sm text-slate-500">
          พื้นที่สำหรับแสดงป้ายประชาสัมพันธ์ งานประเมิน และข้อมูลสำคัญ
        </p>
      </div> -->

      <div class="grid grid-cols-1 gap-5 sm:grid-cols-2 xl:grid-cols-4">
        <a
          v-for="item in promoBanners"
          :key="item.id"
          href="#"
          class="group relative block overflow-hidden rounded-[24px] bg-white shadow-sm ring-1 ring-[#ead8e1] transition hover:-translate-y-1 hover:shadow-md"
        >
          <div class="relative aspect-[4/5] overflow-hidden">
            <!-- background image -->
            <img
              :src="item.image"
              :alt="item.title"
              class="absolute inset-0 h-full w-full object-cover transition duration-500 group-hover:scale-105"
            />

            <!-- pink overlay -->
            <div class="absolute inset-0 bg-gradient-to-br from-[#f2d8e2]/92 via-[#ebcfd9]/88 to-[#e5c3d1]/92"></div>

            <!-- decoration -->
            <div class="absolute left-0 top-0 h-full w-full bg-[radial-gradient(circle_at_top_left,_rgba(255,255,255,0.28),_transparent_35%),radial-gradient(circle_at_bottom_right,_rgba(255,255,255,0.22),_transparent_28%)]"></div>

    

            <!-- content -->
            <div class="absolute inset-0 z-20 flex items-end">
              <div class="w-full p-5">
                <h3 class="max-w-[90%] text-2xl font-bold leading-tight text-[#6b3f55]">
                  {{ item.title }}
                </h3>
                <p class="mt-2 text-base font-medium text-[#7b5668]">
                  {{ item.subtitle }}
                </p>
              </div>
            </div>
          </div>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
const promoBanners = [
  {
    id: 1,  
    title: 'xxxxx',
    subtitle: 'สถาบันวิจัยและพัฒนา', 
    image: 'https://placehold.co/900x700/F2D7E2/8B5E74',
  },
  {
    id: 2,   
    title: 'แบบประเมินความพึงพอใจ',
    subtitle: 'xxxxx',      
    image: 'https://placehold.co/900x700/EFD1DE/8B5E74',
  },
  {
    id: 3,   
    title: 'ผลประเมินความพึงพอใจ',
    subtitle: 'xxxxx',     
    image: 'https://placehold.co/900x700/ECCFDA/8B5E74',
  },
  {
    id: 4,  
    title: 'สายตรงผู้อำนวยการ',
    subtitle: 'xxxx',      
    image: 'https://placehold.co/900x700/F1D9E3/8B5E74',
  },
]
</script>