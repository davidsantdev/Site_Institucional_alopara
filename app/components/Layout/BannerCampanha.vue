<script setup lang="ts">
/**
 * Banner da campanha "Acelerando Sonhos" (moto Pop 110i ES e Fiat Mobi 0 km) no
 * topo da home. A arte já traz todo o texto, então aparece inteira, sem recorte
 * e sem texto do site por cima: uma arte pro computador (1920×650) e outra pro
 * celular (1080×1290). Quando a campanha acabar, é só voltar o <HeroHome /> em
 * pages/index.vue.
 */
import mobile540 from '~/assets/img/web/banner-acelerando-mobile-540.webp'
import mobile810 from '~/assets/img/web/banner-acelerando-mobile-810.webp'
import mobile1080 from '~/assets/img/web/banner-acelerando-mobile-1080.webp'
import pc960 from '~/assets/img/web/banner-acelerando-pc-960.webp'
import pc1440 from '~/assets/img/web/banner-acelerando-pc-1440.webp'
import pc1920 from '~/assets/img/web/banner-acelerando-pc-1920.webp'
</script>

<template>
  <section class="bg-(--bg-pagina)">
    <h1 class="sr-only">
      Supermercado Alô Pará: você no coração da gente
    </h1>
    <picture>
      <!-- Mesmo corte do Tailwind (md = 768 px): abaixo disso, arte do celular. -->
      <source
        media="(max-width: 767px)"
        :srcset="`${mobile540} 540w, ${mobile810} 810w, ${mobile1080} 1080w`"
        sizes="100vw"
        width="1080"
        height="1290"
      >
      <img
        :src="pc1440"
        :srcset="`${pc960} 960w, ${pc1440} 1440w, ${pc1920} 1920w`"
        sizes="100vw"
        width="1920"
        height="650"
        alt="Campanha Acelerando Sonhos do Supermercado Alô Pará, com prêmios de uma moto Honda Pop 110i ES 0 km e um Fiat Mobi 0 km ou 50 mil no Pix"
        fetchpriority="high"
        decoding="async"
        class="block aspect-1080/1290 h-auto w-full md:aspect-1920/650"
      >
    </picture>
  </section>
</template>
