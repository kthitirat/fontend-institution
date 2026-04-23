<template>
  <section class="bg-gradient-to-b from-white to-rose-50/40 py-16 lg:py-20">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <!-- Section Header -->
      <div class="mb-12 text-center">
        <!-- <p class="mb-3 text-sm font-semibold uppercase tracking-[0.25em] text-[#c08598]">
          News & Activities
        </p> -->
        <h2 class="text-3xl font-extrabold text-slate-800 md:text-4xl lg:text-5xl">
          ข่าวสารและกิจกรรม
        </h2>
        <p class="mx-auto mt-4 max-w-2xl text-sm leading-7 text-slate-500 md:text-base">
          xxxx
        </p>
      </div>

      <!-- News Grid -->
      <div class="grid grid-cols-1 gap-8 md:grid-cols-2 xl:grid-cols-4">
        <article
          v-for="item in newsItems"
          :key="item.id"
          class="group overflow-hidden rounded-3xl bg-white shadow-[0_10px_30px_rgba(0,0,0,0.06)] ring-1 ring-black/5 transition duration-300 hover:-translate-y-1 hover:shadow-[0_18px_40px_rgba(0,0,0,0.12)]"
        >
          <!-- Image -->
          <div class="relative overflow-hidden">
            <img
              :src="item.image"
              :alt="item.title"
              class="h-60 w-full object-cover transition duration-500 group-hover:scale-105"
            />

            <!-- Category -->
            <div class="absolute left-4 top-4">
              <span class="rounded-full bg-[#ffffffde] px-3 py-1 text-xs font-semibold text-[#7c4d60] shadow-sm backdrop-blur">
                {{ item.category }}
              </span>
            </div>

            <!-- Date Badge -->
            <div
              class="absolute right-4 top-4 flex w-16 flex-col items-center rounded-2xl bg-white/95 px-2 py-2 text-center shadow-lg ring-1 ring-black/5"
            >
              <span class="text-xs font-semibold text-[#7c4d60]">{{ item.month }}</span>
              <span class="my-1 text-2xl font-extrabold leading-none text-slate-900">
                {{ item.day }}
              </span>
              <span class="text-xs font-semibold text-[#7c4d60]">{{ item.year }}</span>
            </div>
          </div>

          <!-- Content -->
          <div class="p-6">
            <p class="mb-3 text-sm font-medium text-[#b06f88]">
              {{ item.category }} • {{ item.year }}
            </p>

            <h3
              class="mb-4 min-h-[84px] text-xl font-bold leading-snug text-slate-800 transition group-hover:text-[#9e5b74]"
            >
              {{ item.title }}
            </h3>

            <p class="mb-6 min-h-[96px] text-sm leading-7 text-slate-600">
              {{ item.excerpt }}
            </p>

            <div class="flex items-center justify-between border-t border-slate-100 pt-4">
              <span class="text-sm font-semibold text-slate-700">อ่านเพิ่มเติม</span>
              <span
                class="flex h-10 w-10 items-center justify-center rounded-full bg-[#f4d8e2] text-[#8f546b] transition group-hover:bg-[#e8b9c9]"
              >
                →
              </span>
            </div>
          </div>
        </article>
      </div>

      <!-- Button -->
      <div class="mt-12 text-right">
        <button
          class="rounded-2xl bg-[#8f546b] px-8 py-4 text-base font-bold text-white shadow-md transition hover:scale-[1.02] hover:bg-[#f4d8e2]"
        >
          ดูกิจกรรมทั้งหมด
        </button>
      </div>
    </div>
  </section>
</template>


<script setup>
const newsItems = [
  {
    id: 1,
    title: 'การประชุมคณะกรรมการบริหารและแผน ครั้งที่ 2/2569',
    category: 'กิจกรรม',
    month: 'ก.พ.',
    day: '24',
    year: '2569',
    excerpt:
      'การประชุมเพื่อกำหนดแนวทางการบริหารและแผนงานของหน่วยงาน โดยมุ่งเน้นการพัฒนาอย่างมีประสิทธิภาพและตอบโจทย์การดำเนินงานในอนาคต',
    image: 'https://placehold.co/800x520/F2D8E1/6F4857?text=News+1',
  },
  {
    id: 2,
    title: 'ประชุมคณะกรรมการพัฒนาคุณภาพสู่ความเป็นเลิศด้านการจัดการความรู้',
    category: 'กิจกรรม',
    month: 'ก.พ.',
    day: '24',
    year: '2569',
    excerpt:
      'ประชุมเพื่อส่งเสริมการพัฒนาคุณภาพองค์กรและยกระดับการจัดการองค์ความรู้ให้เกิดประโยชน์สูงสุดต่อบุคลากรและหน่วยงาน',
    image: 'https://placehold.co/800x520/EFD0DB/6F4857?text=News+2',
  },
  {
    id: 3,
    title: 'ประชุมเชิงปฏิบัติการสร้างความเข้าใจตัวชี้วัดแผนกลยุทธ์และแผนปฏิบัติการ',
    category: 'ข่าวสาร',
    month: 'ก.พ.',
    day: '23',
    year: '2569',
    excerpt:
      'กิจกรรมเชิงปฏิบัติการเพื่อสร้างความเข้าใจเกี่ยวกับตัวชี้วัดและแผนปฏิบัติการประจำปีงบประมาณให้เป็นไปในทิศทางเดียวกัน',
    image: 'https://placehold.co/800x520/F4DDE4/6F4857?text=News+3',
  },
  {
    id: 4,
    title: 'ถอดบทเรียนและแผนบูรณาการ เพื่อร่วมพิธีวางพวงมาลาและถวายราชสักการะ',
    category: 'กิจกรรม',
    month: 'ก.พ.',
    day: '16',
    year: '2569',
    excerpt:
      'หน่วยงานได้เข้าร่วมกิจกรรมสำคัญเพื่อแสดงความจงรักภักดี และสืบสานกิจกรรมอันทรงคุณค่าอย่างต่อเนื่อง',
    image: 'https://placehold.co/800x520/F0D3DE/6F4857?text=News+4',
  },
]
</script>
