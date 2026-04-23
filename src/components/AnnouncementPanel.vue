<template>
  <section class="bg-gradient-to-b from-[#fffafc] to-[#f8eef3] py-12 lg:py-16">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="mb-6">
        <h2 class="text-3xl font-extrabold text-slate-800 md:text-4xl lg:text-5xl text-center">
          ประชาสัมพันธ์ เอกสาร และงานอื่น ๆ
        </h2>
        <p class="mt-2 text-sm text-[#9b7284] md:text-base text-center">
          แสดงรายการประกาศ ข่าวสาร และเอกสารสำคัญของหน่วยงาน
        </p>
      </div>

      <!-- Main Card -->
      <div class="overflow-hidden">
        <!-- Tabs -->
        <div class="px-4 py-4 sm:px-6">
          <div class="flex flex-wrap gap-3">
            <button
              v-for="tab in tabs"
              :key="tab"
              @click="activeTab = tab"
              class="rounded-full px-4 py-2.5 text-sm font-semibold transition-all duration-200 md:px-5 md:text-base"
              :class="
                activeTab === tab
                  ? 'bg-[#d89caf] text-white shadow-md'
                  : 'bg-[#fcf7f9] text-[#7c3f59] hover:bg-[#f7e7ee] hover:text-[#9b4f6d]'
              "
            >
              {{ tab }}
            </button>
          </div>
        </div>

        <!-- List -->
        <div class="px-4 py-3 sm:px-6 sm:py-4">
          <div
            v-for="item in filteredItems"
            :key="item.id"
            class="group flex flex-col gap-4 border-b border-[#f3e5eb] py-5 last:border-b-0 md:flex-row md:items-start"
          >
            <!-- Image -->
            <div class="flex-shrink-0">
              <div class="overflow-hidden rounded-2xl bg-[#fcf6f9]">
                <img
                  :src="item.image"
                  :alt="item.title"
                  class="h-16 w-16 object-cover md:h-20 md:w-20"
                />
              </div>
            </div>

            <!-- Content -->
            <div class="min-w-0 flex-1">
              <div class="mb-2 flex flex-wrap items-center gap-2">
                <span class="text-base font-bold text-[#c46f92] md:text-[1.05rem]">
                  {{ item.date }}
                </span>
                <span class="text-base font-bold text-[#c46f92] md:text-[1.05rem]">
                  เวลา {{ item.time }}
                </span>

                <span
                  class="rounded-full px-2.5 py-1 text-xs font-semibold"
                  :class="getBadgeClass(item.type)"
                >
                  {{ getTypeLabel(item.type) }}
                </span>
              </div>

              <h3 class="line-clamp-2 text-base font-semibold leading-7 text-[#5e3144] transition group-hover:text-[#9b4f6d] md:text-xl">
                {{ item.title }}
              </h3>
            </div>

          
          </div>

          <div class="flex justify-end pt-5">
            <a
              href="#"
              class="text-lg font-bold text-[#c46f92] transition hover:text-[#9b4f6d]"
            >
              ดูทั้งหมด
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const activeTab = ref('ประชาสัมพันธ์')

const tabs = [
  'ประชาสัมพันธ์',
  'ข่าวสำหรับนักศึกษา',
  'ข่าวสำหรับบุคลากร',
  'เอกสารดาวน์โหลด',
]

