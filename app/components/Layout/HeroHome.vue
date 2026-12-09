<script setup lang="ts">
/**
 * Abertura da home: título, texto curto, duas ações (ofertas / WhatsApp) e os
 * números do mercado. Quando há campanha (CAMPANHA abaixo), a arte dela entra
 * como cartão em destaque: no computador, a arte em pé à direita; no celular e
 * no tablet, um recorte deitado da arte de computador, em cima e compacto, pra
 * o título e os botões aparecerem já na primeira tela. A cena da arte,
 * desfocada, vira o fundo. Sem campanha (CAMPANHA = null), volta a foto aérea
 * da fachada lotada num evento.
 */
import { ArrowRight, Gift, MapPin, MessageCircle } from 'lucide-vue-next'
import faixa520 from '~/assets/img/web/banner-acelerando-faixa-520.webp'
import faixa780 from '~/assets/img/web/banner-acelerando-faixa-780.webp'
import faixa1040 from '~/assets/img/web/banner-acelerando-faixa-1040.webp'
import fundoCampanhaCelular from '~/assets/img/web/banner-acelerando-fundo-mobile.webp'
import fundoCampanhaPc from '~/assets/img/web/banner-acelerando-fundo-pc.webp'
import campanha540 from '~/assets/img/web/banner-acelerando-mobile-540.webp'
import campanha810 from '~/assets/img/web/banner-acelerando-mobile-810.webp'
import campanha1080 from '~/assets/img/web/banner-acelerando-mobile-1080.webp'
import foto640 from '~/assets/img/web/fachada-evento-640.webp'
import foto1280 from '~/assets/img/web/fachada-evento-1280.webp'
import foto1920 from '~/assets/img/web/fachada-evento-1920.webp'
import { CONTATO, linkWhatsapp } from '~/composables/useNavegacao'

// Calculado (não escrito na mão) pra nunca ficar desatualizado — fundado em 2004.
const ANOS_DE_MERCADO = new Date().getFullYear() - 2004

const numeros = [
  { valor: `+${ANOS_DE_MERCADO}`, rotulo: 'anos de mercado' },
  { valor: '+40 mil', rotulo: 'clientes atendidos' },
  { valor: '2', rotulo: 'lojas na cidade' },
]

/** Campanha em destaque. Quando acabar, troque por `null` (volta a foto da fachada). */
const CAMPANHA: {
  /** Arte em pé (computador). */
  srcset: string
  /** Recorte deitado (celular e tablet), proporção 16:10. */
  faixa: string
  faixaSrcset: string
  alt: string
  fundoPc: string
  fundoCelular: string
  selo: string
  chamada: string
  /** Versão curta da chamada, pro celular (cabe numa linha ao lado do selo). */
  chamadaCurta: string
  mensagemWhatsapp: string
} | null = {
  srcset: `${campanha540} 540w, ${campanha810} 810w, ${campanha1080} 1080w`,
  faixa: faixa780,
  faixaSrcset: `${faixa520} 520w, ${faixa780} 780w, ${faixa1040} 1040w`,
  alt: 'Campanha Acelerando Sonhos do Supermercado Alô Pará, com prêmios de uma moto Honda Pop 110i ES 0 km e um Fiat Mobi 0 km ou 50 mil no Pix',
  fundoPc: fundoCampanhaPc,
  fundoCelular: fundoCampanhaCelular,
  selo: 'Campanha especial',
  chamada: 'Quer saber como participar? Fale com a gente',
  chamadaCurta: 'Como participar',
  mensagemWhatsapp: 'Olá! Quero saber como participar da campanha Acelerando Sonhos.',
}
</script>

