<template>
  <section class="bg-gradient-to-b from-[#fffafc] to-[#f8eef3] py-12 lg:py-16">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="overflow-hidden">
        <!-- Header -->
        <div class="flex items-center justify-between border-b border-[#f0dfe7] px-6 py-5">
          <h2 class="text-2xl font-bold text-[#9b4f6d] md:text-3xl">
            ภาพกิจกรรม
          </h2>

          <a
            href="#"
            class="text-base font-bold text-[#c46f92] transition hover:text-[#9b4f6d] md:text-lg"
          >
            กิจกรรมทั้งหมด
          </a>
        </div>

        <!-- Grid -->
        <div class="grid grid-cols-1 gap-6 p-6 md:grid-cols-2 xl:grid-cols-4">
          <article
            v-for="item in activities"
            :key="item.id"
            class="overflow-hidden rounded-[24px] bg-[#fffdfd] shadow-[0_6px_20px_rgba(155,79,109,0.06)] ring-1 ring-[#f3e3ea] transition duration-300 hover:-translate-y-1 hover:shadow-[0_14px_30px_rgba(155,79,109,0.12)]"
          >
            <!-- Image -->
            <div class="overflow-hidden">
              <img
                :src="item.image"
                :alt="item.title"
                class="h-56 w-full object-cover transition duration-500 hover:scale-105"
              />
            </div>

            <!-- Content -->
            <div class="p-5">
              <h3 class="mb-4 line-clamp-3 min-h-[90px] text-lg font-semibold leading-8 text-[#5e3144]">
                {{ item.title }}
              </h3>

              <p class="mb-6 text-center text-2xl font-light text-[#c46f92]">
                {{ item.date }}
              </p>

              <!-- Actions -->
             <div class="flex items-center justify-center gap-2">
                <button
                  class="flex h-11 w-11 items-center justify-center rounded-xl bg-[#f3dce6] text-[#9b4f6d] transition hover:bg-[#eac4d3]"
                  type="button"
                >
                  ♥
                </button>

                <button
                  class="flex h-11 w-11 items-center justify-center rounded-xl bg-[#f8eef3] text-[#9b4f6d] transition hover:bg-[#eed6e0]"
                  type="button"
                >
                 
                </button>

                <button
                  class="flex items-center gap-2 rounded-xl bg-[#d89caf] px-5 py-3 font-semibold text-white transition hover:bg-[#c97f9d]"
                  type="button"
                >
                  <span></span>
                  <span>22</span>
                </button>
              </div>
            </div>
          </article>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const activities = [
  {
    id: 1,
    title: 'เข้าร่วมการประชุมสภาคณบดีคณะครุศาสตร์ มหาวิทยาลัยราชภัฏ ครั้งที่ 1/2569',
    date: '26 ก.พ. 2569',
    image: 'https://placehold.co/800x520/F7E3EA/9B4F6D?text=Activity+1',
  },
  {
    id: 2,
    title: '“ศรีอยุธยานฤมิต” ครั้งที่ 20 สานสัมพันธ์ชาวราชภัฏอยุธยา',
    date: '25 ก.พ. 2569',
    image: 'https://placehold.co/800x520/F9E8EE/9B4F6D?text=Activity+2',
  },
  {
    id: 3,
    title: 'คณะครุศาสตร์ มหาวิทยาลัยราชภัฏพระนครศรีอยุธยา เข้าร่วมพิธีวางพวงมาลาพระบรมราชย์',
    date: '13 ก.พ. 2569',
    image: 'https://placehold.co/800x520/F5DCE5/9B4F6D?text=Activity+3',
  },
  {
    id: 4,
    title: 'คณะครุศาสตร์ ร่วมต้อนรับคณะอาจารย์และบุคลากร เพื่อให้ข้อมูลการศึกษาต่อและประชาสัมพันธ์การรับสมัคร',
    date: '13 ก.พ. 2569',
    image: 'https://placehold.co/800x520/F8E6ED/9B4F6D?text=Activity+4',
  },
]
</script>