const allItems = [
  {
    id: 1,
    category: 'ประชาสัมพันธ์',
    title: 'ประกาศกำหนดการส่งบทคัดย่อและรูปแบบโปสเตอร์การนำเสนอ',
    date: '18 เมษายน 2568',
    time: '16:23:42',
    type: 'announcement',
    image: 'https://placehold.co/120x120/F7E3EA/9B4F6D?text=PR',
  },
  {
    id: 2,
    category: 'ประชาสัมพันธ์',
    title: 'ขอเชิญเข้าร่วมกิจกรรมเสวนาทางวิชาการของคณะครุศาสตร์',
    date: '16 เมษายน 2568',
    time: '10:15:20',
    type: 'announcement',
    image: 'https://placehold.co/120x120/F9E8EE/9B4F6D?text=NEWS',
  },
  {
    id: 3,
    category: 'ประชาสัมพันธ์',
    title: 'ประชาสัมพันธ์โครงการอบรมเพื่อพัฒนาศักยภาพนักศึกษา',
    date: '10 เมษายน 2568',
    time: '09:30:10',
    type: 'announcement',
    image: 'https://placehold.co/120x120/F5DCE5/9B4F6D?text=INFO',
  },
  {
    id: 4,
    category: 'ประชาสัมพันธ์',
    title: 'แจ้งปิดระบบชั่วคราวเพื่อปรับปรุงฐานข้อมูลของเว็บไซต์',
    date: '4 เมษายน 2568',
    time: '14:18:54',
    type: 'announcement',
    image: 'https://placehold.co/120x120/F8E6ED/9B4F6D?text=WEB',
  },

  {
    id: 5,
    category: 'ข่าวสำหรับนักศึกษา',
    title: 'ประกาศกำหนดการลงทะเบียนเรียนภาคการศึกษาที่ 1/2568',
    date: '12 เมษายน 2568',
    time: '08:45:00',
    type: 'student',
    image: 'https://placehold.co/120x120/FCEAF0/9B4F6D?text=STD',
  },
  {
    id: 6,
    category: 'ข่าวสำหรับนักศึกษา',
    title: 'เปิดรับสมัครนักศึกษาเข้าร่วมกิจกรรมพัฒนาทักษะดิจิทัล',
    date: '9 เมษายน 2568',
    time: '13:20:40',
    type: 'student',
    image: 'https://placehold.co/120x120/F8E1EA/9B4F6D?text=ACT',
  },

  {
    id: 7,
    category: 'ข่าวสำหรับบุคลากร',
    title: 'แจ้งกำหนดการอบรมการใช้งานระบบสารสนเทศภายในหน่วยงาน',
    date: '14 เมษายน 2568',
    time: '11:10:25',
    type: 'staff',
    image: 'https://placehold.co/120x120/F9E6EE/9B4F6D?text=HR',
  },
  {
    id: 8,
    category: 'ข่าวสำหรับบุคลากร',
    title: 'ประชุมชี้แจงแผนการดำเนินงานประจำปีงบประมาณ',
    date: '8 เมษายน 2568',
    time: '15:45:10',
    type: 'staff',
    image: 'https://placehold.co/120x120/F6D9E3/9B4F6D?text=PLAN',
  },

  {
    id: 9,
    category: 'เอกสารดาวน์โหลด',
    title: 'แบบฟอร์มคำร้องขอใช้ห้องประชุม',
    date: '11 เมษายน 2568',
    time: '09:15:00',
    type: 'document',
    image: 'https://placehold.co/120x120/FBEAF1/9B4F6D?text=PDF',
  },
  {
    id: 10,
    category: 'เอกสารดาวน์โหลด',
    title: 'คู่มือการใช้งานระบบสำหรับผู้ใช้งานใหม่',
    date: '5 เมษายน 2568',
    time: '10:40:20',
    type: 'document',
    image: 'https://placehold.co/120x120/F9E5EC/9B4F6D?text=DOC',
  },
]

const filteredItems = computed(() =>
  allItems.filter((item) => item.category === activeTab.value)
)

const getBadgeClass = (type) => {
  switch (type) {
    case 'announcement':
      return 'bg-[#f8dfe8] text-[#9b4f6d]'
    case 'student':
      return 'bg-[#fde7ef] text-[#b25d7f]'
    case 'staff':
      return 'bg-[#f3dce6] text-[#8d4966]'
    case 'document':
      return 'bg-[#fbe9f0] text-[#a85678]'
    default:
      return 'bg-[#f4e8ed] text-[#7c3f59]'
  }
}

const getTypeLabel = (type) => {
  switch (type) {
    case 'announcement':
      return 'ประกาศ'
    case 'student':
      return 'นักศึกษา'
    case 'staff':
      return 'บุคลากร'
    case 'document':
      return 'เอกสาร'
    default:
      return 'ทั่วไป'
  }
}
</script>