<template>
  <section class="relative isolate overflow-hidden bg-neutral-900">
    <!-- Fundo: cena da campanha desfocada ou, sem campanha, a foto da fachada -->
    <picture v-if="CAMPANHA">
      <source media="(min-width: 1024px)" :srcset="CAMPANHA.fundoPc">
      <img
        :src="CAMPANHA.fundoCelular"
        alt=""
        aria-hidden="true"
        class="absolute inset-0 -z-10 h-full w-full scale-110 object-cover"
      >
    </picture>
    <img
      v-else
      :src="foto1280"
      :srcset="`${foto640} 640w, ${foto1280} 1280w, ${foto1920} 1920w`"
      sizes="100vw"
      alt="Vista aérea da fachada do Supermercado Alô Pará, com a rua tomada por clientes num evento"
      width="1920"
      height="1080"
      fetchpriority="high"
      decoding="async"
      class="absolute inset-0 -z-10 h-full w-full object-cover object-[50%_35%]"
    >
    <div
      class="absolute inset-0 -z-10"
      :class="CAMPANHA
        ? 'bg-linear-to-b from-black/55 via-black/70 to-black/90 lg:bg-linear-to-r lg:from-black/90 lg:via-black/65 lg:to-black/30'
        : 'bg-linear-to-t from-black/90 via-black/70 to-black/40 md:bg-linear-to-r md:from-black/90 md:via-black/70 md:to-black/15'"
    />
    <!-- Brilho vermelho atrás do cartão da campanha -->
    <div
      v-if="CAMPANHA"
      aria-hidden="true"
      class="pointer-events-none absolute -z-10 left-1/2 top-[4%] h-56 w-72 -translate-x-1/2 rounded-full bg-red-600/45 blur-3xl lg:left-auto lg:right-[12%] lg:top-1/2 lg:h-[28rem] lg:w-[28rem] lg:translate-x-0 lg:-translate-y-1/2"
    />

    <div
      class="mx-auto max-w-7xl px-4 md:px-6 lg:px-8"
      :class="CAMPANHA
        ? 'grid items-center gap-6 pb-9 pt-6 md:gap-8 md:pb-14 md:pt-10 lg:grid-cols-[minmax(0,1fr)_360px] lg:gap-12 lg:py-10 xl:grid-cols-[minmax(0,1fr)_400px] xl:gap-16 2xl:grid-cols-[minmax(0,1fr)_440px] 2xl:py-14'
        : 'pb-8 pt-9 md:pb-20 md:pt-24'"
    >
      <!-- Cartão da campanha (no celular vem primeiro e deitado; no computador, em pé à direita) -->
      <a
        v-if="CAMPANHA"
        :href="linkWhatsapp(CAMPANHA.mensagemWhatsapp)"
        target="_blank"
        rel="noopener noreferrer"
        class="campanha group relative block w-full lg:order-last"
      >
        <!-- Selo sobre o cartão só no computador; no celular ele cobriria o logo da arte e vai pra linha de baixo -->
        <span class="absolute -top-3.5 left-5 z-10 hidden items-center gap-1.5 rounded-full bg-amber-400 px-3.5 py-1.5 text-xs font-extrabold uppercase tracking-wide text-red-950 shadow-lg shadow-black/30 ring-2 ring-white lg:inline-flex">
          <Gift :size="15" :stroke-width="2.5" />
          {{ CAMPANHA.selo }}
        </span>
        <span class="block overflow-hidden rounded-2xl bg-neutral-800 shadow-2xl shadow-black/60 ring-[3px] ring-white/90 lg:rounded-[1.75rem] lg:ring-4 transition duration-300 group-hover:-translate-y-1 group-hover:shadow-red-950/60 lg:rotate-[1.5deg] lg:group-hover:rotate-0">
          <picture>
            <source
              media="(min-width: 1024px)"
              :srcset="CAMPANHA.srcset"
              sizes="(min-width: 1536px) 440px, (min-width: 1280px) 400px, 360px"
              width="1080"
              height="1290"
            >
            <img
              :src="CAMPANHA.faixa"
              :srcset="CAMPANHA.faixaSrcset"
              sizes="(min-width: 768px) calc(100vw - 48px), calc(100vw - 32px)"
              width="1040"
              height="650"
              :alt="CAMPANHA.alt"
              fetchpriority="high"
              decoding="async"
              class="block aspect-16/10 h-auto w-full object-cover lg:aspect-1080/1290"
            >
          </picture>
        </span>
        <span class="mt-3 flex items-center justify-between gap-3 lg:mt-4 lg:justify-center">
          <span class="inline-flex shrink-0 items-center gap-1.5 rounded-full bg-amber-400 px-2.5 py-1 text-[11px] font-extrabold uppercase text-red-950 lg:hidden">
            <Gift :size="14" :stroke-width="2.5" />
            {{ CAMPANHA.selo }}
          </span>
          <span class="inline-flex items-center gap-1.5 whitespace-nowrap text-sm font-semibold text-white/90 transition group-hover:text-white lg:gap-2">
            <MessageCircle :size="17" class="shrink-0 text-green-400" />
            <span class="lg:hidden">{{ CAMPANHA.chamadaCurta }}</span>
            <span class="hidden lg:inline">{{ CAMPANHA.chamada }}</span>
            <ArrowRight :size="16" class="shrink-0 transition-transform group-hover:translate-x-0.5" />
          </span>
        </span>
      </a>

      <div class="max-w-2xl text-white">
        <p class="hidden items-center gap-1.5 rounded-full bg-white/10 px-3 py-1.5 text-xs font-medium text-white/90 ring-1 ring-white/20 backdrop-blur-sm sm:inline-flex">
          <MapPin :size="13" />
          Supermercado em {{ CONTATO.cidade }}
        </p>

        <h1 class="text-[2.4rem] font-extrabold leading-[1.02] tracking-tight sm:mt-5 md:text-6xl lg:text-[4.25rem] xl:text-7xl">
          <span class="sr-only">Supermercado Alô Pará: </span>
          Você no coração <span class="text-red-500">da gente.</span>
        </h1>

        <p class="mt-4 max-w-lg text-[15px] leading-relaxed text-white/85 md:mt-5 md:text-lg">
          Ofertas atualizadas todo dia em hortifruti, carnes, mercearia e muito mais.
          Monte seu carrinho aqui e finalize pelo WhatsApp.
        </p>

        <div class="mt-6 flex flex-wrap gap-3 md:mt-8">
          <NuxtLink
            to="/ofertas"
            class="group inline-flex h-12 items-center gap-2 rounded-full bg-red-600 px-6 font-semibold text-white shadow-lg shadow-red-950/40 transition hover:bg-red-500 active:scale-[0.97]"
          >
            Ver ofertas da semana
            <ArrowRight :size="18" class="transition-transform group-hover:translate-x-0.5" />
          </NuxtLink>
          <a
            :href="linkWhatsapp()"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex h-12 items-center gap-2 rounded-full bg-white/10 px-6 font-semibold text-white ring-1 ring-white/25 backdrop-blur-sm transition hover:bg-white/20 active:scale-[0.97]"
          >
            <MessageCircle :size="18" />
            Pedir pelo WhatsApp
          </a>
        </div>

        <dl class="mt-7 flex flex-wrap gap-x-8 gap-y-4 border-t border-white/15 pt-5 md:mt-10 md:gap-x-10 md:pt-6">
          <!-- dt antes do dd no HTML (exigência do <dl>); o flex inverte só na tela. -->
          <div v-for="n in numeros" :key="n.rotulo" class="flex flex-col-reverse">
            <dt class="text-xs text-white/65 md:text-sm">
              {{ n.rotulo }}
            </dt>
            <dd class="numeros text-2xl font-bold md:text-3xl">
              {{ n.valor }}
            </dd>
          </div>
        </dl>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* No computador, o cartão da campanha "flutua" devagar — chama o olho sem
   distrair. No celular fica parado (é uma faixa no topo, balançar ali incomoda). */
@media (min-width: 1024px) and (prefers-reduced-motion: no-preference) {
  .campanha {
    animation: flutuar 6s ease-in-out infinite;
  }
}
@keyframes flutuar {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}
</style>
