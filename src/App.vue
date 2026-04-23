<template>
  <div class="min-h-screen bg-base-200">
    <Navbar />
    <HeroSection />
    <InfoAndSocialSection />
    <!-- <FeatureCards :cards="cards" /> -->
    <NewsEventsSection />
    <AnnouncementPanel />
    <GallerySection />
    <CalendarSocialSection />
    <FooterSection />
  </div>
</template>

<script setup>
import Navbar from './components/Navbar.vue'
import HeroSection from './components/HeroSection.vue'
import InfoAndSocialSection from './components/InfoAndSocialSection.vue'
import FeatureCards from './components/FeatureCards.vue'
import AnnouncementPanel from './components/AnnouncementPanel.vue'
import GallerySection from './components/GallerySection.vue'
import NewsEventsSection from './components/NewsEventsSection.vue'
import CalendarSocialSection from './components/CalendarSocialSection.vue'
import FooterSection from './components/FooterSection.vue'

const cards = [
  {
    title: 'ข่าวประชาสัมพันธ์',
    description: 'แสดงรายการข่าวสารล่าสุดของหน่วยงาน',
    buttonText: 'ดูเพิ่มเติม',
    buttonClass: 'btn-primary',
  },
  {
    title: 'เอกสารดาวน์โหลด',
    description: 'รวมเอกสารสำคัญที่สามารถดาวน์โหลดได้',
    buttonText: 'เปิดดู',
    buttonClass: 'btn-secondary',
  },
  {
    title: 'บริการออนไลน์',
    description: 'รวมเมนูบริการต่าง ๆ ที่ผู้ใช้งานเข้าถึงได้ง่าย',
    buttonText: 'เข้าใช้งาน',
    buttonClass: 'btn-accent',
  },
  {
    title: 'ติดต่อหน่วยงาน',
    description: 'แสดงข้อมูลช่องทางการติดต่อและแผนที่',
    buttonText: 'ติดต่อ',
    buttonClass: 'btn-info',
  },
]
</script>