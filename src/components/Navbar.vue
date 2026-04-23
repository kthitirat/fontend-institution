<template>
  <div class="navbar fixed top-0 left-0 z-50 w-full bg-base-100/90 px-4 shadow-sm backdrop-blur-md lg:px-8">
    <div class="flex flex-1 items-center gap-3">
      <img
        src="../assets/images/logo.png"
        alt="logo"
        class="h-12 w-12 object-contain lg:h-14 lg:w-14"
      />
      <div class="leading-tight">
        <h1 class="text-xl font-bold text-[#E6ABBC] md:text-2xl lg:text-[1.75rem]">
          สำนักงานอธิการบดี
        </h1>
        <p class="text-sm text-base-content/70 lg:text-base">
          มหาวิทยาลัยราชภัฏพระนครศรีอยุธยา
        </p>
      </div>
    </div>

    <div class="hidden items-center gap-2 md:flex">
      <a class="btn btn-ghost text-base">หน้าหลัก</a>
      <a class="btn btn-ghost text-base">เกี่ยวกับ</a>
      <a class="btn btn-ghost text-base">บริการ</a>
      <a class="btn btn-ghost text-base">เอกสารเผยแพร่</a>
      <a class="btn btn-ghost text-base">xxxx</a>
      <a class="btn btn-ghost text-base">xxxx</a>
      <a class="btn btn-ghost text-base">ติดต่อ</a>
      <a class="btn rounded-full border-0 bg-[#E6ABBC] px-5 text-base text-black hover:bg-[#d998ab]">
        เข้าสู่ระบบ
      </a>
    </div>

    <div class="dropdown dropdown-end md:hidden">
      <label tabindex="0" class="btn btn-ghost text-lg">☰</label>
      <ul
        tabindex="0"
        class="menu dropdown-content z-[1] mt-3 w-52 rounded-box bg-base-100 p-2 shadow"
      >
        <li><a>หน้าหลัก</a></li>
        <li><a>เกี่ยวกับ</a></li>
        <li><a>บริการ</a></li>
        <li><a>ข่าวสาร</a></li>
        <li><a>xxx</a></li>
        <li><a>xxx</a></li>
        <li><a>ติดต่อ</a></li>
        <li><a>เข้าสู่ระบบ</a></li>
      </ul>
    </div>
  </div>
</template>

<script setup>
</script>