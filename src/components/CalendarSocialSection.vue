<template>
  <section class="bg-[#f6f8fb] px-4 py-5 lg:px-8 lg:py-6">
    <div class="mx-auto max-w-7xl">
      <div class="grid grid-cols-1 gap-4 xl:grid-cols-12">
        <!-- LEFT : CALENDAR -->
        <div class="xl:col-span-8">
          <div class="overflow-hidden rounded-[18px] border border-slate-200 bg-white shadow-sm">
            <!-- Calendar Header -->
            <div class="flex flex-col gap-2 border-b border-slate-200 px-3 py-3 sm:flex-row sm:items-center sm:justify-between">
              <div class="flex flex-wrap items-center gap-2">
                <button class="rounded-full border border-slate-300 bg-white px-3 py-1.5 text-xs font-medium text-slate-700 transition hover:bg-slate-50">
                  วันนี้
                </button>

                <div class="flex items-center gap-2">
                  <button class="flex h-9 w-9 items-center justify-center rounded-xl border border-slate-300 bg-white text-base text-slate-600 transition hover:bg-slate-50">
                    ‹
                  </button>
                  <button class="flex h-9 w-9 items-center justify-center rounded-xl border border-slate-300 bg-white text-base text-slate-600 transition hover:bg-slate-50">
                    ›
                  </button>
                </div>

                <h2 class="text-lg font-bold text-slate-800 sm:text-xl">
                  มีนาคม 2026
                </h2>
              </div>

              <div class="flex items-center gap-2">
                <button class="flex h-9 w-9 items-center justify-center rounded-xl border border-slate-300 bg-white text-sm text-slate-600 transition hover:bg-slate-50">
                  📅
                </button>
                <button class="flex h-9 w-9 items-center justify-center rounded-xl border border-slate-300 bg-white text-sm text-slate-600 transition hover:bg-slate-50">
                  ☰
                </button>
              </div>
            </div>

            <!-- Calendar Body -->
            <div class="overflow-x-auto">
              <div class="min-w-[640px]">
                <!-- Weekdays -->
                <div class="grid grid-cols-7 border-b border-slate-200">
                  <div
                    v-for="day in weekdays"
                    :key="day"
                    class="py-2.5 text-center text-sm font-bold text-slate-700 sm:text-base"
                  >
                    {{ day }}
                  </div>
                </div>

                <!-- Days -->
                <div class="grid grid-cols-7">
                  <div
                    v-for="(item, index) in calendarDays"
                    :key="index"
                    class="h-[68px] border-b border-r border-slate-200 p-2"
                  >
                    <div class="flex justify-center">
                      <span
                        v-if="item.active"
                        class="flex h-7 w-7 items-center justify-center rounded-full bg-[#3b69ff] text-xs font-bold text-white shadow"
                      >
                        {{ item.day }}
                      </span>

                      <span
                        v-else
                        class="text-base font-semibold"
                        :class="item.muted ? 'text-slate-300' : 'text-slate-800'"
                      >
                        {{ item.day }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- RIGHT : SOCIAL -->
        <div class="space-y-3 xl:col-span-4">
          <article
            v-for="(item, index) in socialChannels"
            :key="index"
            class="overflow-hidden rounded-[18px] border border-slate-200 bg-white shadow-sm"
          >
            <!-- top -->
            <div class="px-4 py-3 text-white" :class="item.headerClass">
              <div class="flex items-start gap-3">
                <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-white text-lg font-bold shadow-sm">
                  <span :class="item.iconClass">{{ item.icon }}</span>
                </div>

                <div class="min-w-0">
                  <p class="text-[11px] font-semibold opacity-95 sm:text-xs">
                    {{ item.platform }}
                  </p>
                  <h3 class="mt-0.5 text-base font-bold leading-snug sm:text-lg">
                    {{ item.title }}
                  </h3>
                </div>
              </div>
            </div>

            <!-- body -->
            <div class="p-4">
              <!-- <p class="text-sm leading-6 text-slate-600">
                {{ item.description }}
              </p> -->

              <div class="mt-4 flex items-center justify-between gap-3">
                <p class="text-base font-bold text-slate-700">
                  Social Media
                </p>

                <button class="rounded-xl bg-slate-100 px-3 py-1.5 text-sm font-semibold text-slate-700 transition hover:bg-slate-200">
                  {{ item.action }}
                  <span class="ml-1">›</span>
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
const weekdays = ['อา.', 'จ.', 'อ.', 'พ.', 'พฤ.', 'ศ.', 'ส.']

const calendarDays = [
  { day: 23, muted: true }, { day: 24, muted: true }, { day: 25, muted: true }, { day: 26, muted: true }, { day: 27, muted: true }, { day: 28, muted: true }, { day: 1 },
  { day: 2 }, { day: 3 }, { day: 4 }, { day: 5 }, { day: 6 }, { day: 7 }, { day: 8 },
  { day: 9 }, { day: 10, active: true }, { day: 11 }, { day: 12 }, { day: 13 }, { day: 14 }, { day: 15 },
  { day: 16 }, { day: 17 }, { day: 18 }, { day: 19 }, { day: 20 }, { day: 21 }, { day: 22 },
  { day: 23 }, { day: 24 }, { day: 25 }, { day: 26 }, { day: 27 }, { day: 28 }, { day: 29 },
  { day: 30 }, { day: 31 }, { day: 1, muted: true }, { day: 2, muted: true }, { day: 3, muted: true }, { day: 4, muted: true }, { day: 5, muted: true },
]

const socialChannels = [
  {
    platform: 'Facebook',
    title: 'คณะครุศาสตร์ มหาวิทยาลัยราชภัฏพระนครศรีอยุธยา',
    description: 'ติดตามข่าวสาร กิจกรรม และประกาศสำคัญผ่าน Facebook Page',
    action: 'ติดตามเพจ',
    headerClass: 'bg-gradient-to-r from-[#428dff] to-[#43b4f0]',
    icon: 'f',
    iconClass: 'text-[#1877F2]',
  },
  {
    platform: 'TikTok',
    title: 'Faculty of Education TikTok',
    description: 'รับชมคลิปกิจกรรมสั้น ๆ บรรยากาศการเรียนการสอน และเรื่องน่าสนใจ',
    action: 'ดูคลิป',
    headerClass: 'bg-gradient-to-r from-[#1f2940] to-[#3a4665]',
    icon: '♪',
    iconClass: 'text-black',
  },
  {
    platform: 'YouTube',
    title: 'Faculty of Education Channel',
    description: 'รับชมวิดีโอกิจกรรมย้อนหลัง การอบรม และสื่อประชาสัมพันธ์ของคณะ',
    action: 'ดูช่อง',
    headerClass: 'bg-gradient-to-r from-[#ff3e5f] to-[#f55f85]',
    icon: '▶',
    iconClass: 'text-[#FF0000]',
  },
]
</script>
