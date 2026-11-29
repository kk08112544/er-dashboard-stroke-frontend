<template>
  <!-- hHh = header คงที่ด้านบน, fff = footer เลื่อนตามเนื้อหา (ไม่บังจอมือถือ) -->
  <q-layout view="hHh lpR fff" class="main-layout">
    <!-- ═══ Header ═══ -->
    <q-header class="app-header">
      <q-toolbar class="app-toolbar">
        <div class="brand">
          <div class="brand__logo">
            <q-icon name="monitor_heart" size="20px" />
          </div>
          <div class="brand__text">
            <div class="brand__title">
              <span class="gt-xs">ระบบตัวชี้วัด Stroke Fast Track</span>
              <span class="xs">Stroke Fast Track</span>
            </div>
            <div class="brand__sub gt-xs">
              Dashboard ตัวชี้วัดผู้ป่วยโรคหลอดเลือดสมอง
            </div>
          </div>
        </div>

        <q-space />

        <div class="header-meta">
          <span class="live-dot"></span>
          <span class="gt-xs">ออนไลน์</span>
        </div>
      </q-toolbar>
    </q-header>

    <!-- ═══ Page ═══ -->
    <q-page-container>
      <router-view />
    </q-page-container>

    <!-- ═══ Footer ═══ -->
    <q-footer class="app-footer">
      <div class="footer-inner">
        © {{ year }} Stroke Fast Track Dashboard — ระบบตัวชี้วัด Stroke Fast Track
      </div>
    </q-footer>
  </q-layout>
</template>

<script setup lang="ts">
/** ปี ค.ศ. ปัจจุบัน (ถ้าอยากได้ พ.ศ. ให้ + 543) */
const year = new Date().getFullYear();
</script>

<style scoped>
.main-layout {
  --nav-from: #161b40;
  --nav-to: #2b3580;
  font-family: "Sarabun", "Inter", sans-serif;
  background: #eeeef4;
}

/* ── Header: สีเดียวกับ hero ของหน้า dashboard ให้ต่อกันเนียน ── */
.app-header {
  background: var(--nav-from);
  color: #fff;
  box-shadow: none;
}
.app-toolbar {
  max-width: 1280px;
  width: 100%;
  margin: 0 auto;
  min-height: 60px;
  padding: 0 24px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}
.brand__logo {
  width: 36px;
  height: 36px;
  flex-shrink: 0;
  display: grid;
  place-items: center;
  border-radius: 10px;
  background: linear-gradient(145deg, #4361ee, #7b2ff7);
  box-shadow: 0 4px 12px rgba(67, 97, 238, 0.4);
}
.brand__text {
  min-width: 0;
}
.brand__title {
  font-size: 15px;
  font-weight: 700;
  line-height: 1.2;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.brand__sub {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.5);
  margin-top: 2px;
}

.header-meta {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.6);
}
.live-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #4ade80;
  box-shadow: 0 0 8px rgba(74, 222, 128, 0.6);
  animation: pulse 2.5s ease-in-out infinite;
}
@keyframes pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.4;
  }
}

/* ── Footer: แถบสีน้ำเงินบรรทัดเดียว ตัวอักษรกึ่งกลาง ── */
.app-footer {
  background: var(--nav-from); /* สีเดียวกับ header */
  color: rgba(255, 255, 255, 0.85);
  box-shadow: none;
}
.footer-inner {
  min-height: 52px;
  padding: 14px 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  font-size: 13px;
  font-weight: 500;
  line-height: 1.5;
}

/* ── Mobile ── */
@media (max-width: 599px) {
  .app-toolbar {
    min-height: 52px;
    padding: 0 12px;
  }
  .brand {
    gap: 10px;
  }
  .brand__logo {
    width: 32px;
    height: 32px;
    border-radius: 9px;
  }
  .brand__title {
    font-size: 14px;
  }

  .footer-inner {
    font-size: 12px;
    padding: 12px 12px calc(12px + env(safe-area-inset-bottom));
  }
}
</style>
