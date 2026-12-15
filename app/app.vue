<script setup lang="ts">
import {
  Mail as MailIcon,
  PhoneTelephone as PhoneIcon,
} from '@icon-park/vue-next'
</script>

<template>
  <div class="min-h-dvh bg-[#101010] font-sans leading-[normal] text-[#f5f2eb]">
    <header class="border-b border-[#3b3020] bg-[#151515]">
      <div class="mx-auto flex min-h-16 max-w-[720px] items-center justify-between px-4">
        <span class="text-[1.375rem]/[normal] font-bold tracking-[0.12em] text-[#d7b779]">KURA</span>
        <span class="flex items-center gap-3 text-sm/[normal]">
          <span class="text-xl/[normal]" aria-hidden="true">☰</span>
          メニュー
        </span>
      </div>
    </header>

    <main class="mx-auto grid max-w-[720px] gap-4 px-4 pt-4 pb-[calc(5.5rem_+_env(safe-area-inset-bottom))]">
      <!-- 首页主图：public/images/head.png -->
      <div class="aspect-[4/3] bg-[#38332d]" aria-hidden="true"></div>
      <!-- 宣传图：public/images/wel1.png、public/images/wel2.png -->
      <div class="aspect-video bg-[#494035]" aria-hidden="true"></div>
      <div class="aspect-video bg-[#353a40]" aria-hidden="true"></div>
    </main>

    <footer class="fixed inset-x-0 bottom-0 z-10 border-t border-[#d7b779]/65 bg-[#17120c]/85 pb-[env(safe-area-inset-bottom)] text-[#f6e4be] shadow-[0_-4px_20px_#0008] backdrop-blur-[2px]">
      <div class="mx-auto flex min-h-18 max-w-[720px] items-center justify-between gap-4 px-4">
        <div class="flex flex-col justify-center whitespace-nowrap">
          <span class="text-base leading-tight font-bold text-[#d7b779]">受付時間</span>
          <span class="text-xl leading-tight font-bold tracking-tight tabular-nums">09:00-21:00</span>
        </div>
        <div class="flex shrink-0 items-center gap-5 sm:gap-8">
          <span class="grid size-11 place-items-center">
            <PhoneIcon theme="filled" :size="36" fill="currentColor" aria-hidden="true" />
            <span class="sr-only">電話</span>
          </span>
          <span class="grid size-11 place-items-center">
            <MailIcon theme="filled" :size="40" fill="currentColor" aria-hidden="true" />
            <span class="sr-only">メール</span>
          </span>
        </div>
      </div>
    </footer>
  </div>
</template>
