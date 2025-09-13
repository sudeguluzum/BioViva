<template>
  <div
    class="bg-gradient-to-b from-white/70 to-transparent dark:from-gray-800/70 rounded-4xl pt-4 px-4"
  >
    <div class="custom-pagination flex"></div>
    <Swiper
      :slides-per-view="1"
      :loop="true"
      :autoplay="{ delay: 5000 }"
      :modules="[Pagination, Autoplay]"
      :pagination="{ clickable: true, el: '.custom-pagination' }"
      ><swiper-slide
        v-for="(i, j) in content"
        :key="j"
        :title="i.title"
        :text="i.text"
        :src="i.img"
      >
        <div class="text-black dark:text-white text-sm py-4">
          <p>{{ $t(i.text) }}</p>
          <div class="flex items-center gap-1 py-5">
            <NuxtImg :src="i.img" class="w-8 h-8 rounded-full object-cover" />
            <h2>Dr. {{ i.doctor }}</h2>
          </div>
          <div class="flex items-center justify-end gap-1">
            <button
              class="bg-white rounded-full text-black px-2 py-1 font-medium"
            >
              {{ $t("btn") }}
            </button>
            <Icon
              name="fluent-mdl2:drill-down-solid"
              class="-rotate-45 text-2xl text-white"
            />
          </div>
        </div> </swiper-slide
    ></Swiper>
  </div>
</template>

<script setup>
import { Swiper, SwiperSlide } from "swiper/vue";
import { Pagination, Autoplay } from "swiper/modules";

import "swiper/css";
import "swiper/css/pagination";

const content = [
  {
    img: "doctors/jk2.png",
    text: "content.text1",
    doctor: "Olivia Williams",
  },
  {
    img: "doctors/dc2.png",
    text: "content.text2",
    doctor: "Sude Gül Üzüm",
  },
  {
    img: "doctors/dc2.png",
    text: "content.text3",
    doctor: "Ayşe Nur Gülay",
  },
  {
    img: "doctors/jk.png",
    text: "content.text4",
    doctor: "Jeon Jungkook",
  },
];
</script>
<style>
.custom-pagination .swiper-pagination-bullet {
  background-color: black !important;
}
.custom-pagination .swiper-pagination-bullet-active {
  background-color: white !important;
}
</style>
